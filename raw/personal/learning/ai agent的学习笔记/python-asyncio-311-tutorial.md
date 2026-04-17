# Python 3.11+ asyncio 异步编程教程（原理 / 场景 / 并发控制 / 结构化并发）

> 目标：用 **Python 3.11+** 的最佳实践（`TaskGroup`、`ExceptionGroup/except*`、`asyncio.timeout`）系统掌握 `async`/`await` 与 `asyncio`，写出“可维护、可控、可上线”的异步代码。

---

## 目录
- [1. 异步到底解决什么问题](#1-异步到底解决什么问题)
- [2. asyncio 的核心原理：事件循环 + 协作式调度](#2-asyncio-的核心原理事件循环--协作式调度)
- [3. 语法与对象模型：协程函数/协程对象/Task/Future](#3-语法与对象模型协程函数协程对象taskfuture)
- [4. 程序入口：asyncio.run 与 Runner](#4-程序入口asynciorun-与-runner)
- [5. 并发组织方式：create_task / gather / TaskGroup（3.11+ 推荐）](#5-并发组织方式create_task--gather--taskgroup311-推荐)
- [6. 3.11 异常体系：ExceptionGroup 与 except*](#6-311-异常体系exceptiongroup-与-except)
- [7. 超时：asyncio.timeout（3.11+）与取消语义](#7-超时asynciotimeout311-与取消语义)
- [8. 并发控制与背压：Semaphore / Queue / as_completed / 限流](#8-并发控制与背压semaphore--queue--as_completed--限流)
- [9. 常用同步原语：Lock / Event / Condition](#9-常用同步原语lock--event--condition)
- [10. 典型实战场景](#10-典型实战场景)
- [11. 调试、观测与踩坑清单](#11-调试观测与踩坑清单)
- [12. 推荐练习](#12-推荐练习)
- [参考资料](#参考资料)

---

## 1. 异步到底解决什么问题

### 1.1 并发 vs 并行
- **并发（Concurrency）**：同一线程内多个任务交替推进；适合 **I/O 密集**（网络、磁盘、数据库、RPC）。
- **并行（Parallelism）**：多个 CPU 核同时执行；适合 **CPU 密集**（压缩、加密、图像处理、复杂计算）。

> `asyncio` 主要解决 **I/O 并发**，不是让 CPU 计算更快。

### 1.2 asyncio 的价值
- 用更少线程支撑更高并发（避免线程切换、锁竞争、内存开销）
- 对“等待型任务”（网络请求、sleep、队列等待）非常高效
- 通过结构化并发更容易控制任务生命周期与失败语义（Python 3.11+）

---

## 2. asyncio 的核心原理：事件循环 + 协作式调度

### 2.1 事件循环（Event Loop）做什么
事件循环是一个调度器，核心职责：
1) 维护“可运行任务队列”
2) 监听 I/O 就绪事件（socket 可读/可写等）
3) 处理定时器（`sleep`、超时）
4) 在任务遇到 `await` 让出控制权后，切换到其它任务继续跑

### 2.2 协作式切换（为什么 `await` 很关键）
`await` 是“切换点”。如果协程内部做了长时间阻塞操作（例如 `time.sleep()` 或重 CPU 循环），就会卡住整个事件循环，导致“所有并发都假死”。

---

## 3. 语法与对象模型：协程函数/协程对象/Task/Future

### 3.1 协程函数与协程对象
```python
import asyncio

async def hello():         # 协程函数
    await asyncio.sleep(0.1)
    return "hi"

coro = hello()             # 协程对象（此时还没执行）
```

协程对象必须被：
- `await coro`
- 或 `asyncio.create_task(coro)`
- 或传给 `TaskGroup`/`gather`
才能真正执行。

### 3.2 Task 是什么
**Task = 被事件循环调度执行的协程**。它是协程的“运行载体”，你可以：
- 取消它：`task.cancel()`
- 等它完成：`await task`
- 取结果：`task.result()`

### 3.3 Future 是什么（了解即可）
Future 更底层，表示“未来某个时刻会有结果/异常”。很多回调式 API 会用 Future 做桥接。

---

## 4. 程序入口：asyncio.run 与 Runner

### 4.1 最常见入口：asyncio.run
```python
import asyncio

async def main():
    await asyncio.sleep(0.1)
    print("done")

asyncio.run(main())
```

`asyncio.run()` 会：
- 创建事件循环
- 运行 `main()`
- 收尾关闭循环（取消残留任务、关闭异步生成器等）

### 4.2 更可控的循环生命周期：asyncio.Runner（3.11+）
适合“同一进程多阶段运行多个 async 入口”的情况（例如工具、测试框架、嵌入式场景）。

（略：如果你需要，我可以给 Runner 的工程化用法模板）

---

## 5. 并发组织方式：create_task / gather / TaskGroup（3.11+ 推荐）

### 5.1 create_task：启动并发
```python
import asyncio

async def job(n):
    await asyncio.sleep(0.2)
    return n

async def main():
    t1 = asyncio.create_task(job(1))
    t2 = asyncio.create_task(job(2))
    r1 = await t1
    r2 = await t2
    print(r1, r2)

asyncio.run(main())
```

### 5.2 gather：批量等待（常用但要理解异常语义）
```python
results = await asyncio.gather(job(1), job(2), job(3))
```

注意点（工程里经常踩坑）：
- 默认行为：其中一个抛异常，`gather` 会立刻向上抛；其它任务是否被取消、是否仍在跑，容易让逻辑变复杂（尤其当你混用 create_task/gather 时）。
- `return_exceptions=True` 会把异常当结果返回，但你必须自己分类处理，代码可读性会下降。

### 5.3 TaskGroup：结构化并发（Python 3.11+ 推荐主力）
**TaskGroup = 把一组并发任务的生命周期约束在一个作用域里**，退出作用域时自动等待所有任务结束，并提供更好的失败/取消语义。

```python
import asyncio

async def job(i):
    await asyncio.sleep(0.1)
    return i * 10

async def main():
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(job(i)) for i in range(5)]
    results = [t.result() for t in tasks]
    print(results)

asyncio.run(main())
```

#### TaskGroup 的关键语义
- 退出 `async with` 时，会 **隐式等待组内所有任务** 完成（无需你手工 `await` 每个 task）。
- 如果组内任务发生异常：
  - TaskGroup 会取消同组其它任务，让它们尽快收尾
  - 最终抛出 **ExceptionGroup**（见下一节），把多个异常一起带出来

> 工程建议：**“并发一组事情”优先用 TaskGroup，而不是散落的 create_task + gather。**

---

## 6. 3.11 异常体系：ExceptionGroup 与 except*

并发时可能出现“多个任务同时失败”。Python 3.11 引入：
- `ExceptionGroup` / `BaseExceptionGroup`
- `except*`：按类型批量捕获异常组中的子异常

```python
import asyncio

async def bad_value():
    raise ValueError("bad value")

async def bad_runtime():
    raise RuntimeError("bad runtime")

async def main():
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(bad_value())
            tg.create_task(bad_runtime())
    except* ValueError as eg:
        print("ValueError group:", eg.exceptions)
    except* RuntimeError as eg:
        print("RuntimeError group:", eg.exceptions)

asyncio.run(main())
```

### 6.1 工程化异常处理建议
- 用 `except*` 精准处理你关心的异常类型
- 其余异常继续向上抛，让调用方做兜底（避免吞错）
- 结合日志把 `eg.exceptions` 展开打印（否则定位很痛苦）

---

## 7. 超时：asyncio.timeout（3.11+）与取消语义

### 7.1 asyncio.timeout：对“代码块”施加超时（推荐）
```python
import asyncio

async def slow():
    await asyncio.sleep(2)

async def main():
    try:
        async with asyncio.timeout(1.0):
            await slow()
    except TimeoutError:
        print("timeout!")

asyncio.run(main())
```

### 7.2 重要：超时本质是“取消当前任务”
- `asyncio.timeout` 会在超时点 **取消当前任务**，然后抛 `TimeoutError`（内部是 `CancelledError` 转换）。
- 因此你要确保协程能正确响应取消：资源清理写在 `finally` 里。

### 7.3 shield：避免超时取消“底层任务”（慎用）
如果你想“超时只影响等待，不影响被等待任务”，可以 `asyncio.shield(task)`。
但这很容易制造“后台任务继续跑”的泄漏风险，工程上要非常谨慎（通常需要额外的生命周期管理）。

---

## 8. 并发控制与背压：Semaphore / Queue / as_completed / 限流

### 8.1 Semaphore：限制并发数（最常用）
典型：对外部 API、数据库、远端服务做并发保护。

```python
import asyncio

async def fetch(i, sem):
    async with sem:
        await asyncio.sleep(0.2)
        return i

async def main():
    sem = asyncio.Semaphore(5)  # 最多 5 个并发
    results = await asyncio.gather(*[
        fetch(i, sem) for i in range(50)
    ])
    print(len(results))

asyncio.run(main())
```

要点：
- 推荐 `async with sem`，自动 acquire/release，避免死锁
- 限并发是“保护下游”的第一道防线

### 8.2 Queue：工人池模型 + 背压（适合流水线/长跑服务）
`Queue(maxsize=...)` 的 maxsize 就是背压阀门：生产太快会阻塞 `put`，从而控制内存与并发。

```python
import asyncio

async def worker(q: asyncio.Queue):
    while True:
        item = await q.get()
        try:
            await asyncio.sleep(0.05)  # 处理 item
        finally:
            q.task_done()

async def main():
    q = asyncio.Queue(maxsize=100)

    async with asyncio.TaskGroup() as tg:
        for _ in range(10):
            tg.create_task(worker(q))

        for i in range(1000):
            await q.put(i)

        await q.join()
        # 这里 worker 仍在 while True：工程上通常用哨兵值让 worker 退出，
        # 或记录任务并在结束前 cancel（按你的业务语义选择）

asyncio.run(main())
```

### 8.3 as_completed：谁先完成先消费（流式结果）
适合“多路并发请求，尽快处理最快返回的结果”：
```python
import asyncio

async def job(i):
    await asyncio.sleep(0.1 + i * 0.01)
    return i

async def main():
    aws = [job(i) for i in range(10)]
    for fut in asyncio.as_completed(aws):
        r = await fut
        print("got", r)

asyncio.run(main())
```

### 8.4 限流（Rate limit）怎么做
- **限并发**：Semaphore（控制同时在飞的请求数量）
- **限速**：在请求前加“令牌桶/漏桶”的 async 实现（或简单 `sleep` 间隔）
- 实战中常组合：`Semaphore`（并发） + 超时 + 重试 + 熔断/退避

---

## 9. 常用同步原语：Lock / Event / Condition

这些用于协调多个协程之间的共享状态（注意：它们不是线程锁，是 asyncio 内部的等待原语）。

- `asyncio.Lock`：互斥访问共享资源
- `asyncio.Event`：一个信号，多方等待
- `asyncio.Condition`：更复杂的条件等待（类似“带锁的 wait/notify”）

示例：Lock
```python
import asyncio

lock = asyncio.Lock()
counter = 0

async def inc():
    global counter
    async with lock:
        counter += 1

async def main():
    async with asyncio.TaskGroup() as tg:
        for _ in range(1000):
            tg.create_task(inc())
    print(counter)

asyncio.run(main())
```

---

## 10. 典型实战场景

### 10.1 高并发 HTTP I/O
建议组合：
- `TaskGroup`：组织并发任务生命周期
- `Semaphore`：保护下游/防止本机资源耗尽
- `asyncio.timeout`：请求/整体超时
- `except*`：分类处理并发异常

### 10.2 异步 Web 服务（FastAPI/Starlette）
重点：
- handler 内不要阻塞（不要 `time.sleep()`）
- CPU 重活用 `asyncio.to_thread()` 或进程池
- 数据库用 async driver（或 thread pool 包装同步 driver）

### 10.3 CPU 密集任务（正确姿势）
- 轻度阻塞/兼容旧库：`await asyncio.to_thread(func, *args)`
- 重 CPU：`ProcessPoolExecutor`（注意序列化开销与进程数）

---

## 11. 调试、观测与踩坑清单

### 11.1 常见坑
- 忘了 `await`：协程对象创建了但没执行
- 协程里写阻塞代码：卡死事件循环
- 无上限 create_task：瞬间创建大量任务导致内存/调度炸
- 吞掉取消：`except Exception:` 把 `CancelledError` 吃掉，导致任务无法退出

### 11.2 调试建议
- 开启 debug：
  - `asyncio.run(main(), debug=True)`
  - 或环境变量 `PYTHONASYNCIODEBUG=1`
- 给任务命名（便于日志定位）：
  - `asyncio.create_task(coro, name="...")`
  - `tg.create_task(coro, name="...")`

---

## 12. 推荐练习
1) 写一个“并发抓取 100 个 URL”的脚本：
   - 并发上限 10（Semaphore）
   - 单请求超时 2s（asyncio.timeout）
   - 失败重试 2 次（指数退避）
   - 用 TaskGroup 组织生命周期、except* 分类异常

2) 写一个 Queue 工人池：
   - 生产 1 万条任务
   - 10 个 worker 消费
   - 观察 maxsize 不同对内存与吞吐的影响

3) 故意制造两个任务同时报错：
   - 用 except* 分类型捕获并统计

---

## 参考资料
- Python 官方文档：asyncio
  - https://docs.python.org/3/library/asyncio.html
- `asyncio.TaskGroup`（3.11+）
  - https://docs.python.org/3/library/asyncio-task.html#task-groups
- PEP 654：Exception Groups and except*
  - https://peps.python.org/pep-0654/
- `asyncio.timeout`（3.11+）
  - https://docs.python.org/3/library/asyncio-task.html#asyncio.timeout
