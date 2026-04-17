# Python Async 异步编程完整教程 (Python 3.11+)

## 目录

1. [基础概念](#基础概念)
2. [核心原理](#核心原理)
3. [语法基础](#语法基础)
4. [常用场景](#常用场景)
5. [并发控制](#并发控制)
6. [Python 3.11+ 新特性](#python-311-新特性)
7. [高级用法](#高级用法)
8. [最佳实践](#最佳实践)
9. [常见陷阱](#常见陷阱)

---

## 基础概念

### 并发 vs 并行

| 概念 | 说明 | 适用场景 |
|------|------|----------|
| **并发 (Concurrency)** | 多个任务在** overlapping 时间段**内执行，不一定同时 | I/O-bound 任务 |
| **并行 (Parallelism)** | 多个任务**同时**在不同 CPU 核心执行 | CPU-bound 任务 |

### 不同并发模型对比

| 模型 | 实现方式 | 线程/进程数 | 适用场景 |  pros | cons |
|------|----------|-------------|----------|-------|------|
| **多线程 (Threading)** | OS 线程调度 | 多线程 | I/O-bound | 成熟，容易理解 | GIL 限制，线程开销大，同步复杂 |
| **多进程 (Multiprocessing)** | 多进程并行 | 多进程 | CPU-bound | 绕过 GIL，真并行 | 进程开销大，通信复杂 |
| **异步 I/O (Async I/O)** | 单线程协程 | 单线程 | I/O-bound | 开销小，高并发，无锁竞争 | 需要全栈异步代码，阻塞调用会阻塞整个程序 |

### 异步编程的核心思想

> 就像国际象棋大师同时对多个人下棋：  
> 大师 (CPU) 只一个人，每次只走一步，但他会在每个对手思考的间隙去走其他桌子。这样一个大师就能同时处理 20+ 盘棋，总时间从 12 小时降到 1 小时。

异步编程使用**单线程**通过**协作式多任务**处理多个 I/O-bound 任务：
- 当一个任务在等待 I/O 完成时，主动让出控制权给事件循环
- 事件循环去执行其他已经就绪的任务
- I/O 完成后恢复执行

---

## 核心原理

### 主要组件

```
┌─────────────────────────────────────┐
│             Event Loop              │
│  调度协程，处理 I/O 事件，切换任务    │
└───────────────┬─────────────────────┘
                │
        ┌───────┴───────┐
        ▼               ▼
    ┌───────┐       ┌───────┐
    │ Task 1│       │ Task 2│
    │await  │       │await  │
    └───┬───┘       └───┬───┘
        │                │
        ▼                ▼
    I/O 操作 → 挂起 → 等待 OS 通知 → 恢复执行
```

### 工作流程

1. **协程 (Coroutine)**：使用 `async def` 定义，可以在 `await` 处暂停执行
2. **事件循环 (Event Loop)**：负责调度所有协程，管理 I/O 事件
3. **挂起与恢复**：当协程遇到 `await` 等待 I/O 时，挂起并让出 CPU，事件循环运行其他协程
4. **回调**：当 I/O 完成，OS 通知事件循环，事件循环恢复等待的协程继续执行

### 协作式多任务 vs 抢占式多任务

- **抢占式 (Preemptive)**：OS 决定什么时候切换线程，你无法控制 (threading)
- **协作式 (Cooperative)**：**任务主动**让出控制权 (`await`)，只有在 `await` 时才会切换 (asyncio)

---

## 语法基础

### async / await

```python
import asyncio

# async def 定义协程函数
async def hello(name: str) -> str:
    # await 暂停当前协程，等待结果返回后继续
    await asyncio.sleep(1)  # 这里主动让出控制权
    return f"Hello, {name}!"

# 入口函数通常也是 async
async def main():
    # 调用协程函数得到协程对象，必须 await 才能执行
    result = await hello("World")
    print(result)

# asyncio.run() 启动事件循环，运行入口协程 (Python 3.7+)
if __name__ == "__main__":
    asyncio.run(main())
```

**规则：**
- `async def` 内可以使用 `await`, `return`, `yield`
- `await` 只能出现在 `async def` 内部
- 直接调用协程函数不会执行，只会返回协程对象，必须由事件循环调度

### 创建任务并发执行

使用 `asyncio.create_task()` 将协程包装成 `Task` 并立即调度：

```python
async def count(name: str, n: int):
    for i in range(n):
        print(f"{name}: {i}")
        await asyncio.sleep(1)

async def main():
    # 创建两个任务，它们会并发执行
    task1 = asyncio.create_task(count("A", 3))
    task2 = asyncio.create_task(count("B", 3))
    
    # 等待两个任务都完成
    await task1
    await task2

asyncio.run(main())
```

### asyncio.gather() - 批量并发

`gather` 用于同时运行多个协程/任务，并收集所有结果：

```python
async def fetch(url: str) -> str:
    # 模拟网络请求
    await asyncio.sleep(1)
    return f"Response from {url}"

async def main():
    urls = ["https://api1.com", "https://api2.com", "https://api3.com"]
    
    # 同时发起所有请求，等待全部完成后返回结果列表
    results = await asyncio.gather(*[fetch(url) for url in urls])
    
    for url, result in zip(urls, results):
        print(f"{url}: {result}")

asyncio.run(main())
```

`gather` 特点：
- 返回结果顺序和输入顺序一致
- 如果任何一个任务失败，默认会立即抛出异常
- 使用 `return_exceptions=True` 可以让其他任务继续执行，异常会作为结果返回

---

## 常用场景

### 1. 并发网络请求

这是异步编程最常见的使用场景：

```python
import asyncio
import aiohttp  # 异步 HTTP 客户端

async def download_page(session: aiohttp.ClientSession, url: str) -> str:
    async with session.get(url) as response:
        return await response.text()

async def download_all(urls: list[str]) -> list[str]:
    async with aiohttp.ClientSession() as session:
        # 创建所有任务并发下载
        tasks = [download_page(session, url) for url in urls]
        return await asyncio.gather(*tasks)

# 使用
urls = [
    "https://www.google.com",
    "https://www.github.com",
    "https://www.python.org"
]

asyncio.run(download_all(urls))
```

优势：数千个并发连接只需要一个线程，资源占用远小于多线程。

### 2. 异步爬虫

```python
from typing import List
import asyncio
import aiohttp

class AsyncCrawler:
    def __init__(self, concurrency: int = 10):
        self.concurrency = concurrency  # 控制并发度
        self.semaphore = asyncio.Semaphore(concurrency)
    
    async def crawl(self, url: str) -> str:
        async with self.semaphore:  # 限制并发量，避免过载
            print(f"Crawling {url}")
            async with aiohttp.ClientSession() as session:
                async with session.get(url) as resp:
                    await asyncio.sleep(0.5)
                    return await resp.text()
    
    async def run(self, urls: List[str]) -> List[str]:
        tasks = [self.crawl(url) for url in urls]
        return await asyncio.gather(*tasks)

if __name__ == "__main__":
    crawler = AsyncCrawler(concurrency=20)
    asyncio.run(crawler.run(urls))
```

### 3. 异步数据库操作

许多主流数据库都有异步驱动：

```python
# PostgreSQL with asyncpg
import asyncpg

async def get_users():
    conn = await asyncpg.connect('postgresql://user:pass@localhost/db')
    users = await conn.fetch('SELECT * FROM users')
    await conn.close()
    return users

# MySQL with aiomysql
import aiomysql

async def get_data():
    pool = await aiomysql.create_pool(host='127.0.0.1', port=3306,
                                      user='root', password='', db='mysql')
    async with pool.acquire() as conn:
        async with conn.cursor() as cur:
            await cur.execute("SELECT * FROM table")
            result = await cur.fetchall()
    pool.close()
    await pool.wait_closed()
    return result
```

### 4. 异步文件 I/O (Python 3.9+)

```python
import asyncio

async def read_large_file(path: str) -> str:
    # aiofiles 是最常用的异步文件操作库
    import aiofiles
    async with aiofiles.open(path, 'r') as f:
        return await f.read()

async def main():
    content = await read_large_file("/path/to/large_file.txt")
    print(len(content))

asyncio.run(main())
```

### 5. 多个生产者 - 消费者模式

```python
import asyncio
from typing import Any

async def producer(queue: asyncio.Queue, count: int):
    for i in range(count):
        await asyncio.sleep(0.1)  # 模拟生产耗时
        item = f"item-{i}"
        await queue.put(item)
        print(f"Produced {item}")
    await queue.put(None)  # 结束信号

async def consumer(queue: asyncio.Queue, consumer_id: int):
    while True:
        item = await queue.get()
        if item is None:
            queue.put(None)  # 传递结束信号给其他消费者
            break
        print(f"Consumer {consumer_id} processing {item}")
        await asyncio.sleep(0.5)  # 模拟处理耗时
        queue.task_done()

async def main():
    queue: asyncio.Queue[Any] = asyncio.Queue(maxsize=10)
    
    # 一个生产者，两个消费者
    p = producer(queue, 20)
    c1 = consumer(queue, 1)
    c2 = consumer(queue, 2)
    
    await asyncio.gather(p, c1, c2)

asyncio.run(main())
```

---

## 并发控制

### 1. Semaphore (信号量) - 限制并发数

当你有 1000 个 URL 需要爬，但不想同时开 1000 个连接：

```python
import asyncio

# 限制最大并发数为 10
semaphore = asyncio.Semaphore(10)

async def fetch_with_limit(url: str):
    async with semaphore:  # 超过限制会在这里等待
        # 执行请求
        await asyncio.sleep(1)
        return f"Done {url}"

async def main():
    urls = [f"url-{i}" for i in range(100)]
    tasks = [fetch_with_limit(url) for url in urls]
    results = await asyncio.gather(*tasks)
    print(f"Completed {len(results)} requests")

asyncio.run(main())
```

### 2. Queue - 动态任务队列

适合生产者消费者模式，自动平衡生产消费速率：

```python
async def worker(queue: asyncio.Queue, results: list):
    while True:
        url = await queue.get()  # 如果队列为空会阻塞等待
        try:
            result = await process_url(url)
            results.append(result)
        finally:
            queue.task_done()  # 必须调用 task_done()

async def main():
    queue = asyncio.Queue(maxsize=100)
    results = []
    
    # 启动 5 个工作协程
    workers = [asyncio.create_task(worker(queue, results)) for _ in range(5)]
    
    # 放入所有任务
    for url in urls:
        await queue.put(url)
    
    # 等待所有任务处理完成
    await queue.join()
    
    # 取消工作协程
    for w in workers:
        w.cancel()

asyncio.run(main())
```

### 3. Lock - 异步锁

虽然异步单线程，但某些场景仍需要锁：

```python
import asyncio

# 共享资源需要保护的场景
lock = asyncio.Lock()
shared_counter = 0

async def increment():
    global shared_counter
    async with lock:
        # 临界区 - 一次只有一个协程执行这里
        # 如果你在这里有非原子操作或需要保护的状态
        current = shared_counter
        await asyncio.sleep(0.1)  # 如果这里让出，可能多个协程都读到相同 current
        shared_counter = current + 1

async def main():
    global shared_counter
    tasks = [increment() for _ in range(10)]
    await asyncio.gather(*tasks)
    print(f"Final counter: {shared_counter}")  # 输出 10

asyncio.run(main())
```

> **注意：** 在纯异步单线程中，大部分时候不需要锁。只有当你在协程中 `await` 时共享状态可能被修改，才需要锁。

### 4. Condition - 条件变量

```python
import asyncio

async def consumer(condition: asyncio.Condition):
    async with condition:
        await condition.wait()  # 等待生产者通知
        print("Consumer got the signal")

async def producer(condition: asyncio.Condition):
    await asyncio.sleep(1)
    async with condition:
        condition.notify_all()  # 通知所有等待者

async def main():
    condition = asyncio.Condition()
    await asyncio.gather(consumer(condition), producer(condition))

asyncio.run(main())
```

### 5. Event - 事件通知

```python
import asyncio

async def waiter(event: asyncio.Event):
    print("Waiting for event...")
    await event.wait()  # 阻塞直到事件被设置
    print("Event triggered!")

async def setter(event: asyncio.Event):
    await asyncio.sleep(2)
    event.set()  # 触发事件

async def main():
    event = asyncio.Event()
    await asyncio.gather(waiter(event), setter(event))

asyncio.run(main())
```

---

## Python 3.11+ 新特性

### 1. Task Groups (结构化并发) ⭐️

Python 3.11 引入了 `asyncio.TaskGroup`，这是结构化并发的重大改进，比传统的 `gather` 和手动创建 `Task` 更安全、更清晰：

**传统方式 (Python < 3.11):**
```python
async def main():
    tasks = []
    for param in params:
        tasks.append(asyncio.create_task(run_some_task(param)))
    # 需要手动收集和等待
    await asyncio.gather(*tasks)
```

**TaskGroup 方式 (Python 3.11+):**
```python
async def main():
    async with asyncio.TaskGroup() as tg:
        for param in params:
            tg.create_task(run_some_task(param))
    # exit async with 时自动等待所有任务完成
```

**完整示例：**
```python
import asyncio
import time

async def compute(name: str, seconds: float):
    print(f"Starting {name}")
    await asyncio.sleep(seconds)
    print(f"Finished {name} in {seconds}s")
    return f"result-{name}"

async def main():
    start = time.time()
    
    async with asyncio.TaskGroup() as tg:
        tg.create_task(compute("task1", 1))
        tg2 = tg.create_task(compute("task2", 2))
        tg3 = tg.create_task(compute("task3", 1.5))
    
    print(f"Total time: {time.time() - start:.2f}s")
    print(f"Result of task2: {tg2.result()}")

asyncio.run(main())
```

输出：
```
Starting task1
Starting task2
Starting task3
Finished task1 in 1.0s
Finished task3 in 1.5s
Finished task2 in 2.0s
Total time: 2.01s
Result of task2: result-task2
```

**TaskGroup 优势：**
- 自动等待所有子任务完成，不需要手动 gather
- 如果一个子任务失败，**所有其他子任务会被自动取消** (结构化并发原则)
- 异常传播清晰
- 代码结构更直观，作用域明确

### 2. Exception Groups 和 except* ⭐️

TaskGroup 依赖 Exception Groups 处理多个并发任务的异常：

```python
async def failing_task(name: str):
    await asyncio.sleep(0.1)
    raise ValueError(f"Error in {name}")

async def main():
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(failing_task("A"))
            tg.create_task(failing_task("B"))
    except* ValueError as eg:
        for i, exc in enumerate(eg.exceptions):
            print(f"Exception {i+1}: {exc}")

asyncio.run(main())
```

输出：
```
Exception 1: Error in A
Exception 2: Error in B
```

`except*` 语法允许你按类型过滤异常组中的异常，处理不同类型的错误。

### 3. 超时处理改进 (TaskGroups 结合 asyncio.timeout)

```python
async def slow_operation():
    await asyncio.sleep(10)
    return "Done"

async def main():
    # Python 3.11+ 推荐写法，配合 TaskGroup
    async with asyncio.timeout(5):  # 超时自动取消
        result = await slow_operation()
```

代替旧写法：
```python
# 旧写法
result = await asyncio.wait_for(slow_operation(), timeout=5)
```

新写法更灵活，可以包围任意代码块。

### 4. Task 取消改进：`uncancel()`

```python
# Python 3.11+ 新增
try:
    await some_long_task()
except asyncio.CancelledError:
    # 如果你真的想要抑制取消，需要调用 uncancel()
    asyncio.current_task().uncancel()
    # 然后继续执行清理工作
```

---

## 高级用法

### 1. Async Context Managers (async with)

用于需要异步设置和清理的资源：

```python
class AsyncDBConnection:
    async def __aenter__(self):
        # 异步连接
        self.conn = await asyncpg.connect(...)
        return self.conn
    
    async def __aexit__(self, exc_type, exc, tb):
        # 异步关闭
        await self.conn.close()

# 使用
async with AsyncDBConnection() as conn:
    await conn.fetch("SELECT * FROM table")
```

标准库和第三方库中常见：
- `aiohttp.ClientSession.get()`
- `aiofiles.open()`
- 异步锁、信号量

### 2. Async Iterators (async for)

用于异步生成的序列：

```python
import aiohttp

async def fetch_pages(urls):
    async with aiohttp.ClientSession() as session:
        for url in urls:
            async with session.get(url) as resp:
                yield await resp.text()

# 使用 async for 迭代
async def main():
    async for page in fetch_pages(urls):
        process(page)
```

也可以写异步生成器表达式：
```python
pages = [page async for page in fetch_pages(urls)]
```

### 3. 在异步代码中运行同步代码

如果你需要调用阻塞的同步函数（比如一些不支持异步的第三方库），可以使用 `loop.run_in_executor`:

```python
import asyncio
import requests  # 同步库

def blocking_request(url: str) -> str:
    # 这个调用是阻塞的
    response = requests.get(url)
    return response.text

async def fetch_async(url: str) -> str:
    loop = asyncio.get_running_loop()
    # 在线程池中运行，不会阻塞事件循环
    result = await loop.run_in_executor(None, blocking_request, url)
    return result

async def main():
    result = await fetch_async("https://www.example.com")
    print(result)

asyncio.run(main())
```

对于 CPU 密集型的同步代码，可以使用 ProcessPoolExecutor:

```python
from concurrent.futures import ProcessPoolExecutor

cpu_executor = ProcessPoolExecutor()

async def cpu_heavy_work(data):
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(cpu_executor, cpu_bound_func, data)
    return result
```

### 4. 异步迭代器模式 - 实时数据流

```python
import asyncio
from typing import AsyncGenerator

async def stream_data() -> AsyncGenerator[str, None]:
    """生成器函数，每次 yield 一块数据"""
    for i in range(10):
        await asyncio.sleep(0.5)
        yield f"data chunk {i}"

async def consume_stream():
    async for chunk in stream_data():
        print(f"Received: {chunk}")

asyncio.run(consume_stream())
```

### 5. 自定义事件循环策略 - uvloop

uvloop 是 libuv 实现的事件循环，比默认 asyncio 事件循环快很多：

```bash
pip install uvloop
```

```python
import asyncio
import uvloop

async def main():
    # your code here
    await asyncio.sleep(1)

# 使用 uvloop 代替默认事件循环
asyncio.set_event_loop_policy(uvloop.EventLoopPolicy())
asyncio.run(main())
```

在生产环境的高并发服务中推荐使用。

### 6. 任务监控与自省

```python
async def main():
    # 获取当前运行的任务
    loop = asyncio.get_running_loop()
    tasks = asyncio.all_tasks(loop)
    print(f"Total running tasks: {len(tasks)}")
    
    for task in tasks:
        print(f"  - {task.get_name()}, done: {task.done()}, cancelled: {task.cancelled()}")
    
    # 获取当前任务
    current = asyncio.current_task()
    print(f"Current task: {current}")
```

### 7. AnyIO - 统一异步接口

AnyIO 允许你写出兼容 asyncio 和 trio 的代码，并提供了更多高级工具：

```bash
pip install anyio
```

```python
import anyio

async def child(x):
    await anyio.sleep(0.1)
    return x * 2

async def main():
    async with anyio.create_task_group() as tg:
        tg.start_soon(child, 1)
        tg.start_soon(child, 2)

anyio.run(main)
```

优点：
- 支持 asyncio 和 trio 后端
- 更好的取消和超时 API
- 异步锁、信号量、队列的改进实现
- 官方推荐用于新库

---

## 最佳实践

### 1. 选择正确的并发模型

| 任务类型 | 推荐方案 |
|---------|---------|
| I/O 密集型，大量并发连接 | **asyncio** |
| I/O 密集型，少量并发 | 同步代码就够了 |
| CPU 密集型 | **multiprocessing** 或 ProcessPoolExecutor |
| 混合 I/O 和 CPU | asyncio + run_in_executor (ProcessPool) |

### 2. 避免阻塞事件循环

这是异步编程中**最常见**的错误：

```python
# ❌ 错误 - 在协程中调用阻塞同步函数，会阻塞整个事件循环
import time
import requests

async def bad_fetch(url):
    # requests.get 是阻塞的！整个程序卡住直到返回
    return requests.get(url).text

# ✅ 正确 - 使用异步客户端或将阻塞代码放到线程池
import aiohttp
async def good_fetch(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as resp:
            return await resp.text()
```

规则：
- **异步代码路径中，所有 I/O 操作必须都是异步的**
- 如果必须用同步库，使用 `loop.run_in_executor`

### 3. 使用结构化并发 (Python 3.11+)

优先使用 `asyncio.TaskGroup` 而不是手动创建 `Task` 和 `gather`。好处：
- 自动等待所有子任务
- 异常安全，一个失败全部取消
- 资源不会泄漏
- 代码结构更清晰

### 4. 合理控制并发度

不要无限制地创建成千上万的任务：
```python
# 限制并发数，避免压倒远程服务器
semaphore = asyncio.Semaphore(20)  # 最多 20 个并发

async def fetch(url):
    async with semaphore:
        # 实际请求
```

### 5. 正确处理异常

- `asyncio.gather()` 默认会在第一个异常时立即失败
- 使用 `return_exceptions=True` 如果你想让其他任务完成
- TaskGroup 会自动取消剩下的任务，符合结构化并发原则
- 使用 `except*` 处理 ExceptionGroup 中的多种异常

### 6. 正确关闭资源

使用 `async with` 自动管理资源生命周期：
```python
# ✅ 好的写法 - 自动关闭
async with aiohttp.ClientSession() as session:
    async with session.get(url) as resp:
        # 工作完成后自动关闭

# ❌ 避免手动管理，容易忘记关闭
session = aiohttp.ClientSession()
# ... work ...
# 可能忘记 close
```

---

## 常见陷阱

### 陷阱 1：忘记 await 协程

```python
async def foo():
    await asyncio.sleep(1)
    print("foo done")

async def main():
    foo()  # ❌ 这不会执行！只创建了协程对象就丢掉了
    await foo()  # ✅ 正确
```

如果不 `await`，协程永远不会被调度。Python 通常会给你发出警告。

### 陷阱 2：在 async 函数中使用同步 sleep/time

```python
import time

async def bad():
    time.sleep(1)  # ❌ 阻塞整个事件循环！这一秒什么别的都做不了

async def good():
    await asyncio.sleep(1)  # ✅ 让出 CPU，其他任务可以运行
```

### 陷阱 3：过度并发，不限制并发量

```python
urls = list_of_10000_urls
# ❌ 一下创建 10000 个并发请求，可能被远程服务器封禁，也占用大量文件描述符
await asyncio.gather(*[fetch(url) for url in urls])

# ✅ 使用信号量限制并发
sem = asyncio.Semaphore(20)
async def limited_fetch(url):
    async with sem:
        return await fetch(url)
await asyncio.gather(*[limited_fetch(url) for url in urls])
```

### 陷阱 4：捕获 CancelledError 但不调用 uncancel()

```python
# Python 3.11+
try:
    await long_running_task()
except asyncio.CancelledError:
    # 如果你想抑制取消，必须调用 uncancel()
    asyncio.current_task().uncancel()  # ✅
    # 做清理工作...
```

不调用 `uncancel()` 会让任务保持取消状态。

### 陷阱 5：在异步代码中使用同步锁/同步原语

```python
import threading
lock = threading.Lock()

async def bad():
    with lock:  # ❌ 这不起作用，而且会阻塞事件循环
        # ...

# ✅ 使用 asyncio.Lock
import asyncio
lock = asyncio.Lock()
async def good():
    async with lock:
        # ...
```

### 陷阱 6：忘记调用 Queue.task_done()

```python
async def worker(queue):
    while True:
        item = await queue.get()
        # 处理 item...
        queue.task_done()  # ✅ 必须调用，否则 join() 会一直等待
```

---

## 总结

Python 3.11+ 的 asyncio 已经非常成熟：

- **核心语法**: `async def` / `await` / `async with` / `async for`
- **并发方式**: `create_task` / `gather` / **TaskGroup** (推荐 3.11+)
- **并发控制**: Semaphore / Queue / Lock / Event / Condition
- **新特性**: TaskGroup (结构化并发) + Exception Groups + `except*` + 超时改进
- **生态**: aiohttp, asyncpg, aiomysql, aiofiles, AnyIO, uvloop

**学习路线：**
1. 掌握基础语法 `async/await`
2. 理解事件循环和协程调度原理
3. 学会使用 TaskGroup 做并发 (Python 3.11+)
4. 掌握信号量、队列等并发控制原语
5. 了解如何正确集成同步代码
6. 学习第三方异步库的使用

---

## 进一步阅读

- [官方 asyncio 文档](https://docs.python.org/3/library/asyncio.html)
- [PEP 654 - Exception Groups and except*](https://peps.python.org/pep-0654/)
- [Real Python: Async IO in Python: A Complete Walkthrough](https://realpython.com/async-io-python/)
- [AnyIO 文档](https://anyio.readthedocs.io/)
- [uvloop](https://github.com/MagicStack/uvloop)
