---
title: "Linux 服务器高阶编程（16）：原子操作与条件变量"
published: 2026-11-15T00:00:00Z
updated: 2026-11-15T00:00:00Z
description: "整理 CAS、原子加减与锁的适用范围，并通过交替巡逻示例理解条件变量、互斥锁以及等待和唤醒。"
image: ""
tags:
  - Linux
  - 线程同步
  - 原子操作
  - CAS
  - 条件变量
  - pthread
  - 学习笔记
category: Linux 服务器高阶编程
draft: false
pinned: false
comment: true
readingTime: 13
lang: zh_CN
---

# Linux 服务器高阶编程（16）：原子操作与条件变量

## 一、为什么在锁之外引入原子操作

### 1. 从共同累加一个变量说起

多个线程对普通全局变量执行 `count++`，一行表达式背后可能包含读取、计算和写回。若缺少同步，更新可能互相覆盖。

互斥锁可以把整个更新过程保护起来：

```c
pthread_mutex_lock(&lock);
++count;
pthread_mutex_unlock(&lock);
```

### 2. 原子

一次受支持的更新不能被其他同类并发更新拆开插入，效果上形成不可分割的操作。

不是因为语句短，也不是因为只写了一行，就具有原子性。

也不能将 `volatile int count` 当成原子计数器：`volatile` 不会自动补上原子读—改—写和线程间同步。

## 二、CAS：比较并交换

### 1. 三个量

- **V**：共享内存位置当前保存的值
- **A**：本次更新所预期的旧值
- **B**：符合预期时准备写入的新值

### 2. 原子性

```c
if (value == expected)
    value = desired;
```

## 三、`__sync_*` 原子函数

### 1. 接口表

| 接口 | 更新动作 | 返回值 | 类比 |
| --- | --- | --- | --- |
| `__sync_fetch_and_add(&count, 1)` | 原子加 1 | 更新前的值 | `count++` |
| `__sync_add_and_fetch(&count, 1)` | 原子加 1 | 更新后的值 | `++count` |
| `__sync_fetch_and_sub(&count, 1)` | 原子减 1 | 更新前的值 | `count--` |
| `__sync_sub_and_fetch(&count, 1)` | 原子减 1 | 更新后的值 | `--count` |

`fetch` 在前，先取旧值；`fetch` 在后，取更新后的值

### 2. 参数不是变量名随便传进去

```c
__sync_add_and_fetch(&count, 1);
```

- 第一个参数：要修改对象的地址。
- 第二个参数：增加的量。

加 1 传 1，加 10 传 10。减法对应使用 `sub` 系列。

假设当前为 30，且没有其他并发更新：

```c
int old = __sync_fetch_and_add(&count, 1);
```

从同样的初值重新开始：

```c
int now = __sync_add_and_fetch(&count, 1);
```

### 3. `sync.c`

核心形式：

```c
printf("... %d\n", __sync_add_and_fetch(&count, 1));
```

使用 `__sync_fetch_and_add`，打印的是该次更新前的值，因此“最后一个打印数字”和“最终计数”可能差 1

## 四、四线程性能

设定：4 个线程，每线程更新 1000000 次，每线程绑定 CPU。正确累计结果应为 4000000。

```bash
./app 1    # 原子操作
./app 2    # 互斥锁
./app 3    # 无保护更新
```

这些数字是该测试程序自行定义的模式，不是系统通用参数。

| 模式 | 现象 | 结论 |
| --- | --- | --- |
| 无保护 | 运行较快，但只累计到约 190 多万 | 快不等于正确 |
| 互斥锁 | 累计正确，耗时明显较大 | 可保护更新，但存在锁和竞争成本 |
| 原子操作 | 累计正确，本次比互斥版本快 | 简单数值更新适合评估原子操作 |

## 五、原子操作不能完全代替锁

原子加法只保证这一次数值更新，互斥锁可以保护一段需要整体完成的流程。

例如，多步操作涉及“判断状态—修改库存—更新记录”，只把某一次计数改成原子加减，不会自动保证其余步骤的一致性。

应先确定必须共同成立的约束，再决定使用单次原子更新、互斥临界区，还是更复杂的并发算法。

## 六、线程同步

### 1. 与互斥的区别

只保证访问同一资源时互斥，不代表线程会按我们希望的先后顺序执行。

例：灌装饮品的流水线

```text
准备空瓶 → 注入饮品 → 封盖 → 包装 → 装箱/出货
```

后一个环节依赖前一个环节的结果。条件不满足时，应等待，而不是一直占用 CPU 检查，也不是随意抢到锁就开始做下一步。

### 2. 红绿灯类比

- 共享状态类似灯的颜色
- 线程根据状态判断是否能工作
- 不满足工作条件就等待
- 状态被其他执行者改变后，再通知等待者重新检查

## 七、分清“条件状态”与“条件变量对象”

### 1. 条件状态是业务数据

```c
int day = 1;    // 1 白天，0 夜晚
```

白班能否工作由 `day` 的值判断。它是共享状态，需要通过同一互斥锁协调读写。

### 2. 条件变量是等待与通知机制

```c
pthread_cond_t cond;
```

类比成“休息区”或“挂起点”

### 3. 三者组合

| 对象 | 名称 | 职责 |
| --- | --- | --- |
| 共享状态 | `day` | 表示轮到谁工作 |
| 互斥锁 | `lock` | 保护状态判断与修改 |
| 条件变量 | `cond` | 让线程阻塞等待，并接收通知 |

