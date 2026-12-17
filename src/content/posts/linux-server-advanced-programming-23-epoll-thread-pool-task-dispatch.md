---
title: "Linux 服务器高阶编程（23）：epoll 线程池的任务分发与动态扩缩容"
published: 2026-12-13T00:00:00Z
updated: 2026-12-13T00:00:00Z
description: "梳理 epoll 就绪事件如何转为线程池任务，记录环形队列的入队与出队、条件变量唤醒、工作线程扩缩容，以及连接接入和响应流程。"
image: ""
tags:
  - Linux
  - Socket
  - epoll
  - 线程池
  - 任务队列
  - 条件变量
  - 学习笔记
category: Linux 服务器高阶编程
draft: false
pinned: false
comment: true
readingTime: 17
lang: zh_CN
---

# Linux 服务器高阶编程（23）：epoll 线程池的任务分发与动态扩缩容

## 一、一个客户端走两遍

第一遍是建立连接，第二遍是处理连接上的请求。两遍都经过 `epoll_wait` 和同一个线程池，但任务中携带的函数和文件描述符不同。

```text
                      epoll_wait 返回就绪事件
                               │
             ┌─────────────────┴─────────────────┐
       就绪的是监听 socket                  就绪的是已连接 socket
       accept_busines + server_sock         response_busines + client_sock
             └─────────────────┬─────────────────┘
                               ↓
               producer_add_task(pt, tmp)  入队
                               ↓
          bs_list 环形队列 ←→ consumer_bs 取走一项
                               ↓
                解锁后执行 tmp.busines(tmp.arg)
                               ↓
                 忙线程计数减一，继续等下一项
```

假设监听描述符为 `3`。有客户端连接时，主线程把“用 `3` 接入新连接”作为任务投递。某个消费者调用 `accept` 得到 `8`，将 `8` 注册到 epoll。后来客户端发来请求，`epoll_wait` 返回的是 `8`，主线程投递“处理 `8` 上的数据”。第二次取任务的完全可能是另一个消费者。线程可以换，连接要靠正确的 fd 或连接上下文来识别。

### 1. 任务为什么只需要两个成员

```c
typedef struct {
    void *(*busines)(void *);
    void *arg;
} task_t;
```

- `busines`：函数指针，决定做什么。
- `arg`：执行时用什么参数。存放任务不等于执行任务，更不是再次创建线程。
- 消费者只需调用 `tmp.busines(tmp.arg)`。以后增加新的业务函数，不必在每个工作线程里继续加判断。

### 2. 线程池里的三组数

| 类别 | 字段 | 含义 |
| --- | --- | --- |
| 任务队列 | `bs_list`、`max`、`cur` | 任务数组、总槽数、还没被取走的任务数 |
| 队列下标 | `front`、`reat` | 前者指向下一个写入位置，后者指向下一个取出位置 |
| 线程数量 | `thread_min`、`thread_max` | 消费者数量的下限和上限，还把最小值当作每次调整的步长 |
| 线程状态 | `thread_alive`、`thread_busy` | 现有消费者数、正在执行任务的消费者数，差值是空闲数 |
| 池的控制 | `thread_shutdown`、`thread_exitcode` | 整个池的运行开关、计划让多少个空闲线程自行退出 |
| 线程标识 | `ctids`、`mid` | 消费者线程 ID 数组、管理者线程 ID |
| 同步 | `lock`、`NOT_FULL`、`NOT_EMPTY` | 互斥锁、等待空槽的条件变量、等待任务的条件变量 |

看日志先检查：`0 ≤ cur ≤ max`，`0 ≤ busy ≤ alive`，`idle = alive - busy`。

开关方向：`while (pt->thread_shutdown)` 表示值为真时池在运行，变成 0 才停止。`thread_exitcode` 则是缩容名额，不是全池关闭信号。

## 二、生产者

### 1. 为什么不能直接往数组里写

主线程只有一个，但消费者可能同时取任务。一次入队需要同时改变槽位内容、写入下标和任务总数；只保护其中一步，消费者就可能看到不一致的队列。队列满了也不能继续覆盖旧任务，此时生产者等的是“有空位”。

```c
pthread_mutex_lock(&pt->lock);
while (pt->thread_shutdown && pt->cur == pt->max) {
    pthread_cond_wait(&pt->NOT_FULL, &pt->lock);
}
if (!pt->thread_shutdown) {
    pthread_mutex_unlock(&pt->lock);
} else {
    pt->bs_list[pt->front] = tmp;
    pt->front = (pt->front + 1) % pt->max;
    ++pt->cur;
    pthread_cond_signal(&pt->NOT_EMPTY);
    pthread_mutex_unlock(&pt->lock);
}
```

不是占着锁睡觉。等待时它把锁交出去，消费者才有机会取任务；等它正常返回，当前线程已经重新拿到锁。唤醒只表示值得再检查一次，所以等待条件写 `while`，而不是醒来就无条件写数组。

### 2. 下标怎样绕回去

