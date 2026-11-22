---
title: "Linux 服务器高阶编程（18）：单进程非阻塞服务器与多进程模型"
published: 2026-11-21T00:00:00Z
updated: 2026-11-21T00:00:00Z
description: "整理单进程 TCP 服务器的非阻塞接入和客户端轮询、双终端联调，以及多进程模型中父子进程的分工。"
image: ""
tags:
  - Linux
  - Socket
  - TCP
  - 非阻塞 I/O
  - 多进程
  - 学习笔记
category: Linux 服务器高阶编程
draft: false
pinned: false
comment: true
readingTime: 11
lang: zh_CN
---

# Linux 服务器高阶编程（18）：单进程非阻塞服务器与多进程模型

## 一、服务器承担什么工作

服务器是 C/S、B/S 架构里的后端服务程序，常见职责有处理请求、中转数据、持久化存储。这里先把网络服务拆成两件事：

1. **接入连接**：监听套接字 `server_sock` 用于 `accept`；每次接入成功，得到一个新的已连接套接字 `client_sock`。
2. **处理请求**：在该客户端的 `client_sock` 上 `recv`，处理后再用同一个描述符 `send`。不能用监听套接字读写客户端业务数据。

本章路线是单进程 → 多进程 → 多线程 → `select` 等 I/O 多路转接 → 线程池与多路转接结合。

本次实际完成的是单进程版；多进程只讲结构并留作业，其余模型是预告。

## 二、单进程的阻塞冲突

单进程示例只有一个执行流。如果在阻塞的 `accept` 里等新客户端，已连接客户端即使发来了数据，程序也暂时走不到 `recv`；反过来，如果 `recv` 在等某一个闲置客户端发数据，程序也不会继续调用 `accept`，更不会处理其他客户端。TCP 握手可能已由内核完成并排队；这里卡住的是应用程序接入或处理连接，不等于网络上必然无法完成握手。

示例用两种不同方式让这两步都能尽快返回：

| 调用 | 设置 | 暂时没事做时 |
| --- | --- | --- |
| `accept(server_sock, ...)` | 用 `fcntl` 给监听套接字设置 `O_NONBLOCK` | 返回 `-1`，`errno` 为 `EAGAIN`（也应兼容 `EWOULDBLOCK`）；**仍然继续本轮客户端扫描** |
| `recv(client_sock, ..., MSG_DONTWAIT)` | 最后一个参数传入 `MSG_DONTWAIT` | 返回 `-1`，`errno` 为 `EAGAIN` 或 `EWOULDBLOCK`；**跳过当前客户端，不关闭连接** |

`accept()` 本身没有 flags 参数。改变监听描述符的状态后，`accept` 就不会在队列为空时一直等。相对地，`MSG_DONTWAIT` 只影响本次 `recv`。Linux 上普通 `accept()` 返回的已连接套接字不会自动继承监听套接字的 `O_NONBLOCK`，所以不能只设一次监听套接字，就以为之后的收发也全都非阻塞。

在 `server_start`、进入主循环前

```c
int flag;
flag = fcntl(server_sock, F_GETFL);
flag |= O_NONBLOCK;
fcntl(server_sock, F_SETFL, flag);
```

`F_GETFL` 取当前状态标志，位或在保留其他标志的前提下加上 `O_NONBLOCK`，`F_SETFL` 再设回去。需要 `<fcntl.h>`；判断 `errno` 需要 `<errno.h>`。

## 三、代码分工和执行顺序

| 文件 / 函数 | 负责内容 |
| --- | --- |
| `server.h` → `net_initializer(char *ip, int port)` | 创建 IPv4 TCP 套接字、绑定地址和端口、开始监听，返回 `server_sock` |
| `server.h` → `first_response(int sock, char *cip)` | 组装并发送连接欢迎消息 |
| `process_muli_server.c` → `server_start(void)` | 初始化客户端表、设置监听非阻塞、接收连接并轮询处理请求 |
| `process_muli_server.c` → `main()` | 调用 `server_start()` |

### 1. 网络初始化：`net_initializer`

1. `socket(AF_INET, SOCK_STREAM, 0)`：创建 IPv4 TCP 套接字。
2. 清零 `struct sockaddr_in server_addr`；地址族设为 `AF_INET`，端口通过 `htons(port)` 转为网络字节序。
3. `ip` 为空指针时用 `INADDR_ANY`（绑定本机所有 IPv4 接口）；传入具体 IPv4 字符串时用 `inet_pton` 写入 `server_addr.sin_addr.s_addr`。
4. `bind` 将套接字与本地地址、端口关联；`listen` 让它成为监听套接字；完成后返回描述符。

监听队列参数 `128` 和后面客户端表的 `1000` 是两回事：一个管等待接入的队列，一个是程序里已接入客户端的记录槽位。源码中用 `bzero` 清空缓冲区。

### 2. 接收连接：`accept` 和欢迎消息

在进入主循环之前，把 `client_io_array[1000]` 全部初始化为 `-1`，表示空槽。监听套接字单独保存，不放进这个数组。