## 八、条件变量接口

```c
#include <pthread.h>

pthread_cond_t cond;

pthread_cond_init(&cond, NULL);
pthread_cond_destroy(&cond);

pthread_cond_wait(&cond, &lock);
pthread_cond_signal(&cond);
pthread_cond_broadcast(&cond);
```

也可以静态初始化：

```c
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
```

与锁相同，静态与动态初始化是两种选择，不要对同一个正在使用的对象重复初始化。

### 通知函数的区别

- `pthread_cond_signal`：有等待者时通知至少一个等待者，不能指定某个线程 ID。
- `pthread_cond_broadcast`：通知当前等待在该条件变量上的所有线程。

通知不等于立即执行。被唤醒者还必须重新取得关联互斥锁，并重新判断条件。

无人等待时，通知不会像计数信号量那样自动积攒一次“以后可消费的通知”。需要持久保存的是业务状态。

## 九、`pthread_cond_wait`

### 1. 调用前已经持有互斥锁

```c
pthread_mutex_lock(&lock);

while (!满足工作条件) {
    pthread_cond_wait(&cond, &lock);
}

/* 处理受保护状态 */

pthread_mutex_unlock(&lock);
```

### 2. 为什么等着时不会一直霸占锁

若 T1 持有锁就直接睡下，T2 也需要这把锁才能修改 `day`，是不是谁也推进不了？

`pthread_cond_wait` 的设计正是为了解决这个配合问题：

1. 进入时调用者已持有锁。
2. 以适当的原子性释放锁并进入条件等待。
3. 其他线程取得锁、修改共享状态、发出通知。
4. 等待者醒来后重新竞争这把锁。
5. 返回到调用处时，已经重新持有锁。
6. 在锁保护下重新判断条件。

“挂起解锁、唤醒上锁”。准确说这是同一次函数调用内部经历的过程，不需要在醒来时手动再调用一次 `wait`。

也不要在 `wait` 前先手动解锁再调用，否则破坏了它要求的调用条件及检查—等待协议。

## 十、两个保安：白班与夜班交替巡逻

### 1. 模型

- T1：白天巡逻，夜晚等待。
- T2：夜晚巡逻，白天等待。
- `day == 1`：轮到 T1。
- `day == 0`：轮到 T2。

### 2. 一轮交接

```text
day = 1
  → T1 白天巡逻
  → T1 把 day 改为 0，通知另一方
  → T2 夜间巡逻
  → T2 把 day 改为 1，通知另一方
  → 继续交替
```

工作后必须改变状态，否则只是唤醒另一方，另一方也仍然不满足条件。

### 3. 核心代码

```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

int day = 1;    // 白天 1，夜晚 0
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;

void *t1(void *arg)
{
    while (1) {
        pthread_mutex_lock(&lock);
        while (!day) {
            // 夜晚挂起
            pthread_cond_wait(&cond, &lock);
        }

        printf("day = %d 白天，t1 0x%x 进行日间巡逻\n",
               day, (unsigned int)pthread_self());
        day -= 1;
        pthread_mutex_unlock(&lock);
        pthread_cond_signal(&cond);    // 唤醒 t2
        usleep(200000);
    }
}

void *t2(void *arg)
{
    while (1) {
        pthread_mutex_lock(&lock);
        while (day) {
            // 日间挂起
            pthread_cond_wait(&cond, &lock);
        }

        printf("day = %d 夜晚，t2 0x%x 进行夜间巡逻\n",
               day, (unsigned int)pthread_self());
        day += 1;
        pthread_mutex_unlock(&lock);
        pthread_cond_signal(&cond);    // 唤醒 t1
        usleep(200000);
    }
}

int main(void)
{
    pthread_t ctids[2];
    for (int i = 0; i < 2; i++) {
        if (!i)
            pthread_create(&ctids[i], NULL, t1, NULL);
        else
            pthread_create(&ctids[i], NULL, t2, NULL);
    }

    while (1)
        sleep(1);
}
```

## 十一、一个条件变量还是多个

不同工作条件的等待者如果全部混在同一个条件变量里，用 `signal` 时无法指定业务上想叫醒的那一类线程。

例如很多白班、夜班线程一起等待，夜班结束后本想通知白班，却可能通知到另一个夜班。它重新检查后仍不能工作；若通知设计不当，还可能影响系统推进。

因此，设计时可以按不同等待条件分组，分别使用条件变量。

## 十二、为什么等待条件必须使用 `while`

### 1. 厨师和食客例子

一个厨师做一份饭，两个食客都在等待“有饭”。即使两个都醒了，也只有一个能消费这份饭。

错误思路：

```c
if (food == 0)
    pthread_cond_wait(&cond, &lock);
```

`if` 只在等待前检查一次。返回以后，条件可能已经改变，也可能本来就仍不满足。

## 十三、为什么不直接写一个循环反复检查

若线程不能工作时仍不断执行：

```c
while (1) {
    /* 不停检查是否轮到自己 */
}
```

就可能形成忙等：没推进业务，却持续竞争 CPU。

条件变量让不满足条件的线程阻塞等待，从而避免不停轮询。

## 十四、系统锁与应用自己的同步机制

以数据库等软件说明，不同层次都有一致性和同步方案：

- 系统/线程库层面：互斥锁、读写锁等
- 应用层面：数据库自身的事务和锁机制
