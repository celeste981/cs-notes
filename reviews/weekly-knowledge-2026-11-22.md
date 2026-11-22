# 每周面试知识汇总：2026-11-16 至 2026-11-22

> 汇总范围：本周截至北京时间 2026-11-22 本次整理时已生成的通用知识。重复主题已合并；本文为技术知识整理。

## 本周主题

- map 只读并发访问的前提，以及后台删除为何也算更新。
- RWMutex 的同一实例规则、写者等待位置与完整访问路径检查。

版本口径：Go 1.x 内置 map、delete 与标准库 sync.RWMutex 的基础 API，不依赖 map 底层结构或具体调度顺序。公开来源于 2026-11-22 核对；初始化说明参考 Go 内存模型的 2022-06-06 版本。

## 主题一：只有读操作，map 是否一定需要锁？

### 先讲人话

map 像一本按 key 查 value 的字典。字典准备好后，如果所有人一直只看、不改也不删，可以同时看。若后台还会清理条目，就不能只凭“查询接口只读”认定整个字典只读。

### 再讲原理

goroutine 是 Go 的并发执行单元。map 完成初始化并安全交给读者，之后所有访问都只读、没有赋值或删除时，可以并发读取。判断范围包括请求处理和后台任务。[Go 官方 FAQ](https://go.dev/doc/faq#atomic_maps)

安全交给读者，意味着初始化结果能被读者正确看到。一个简单方式是先完成初始化，再用 go 语句启动读取它的 goroutine，并确保后续不再更新；启动顺序的保证来自 Go 内存模型。[Go 内存模型：goroutine 创建](https://go.dev/ref/mem#go)

delete 是更新路径。后台删除如果可能与读取并发发生，就不符合始终只读的条件，需要把这些访问协调起来。只读结论针对 map 自身；本文后面的代码使用 map[string]int。

### 面试怎么说

> 不一定需要锁。map 初始化并安全发布后，如果所有路径始终只读，可以并发读取。但我会检查后台清理等路径；delete 也是更新，不能因为查询函数只读，就推断整个 map 都是只读场景。

### 可展开追问

1. 请求都只调用 Get，但后台可能同时删除条目，还能按只读场景处理吗？
2. “初始化完成后再启动读者”为什么比“感觉初始化应该先执行完”更可靠？

参考回答：

1. 不能。后台删除也是更新，必须与其他相关访问协调。
2. 前者可以按程序顺序及 goroutine 启动的同步规则说明初始化结果对读者可见；后者只是对调度的猜测。

### 常见误区

- 只检查当前函数，没有检查整个 map 的其他访问路径。
- 把删除当成读取；或用某次未同步运行没有报错来证明安全。

### 公开来源

- [Go FAQ：为什么 map 操作不定义为原子操作](https://go.dev/doc/faq#atomic_maps)
- [Go 内存模型：goroutine 创建与初始化顺序](https://go.dev/ref/mem#go)

## 主题二：读者用了 RLock，为什么仍可能发生不安全的写入？

### 先讲人话

rw 像门卫，map 像共用字典。读者登记“我正在看”，写者也向同一个门卫申请独占，才会被安排等待。写者绕过门卫，或去找另一个独立的门卫，都不会自动遵守这份登记记录。

### 再讲原理

RWMutex 是读写锁，允许多个读者持有读锁，或由一个写者独占。已有读者持有某个 rw 的 RLock 时，写者调用这个 rw 的 Lock 会等待；取得写锁后，才执行调用后面的更新。[sync.RWMutex](https://pkg.go.dev/sync#RWMutex)

直接赋值、直接 delete 不会自动申请 rw。读者用 rwA、写者用独立的 rwB，也不能靠这两把锁协调读写。这些结论是根据锁的实例规则对代码作出的推导，不能把“代码里出现了锁”当成已完成同步。

采用下面的方案时，所有相关读取使用同一 rw 的 RLock/RUnlock，所有赋值和删除使用其 Lock/Unlock。不要另留绕过同步的后台访问。

```go
package cache

import "sync"

var rw sync.RWMutex
var entries = make(map[string]int)

func Get(key string) (int, bool) {
    rw.RLock()
    value, ok := entries[key]
    rw.RUnlock()
    return value, ok
}

func Set(key string, value int) {
    rw.Lock()
    entries[key] = value
    rw.Unlock()
}

func Delete(key string) {
    rw.Lock()
    delete(entries, key)
    rw.Unlock()
}
```

这是没有提前返回或其他分支的最小例子，假设其他代码也只通过这些受保护的路径访问 entries；若函数增加分支，应重新检查每条路径是否正确释放锁。

| 访问方式 | 能否靠这里的 rw 协调相关读写 |
| --- | --- |
| Get 用 rw.RLock，Set 直接赋值 | 不能，写入绕过 rw |
| Get/Set 都用 rw，后台直接 delete | 不能，删除绕过 rw |
| Get 用 rw，Set 用独立的 otherRW | 不能，两把锁不会自动关联 |
| Get 用 rw.RLock，Set/Delete 用同一 rw.Lock | 在全部访问均遵守该规则的前提下，可以协调这些访问 |

写者等待位置是 Lock 调用，尚未执行后面的 map 更新。读者释放读锁只是使写锁有机会被取得，不保证写者立刻被调度运行。

### 面试怎么说

> RLock 操作的是锁对象，不会自动拦截 map 写入。采用 RWMutex 时，读者用 RLock，写者用同一实例的 Lock，取得写锁后再赋值或删除。我要检查所有访问路径；直接写、后台直接删除或使用另一把独立的锁，都会绕过这里的协调规则。

### 可展开追问

1. Get 和 Set 都正确使用同一个 rw，是否足以证明整个 map 已被完整保护？
2. 写者调用同一个 rw.Lock 时，仍有读者持锁，会先更新 map 再等待吗？

参考回答：

1. 不足以，还需检查后台删除等其他访问路径是否也遵守同一规则。
2. 不会。写者先在 Lock 处等待，取得写锁后才执行更新。

### 常见误区

- 把 RLock 理解成给 map 自动加上“禁止修改”的属性。
- 只检查有没有加锁，没有核对是否共享同一个实例、是否覆盖所有访问路径。
- 把“释放后允许竞争锁”说成“写者立即运行”，预设调度顺序。

### 公开来源

- [sync.RWMutex：读写锁及 Lock、RLock、解锁规则](https://pkg.go.dev/sync#RWMutex)
- [Go 内存模型：锁的同步规则](https://go.dev/ref/mem#locks)
- [Go FAQ：map 并发读取与更新的边界](https://go.dev/doc/faq#atomic_maps)
