---
title: "Linux 服务器高阶编程（19）：多进程回收与多线程服务器"
published: 2026-11-22T00:00:00Z
updated: 2026-11-22T00:00:00Z
description: "整理多进程 TCP 服务器的连接分工、SIGCHLD 与子进程回收，并记录一连接一线程的实现和联调。"
image: ""
tags:
  - Linux
  - Socket
  - TCP
  - 多进程
  - 多线程
  - SIGCHLD
  - 学习笔记
category: Linux 服务器高阶编程
draft: false
pinned: false
comment: true
readingTime: 7
lang: zh_CN
---

# Linux 服务器高阶编程（19）：多进程回收与多线程服务器

## 一、从单进程改成多进程

在 `process_muli_server.c` 上继续改。网络初始化和欢迎消息继续使用 `server.h` 的 `net_initializer`、`first_response`。

1. 删除单进程版的 `client_io_array`、扫描数组的循环、对监听套接字的 `O_NONBLOCK` 设置，以及对应的 `EAGAIN` 空转分支。现在父进程可阻塞在 `accept`，子进程可用 `recv(..., 0)` 阻塞等待自己的客户端。
2. 父进程接入后，转出并打印客户端地址、端口，发送首次响应，再调用 `fork()`。必须先 `accept` 再 `fork`，子进程才会继承此次连接的 `client_sock`。
3. `fork` 返回值大于 0 是父进程分支（值为子 PID），等于 0 是子进程分支，小于 0 表示创建失败。
4. 子进程围绕自己的 `client_sock` 循环收发，原来从数组取 fd 的地方都换成这个 fd。读到 `0` 说明对端结束发送，示例打印子进程 PID、关闭连接并退出；真正的读取错误也结束本次处理。

```text
父进程主线程：accept → 打印信息、欢迎消息 → fork → 继续 accept
                                         └─ 子进程：recv → 处理 → send
                                                      断开 → close、退出
```

## 二、为什么加回收线程

子进程的退出状态由父进程收取，不能让兄弟子进程互相 `wait`。如果主线程在 `accept` 循环里阻塞等待子进程退出，就会耽误接入。

第二次分工：**同一个父进程里，主线程负责接入，回收线程负责收取所有已退出的子进程。**

| 问题 | 处理 |
| --- | --- |
| 只在回收线程调用 `sigaction`，主线程就不受影响吗？ | 不够。`SIGCHLD` 的处理方式是进程共享的，不是线程私有的。 |
| 主线程收到了信号会怎样？ | 捕捉函数可能在主线程中运行，阻塞的 `accept` 可能被打断并返回 `EINTR`。这并不等于监听套接字关闭或所有新连接都会被拒绝。 |
| 怎么让 `SIGCHLD` 交给回收线程？ | 屏蔽字是每线程独立的。让主线程一直屏蔽 `SIGCHLD`，只让回收线程在准备好之后解除其屏蔽。 |
| 回收线程还没设好，子进程就退出了怎么办？ | 先屏蔽，再创建回收线程；新线程继承创建者的屏蔽字。回收线程先装好处理函数，再解除屏蔽，避免启动阶段漏回收。 |

## 三、回收代码和验证

- `server_start()`：初始化网络；用 `sigemptyset`、`sigaddset` 准备包含 `SIGCHLD` 的集合，演示使用 `sigprocmask(SIG_SETMASK, &set, &oset)`。接着 `pthread_create` 创建 `thread_wait`，主线程再进入接入循环。
- `thread_wait(void *arg)`：通过 `sigaction` 给 `SIGCHLD` 安装处理函数 `sig_wait`，再解除屏蔽。演示用休眠循环让回收线程保持运行，并讲到将它设成分离态。
- `sig_wait(int n)`：这是演示代码自定义的处理函数，不是 POSIX 的 `sigwait()`。它调用 `waitpid(-1, NULL, WNOHANG)` 循环收尸，输出回收成功的子 PID。参数 `-1` 表示等待任一子进程；`WNOHANG` 表示没有可回收的就不等。
- `server.h` 增加 `<signal.h>`、`<pthread.h>`、`<sys/wait.h>`。原有联网工具函数不用重写。

```bash
gcc process_muli_server.c -I./ -lpthread -o app
./app
```

没客户端时父进程仍在、回收线程也在；多个 `nc` 连上后逐个发送 `time`；断开后服务端输出类似 `wait thread ... success, zpid ...`，`ps aux` 不再长期残留 `<defunct>`。也可用以下命令单独看该父进程的子进程及状态，`父进程PID` 换成实际数字：

```bash
ps -o pid,ppid,stat,cmd --ppid 父进程PID
```

## 四、改成一连接一线程

先用 `cp process_muli_server.c thread_server.c` 另存。主线程继续在 `accept` 循环里接入和发送欢迎消息，成功后用 `pthread_create` 启动 `thread_busines(void *arg)`。原子进程的收发代码挪到这个线程函数；去掉 `fork`、`SIGCHLD`、回收线程和 `waitpid`。每个工作线程有自己的 `response`、`time_buf` 等局部变量。在线程入口调用 `pthread_detach(pthread_self())`，结束后不必由主线程 `join`。

联调时暴露了两个问题：

1. **共享地址导致读错连接。** 接入循环中的 `client_sock` 反复被赋值，把它的地址传给每个工作线程，再持续解引用，旧线程可能读写新客户端。随后让线程读入自己的局部 fd；但如果主线程在子线程第一次读参数之前就已改写变量，仍可能发生竞争。可靠做法是每个连接创建独立参数对象，线程成功创建后接管它，再读取并释放；不要重复传同一个栈变量的地址。
2. **不能把进程版的 `exit()` 原样搬进工作线程。** 它会结束整个进程。断开只需关闭对应客户端 fd 并 `pthread_exit(NULL)`（或从线程入口返回）；分离线程自动回收的是线程资源，不会关闭文件描述符。在多线程版里所有线程共享 fd 表，主线程也不能照多进程版那样，在移交后关闭同一个客户端 fd。

```bash
gcc thread_server.c -I./ -lpthread -o server
./server
```

验收用两个 `nc`：都连上后回到第一个再发 `time`，确认仍由第一个收到响应；断开它时第二个仍工作。多进程版看父子 PID，多线程版仍只有一个服务进程，可用 `ps -T -p 服务PID` 查看主线程和工作线程。