每轮先把 `addrlen` 设为 `sizeof(client_addr)`，再尝试一次 `accept`。成功后将 `client_sock` 放到第一个空槽，用 `inet_ntop` 转出客户端 IPv4 字符串，用 `ntohs(client_addr.sin_port)` 打印客户端端口，然后调用 `first_response(client_sock, cip)`。欢迎消息是 `Hi ,[%s] connect server success.\n`，其中 `%s` 是客户端 IP。暂时没有待接入连接，就直接进入客户端 I/O，不重新跳回循环开头。

### 3. 扫描已有连接：`recv`、处理、`send`

```text
尝试接入一个新连接
  ├─ 成功 → 记录客户端描述符，发送欢迎消息
  └─ 暂无连接 → 继续往下
遍历 client_io_array，跳过 -1 槽位
  ├─ 读到数据 → 判断是否为 time → 向该客户端回包
  ├─ 读到 0   → close 该套接字，对应槽位置回 -1
  └─ 暂无数据 → 跳过该客户端
扫完所有槽位，回到 accept
```

- `recvlen > 0`：读到 `recvlen` 个字节。交互测试按回车会带来换行，把最后一个字符当作换行去掉，再用 `strcmp(response, "time") == 0` 判断命令。
- `recvlen == 0`：对 TCP 表示读到对端有序关闭发送方向后的 EOF；按客户端退出处理，打印断开信息、`close`、释放表项。
- `recvlen == -1`：区分暂时读不到和真实错误。对 `EAGAIN` 不做处理；其他错误打印诊断。

回复时间时，先用 `tp = time(NULL)` 得到当前时间，再用 `ctime_r(&tp, time_buf)` 转成服务器本地时间的字符串。回复用 `send(client_io_array[i], ..., MSG_NOSIGNAL)`，长度用待发字符串的 `strlen`。不是 `time` 就回复 `Please tryagain.\n`。

## 四、Ubuntu 双终端联调

**终端 A：** 在包含两个源码文件的目录中编译并启动。因为用的是 `#include <server.h>`，所以加 `-I./` 告诉编译器从当前目录找头文件。

```bash
gcc process_muli_server.c -I./ -o server && ./server
```

**终端 B：** 用 `nc` 模拟客户端，不必另写客户端。在同一台 Ubuntu 虚拟机的另一个终端输入：

```bash
nc -v 127.0.0.1 8080
```

| 操作 | 应观察到 |
| --- | --- |
| 连上，不发消息 | 客户端收到欢迎消息；服务端打印对端 IP 和端口 |
| 输入 `time` 并按回车 | 收到服务器当时的本地时间 |
| 输入 `asd` 并按回车 | 收到 `Please tryagain.` |
| 保持 B 空闲，再开 C 连接并发送 `time` | C 仍能接入并收到时间，说明没有在 B 的 `recv` 上卡住 |
| 在 B 按 Ctrl+C | 服务端打印客户端退出并释放槽位；C 仍可发请求 |

## 五、为什么非阻塞了，还是不适合重任务

- **连接接入和请求处理仍然串行。** 非阻塞只是不在没连接、没数据时傻等。处理一个慢请求时，该执行流还是顾不上其余请求。若每次业务处理约一秒，100 个同时排到的请求中，最后一个大约到第 100 秒才结束。
- **轮询会消耗 CPU。** 这版每轮扫描整个数组，即使没工作也没有等待步骤。数组越大，每轮扫描成本越高；并不意味着性能必然按固定比例下降。
- **空闲连接也要发起系统调用。** 每轮不仅检查槽位，还会对所有有效连接调用 `recv`，哪怕多数都只会返回 `EAGAIN`。这就是引出 I/O 多路转接的原因：先等到描述符就绪，再去处理它，而不是不停挨个试读。

这种写法结构简单，承担轻量的一对多服务；多个 `nc` 都能收到时间，只证明这些短请求可以交替处理，不代表此实现能把复杂业务并行跑在多个核心上。

## 六、多进程模型

核心改动是**把接入和读写交给不同进程**，不再由一个循环轮询所有客户端。

```text
父进程：监听 → accept 成功 → 首次响应并为该连接 fork 子进程 → 继续 accept
                                    │
                                    └─ 子进程：继承 client_sock
                                               → 循环 recv / 处理 / send
                                               → recv == 0 时退出
```

- 必须先 `accept`，后 `fork`，这样子进程才能继承本次连接的 `client_sock`。每个子进程只处理自己的一个客户端，不再扫描 `client_io_array`。
- 父进程只等待接入，子进程只等自己的客户端数据，所以这里可以回到阻塞式 `accept` 和阻塞式 `recv`。一个子进程在等待，不妨碍父进程接入其他客户端。
- 划分：`accept`、首次响应留在父进程；读取请求、取时间、回包迁到子进程。开发时要注意父子都继承了描述符：父进程完成移交后关闭自己的 `client_sock` 副本，子进程关闭自己继承但不用的 `server_sock`。
- 起一个连接就起一个进程，隔离了客户端请求，但进程数量和调度成本也随连接数增加。子进程退出后还要由父进程回收；课程把僵尸进程处理留到后面。