假设 `max = 3`，初始两个下标都为 0。下表列出每次操作结束后的状态，最后一列按将来被取走的顺序写，不是物理存储顺序。

| 操作 | front（下次写） | reat（下次取） | cur | 还在排队 |
| --- | ---: | ---: | ---: | --- |
| 初始 | 0 | 0 | 0 | 空 |
| 写 A 到 0 | 1 | 0 | 1 | A |
| 写 B 到 1 | 2 | 0 | 2 | A、B |
| 写 C 到 2 | 0 | 0 | 3 | A、B、C，已满 |
| 消费者取 A | 0 | 1 | 2 | B、C |
| 写 D 到 0 | 1 | 1 | 3 | B、C、D，已满 |

这就解释了为什么不能单凭 `front == reat` 认定队列为空：初始时两者相等，写满后也相等。这里用 `cur == 0` 判空，用 `cur == max` 判满。取出 A 后，即使 A 的业务还没做完，原来的 0 号槽也已经能放 D。

## 三、消费者

`consumer_bs` 是消费者线程的入口。创建线程时传进来的是共享的 `pool_t *`，而每轮从队列取出的 `task_t tmp` 是这条线程自己的局部变量。

### 1. 一次循环分三段

| 阶段 | 是否持有队列锁 | 做什么 |
| --- | --- | --- |
| 等任务、取任务 | 持有；进入条件等待时临时释放 | 复查开关和队列，取走一项，移动下标，`cur--`、`thread_busy++` |
| 运行任务 | 不持有 | 通知生产者已有空槽，调用 `tmp.busines(tmp.arg)` |
| 执行完毕 | 再短暂加锁 | `thread_busy--`，回到下一次取任务 |

```c
task_t tmp = pt->bs_list[pt->reat];
pt->reat = (pt->reat + 1) % pt->max;
--pt->cur;
++pt->thread_busy;
pthread_mutex_unlock(&pt->lock);

pthread_cond_signal(&pt->NOT_FULL);
tmp.busines(tmp.arg);

pthread_mutex_lock(&pt->lock);
--pt->thread_busy;
pthread_mutex_unlock(&pt->lock);
```

**为什么先拷贝到局部变量？** 一旦解锁，生产者就能重新使用这个槽。消费者若一直拿着数组槽的地址，原来的任务可能被新任务覆盖。拷贝 `task_t` 能保存函数指针和参数指针的值，但不会自动复制 `arg` 指向的内容，后面还要检查参数的生命周期。

**为什么业务不放在锁内？** 假设 A 取出一项任务后要进行较慢的网络读写。如果它一直拿着队列锁，B 即使空闲也不能拿下一项，主线程也不能投递。此时虽然创建了多个线程，处理却被一把锁排成了串行。队列锁只负责队列和共享统计；业务自己的共享数据需要另外同步。

### 2. 两个条件变量

| 角色 | 什么时候等 | 等哪个条件 | 做完哪一步后通知对方 |
| --- | --- | --- | --- |
| 生产者 | `cur == max` | `NOT_FULL` | 入队后通知 `NOT_EMPTY` |
| 消费者 | `cur == 0`，且没有退出要求 | `NOT_EMPTY` | 出队后通知 `NOT_FULL` |

### 3. 三个时点看懂日志

假设开始有 4 个消费者，2 个已在工作，有 1 项排队。忽略其他线程带来的变化：

| 时点 | cur | alive | busy | idle |
| --- | ---: | ---: | ---: | ---: |
| 取任务前 | 1 | 4 | 2 | 2 |
| 一名空闲消费者取走任务 | 0 | 4 | 3 | 1 |
| 这名消费者完成任务 | 0 | 4 | 2 | 2 |

所以，`cur == 0` 只表示没有待取任务，不表示业务全处理完了。正常做完一项任务不改变 `alive`，消费者继续留在池里复用。

## 四、管理者

### 1. 每轮先拿到同一时刻的统计

它周期性地观察池的状态，决定是否调整消费者数量。

```c
pthread_mutex_lock(&pt->lock);
int alive = pt->thread_alive;
int busy  = pt->thread_busy;
int cur   = pt->cur;
pthread_mutex_unlock(&pt->lock);

int idle = alive - busy;
double percent = alive > 0 ? 100.0 * busy / alive : 0.0;
```

如果先读 `alive`，中间有线程退出，过一会儿再读 `busy`，两个数就可能不属于同一个时刻。先在锁内把数取齐，再在锁外分析和输出，避免打印、休眠期间占用队列锁。`100.0` 也有用：若先算整数 `busy / alive`，把 `8 / 10` 算成了 0，再乘 100 就晚了。

### 2. 两个压力信号

扩容步长 `step = thread_min`

```text
排队压力：cur >= idle
繁忙压力：busy / alive 达到约 70%
容量边界：alive + step <= thread_max

考虑扩容 = (排队压力 或 繁忙压力) 且 容量边界允许
```

- 只有两个空闲线程，却已有五项等待，说明现有空闲线程无法一次接走全部任务。
- 即使没有积压，十个线程已有八个在忙，下一波请求也可能很快占满剩余的线程。
- 必须让两个触发分支都受上限约束。

### 3. 实际扩容

`ctids` 保存的是消费者的线程 ID，不是客户端 fd。假设允许最多 12 名消费者，当前只创建了 4 名，余下的槽可以留给以后扩容。经历几轮缩容后，空位不一定连续，不能简单地把 `alive` 当作下一个数组下标。

1. 扫描 `ctids`，既不能超出 `thread_max` 个槽，也不能超出本轮计划创建的数量。
2. 按本工程约定，初始为 0 的槽可直接使用；非零槽还需根据 `if_thread_alive` 判断对应线程是否仍有效。活着的线程不能被覆盖。
3. 对可用位置创建新的 `consumer_bs`，将同一个 `pt` 传给它。新消费者开始参与原队列竞争，不需要新建第二条队列。
4. 统计实际创建成功的数量，正确维护 `thread_alive`。不要在创建失败时也把存活数加一，更不要让创建方和被创建方各加一次。

线程数起点： I/O 密集型可从 CPU 核数 × 2 估算，CPU 密集型从核数 + 1 估算。这是估算，不是说 8 核一定只能有 16 个线程，更不是最大客户端连接数。

## 五、缩容

### 1. 同时满足两个条件

```text
busy × 2 <= alive - busy          空闲线程至少是忙线程的两倍
alive - thread_min >= thread_min  减掉一批后还留得住最低数量
```

第一条也可推成 `3 × busy <= alive`，即忙线程不超过存活数的三分之一。不要误读成“忙线程少于总数的一半”。第二条检查的是减完以后，而不是只看现在是否高于最低值。

### 2. 两套方案

| 方案 | 管理者做什么 | 消费者做什么 | 需要注意 |
| --- | --- | --- | --- |
| A：管理者取消 | 每个槽保存 `tid + status`，查找空闲线程，发出 `pthread_cancel` | 配合取消与资源清理 | 要持续维护忙闲状态，管理者还要查找取消目标 |
| B：消费者配合 | 把计划缩减数写入 `thread_exitcode`，通知等待中的消费者 | 醒后检查名额，符合条件的自行扣减并退出 | 管理者不必点名，计数和退出判断必须同步 |

### 3. 对照操作顺序

管理者： 在需要缩容时，持锁设置 `thread_exitcode`，按计划数量通知 `NOT_EMPTY` 上等待的消费者。它发出的是退出请求，尚不能当作线程已经退出。

消费者一侧：空闲线程被唤醒后先重新拿锁，查看池是否关闭、是否还有退出名额以及队列是否有任务。

```text
醒来，已重新持有 lock
  ├─ 全池关闭 → 按关池路径收尾，释放锁再退出
  ├─ 满足缩容退出条件 → exitcode 减一，alive 减一，释放锁再退出
  ├─ 有任务 → 正常出队，busy 增一，解锁执行业务
  └─ 仍然无事可做 → 继续条件等待
```

## 六、两个网络业务

### 1. `accept_busines`

接入、设置监听和首次响应。入口参数对应的是监听 fd。`accept` 成功后得到一个新的客户端 fd，后续登记、欢迎语、读写和断开都针对这个新 fd。监听 fd 留在原地继续接下一位。

```c
struct epoll_event node = {0};
node.data.fd = client_sock;
node.events = EPOLLIN | EPOLLET;
epoll_ctl(epfd, EPOLL_CTL_ADD, client_sock, &node);
```

区分两个动作：`accept` 使程序拿到一条已建立的连接；`EPOLL_CTL_ADD` 让后续的 `epoll_wait` 能报告这条连接的读就绪。能收到欢迎语但再发消息没反应时，先检查新 fd 有没有成功加入正确的 `epfd`，以及下一轮是不是把它分派给了 `response_busines`。

### 2. `response_busines`：客户端发来数据或断开

这里接收的是客户端 fd。处理请求、根据协议决定回复内容、在连接结束时撤销监听，属于这一层；通用的 `consumer_bs` 不负责解析协议。

| TCP 上调用 `recv` 的结果 | 含义与处理 |
| --- | --- |
| `n > 0` | 本次得到 n 字节，按实际长度处理；需要拼包时先保留未完成部分，再根据协议决定回复 |
| `n == 0` | 对方已正常结束发送。按断开处理：撤销这个客户端的监听，关闭其 fd，结束本次任务 |
| `n < 0` | 看 `errno`。非阻塞时 `EAGAIN/EWOULDBLOCK` 表示暂时没有更多数据；`EINTR` 可重试，其他错误分类清理 |

```c
epoll_ctl(epfd, EPOLL_CTL_DEL, client_sock, NULL);
close(client_sock);
```

### 3. 边缘触发的含义与实现边界

读事件和边缘触发组合为 `EPOLLIN | EPOLLET`。主线程收到就绪通知后可以继续监听，并不知道消费者是否已把数据读完。ET 下，剩余数据未读完并不保证下一次等待会再次提醒。
