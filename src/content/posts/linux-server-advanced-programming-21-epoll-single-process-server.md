---
title: "Linux 服务器高阶编程（21）：epoll 与单进程服务器"
published: 2026-12-06T00:00:00Z
updated: 2026-12-06T00:00:00Z
description: "对比 select 与 epoll，整理 epoll 的三个接口、单进程服务器处理流程，以及 LT 和 ET 的区别。"
image: ""
tags:
  - Linux
  - Socket
  - epoll
  - I/O 多路转接
  - 单进程
  - 学习笔记
category: Linux 服务器高阶编程
draft: false
pinned: false
comment: true
readingTime: 7
lang: zh_CN
---

# Linux 服务器高阶编程（21）：epoll 与单进程服务器

## 一、从 select 换成 epoll

`select` 要在每轮传入描述符集合，内核检查集合，应用再遍历并用 `FD_ISSET` 找到具体就绪的 fd。

开销：“大量监听、少量就绪”

| 对比 | `select` | `epoll` |
| --- | --- | --- |
| 维护兴趣集合 | 每次等待都重新传集合 | 集合留在内核，只在需要时逐项增、删、改 |
| 取得结果 | 改写位集合，应用判断各 fd | 返回一批就绪项，直接取各项的 `data` 和 `events` |
| 按 fd 配置 | 分读、写、异常三套集合 | 每个登记项可单独指定事件位掩码 |
| 适用场景 | fd 少、追求简单或可移植性 | Linux 上 fd 多、每次只有一部分活跃 |

红黑树表示内核里的兴趣集合，链表表示就绪项。应用不需要自己维护这两种结构：新连接要监听时登记一次，事件就绪后内核将其标记为就绪，正在等待的线程可被唤醒，`epoll_wait` 再把一批就绪事件交给应用。

## 二、三个 API 和事件结构体

```c
#include <sys/epoll.h>

int epoll_create(int size);
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
```

- `epoll_create` 成功返回实例的描述符 `epfd`，失败返回 `-1`。`epoll_create(size)` 要求正数，但不再用它限定监听数；同一个值如果还传给 `epoll_wait`，表示当次返回事件的上限。结束时要 `close(epfd)`。
- `epoll_ctl` 的第三个参数是实际监视的 fd。事件结构的 `events` 是位掩码，可用 `|` 组合；`data` 是用户标签，写入 `node.data.fd = fd`，以便收到就绪事件时认出连接。两者经常用同一个 fd 值，但用途不同。
- `epoll_wait` 的第二个参数指向应用分配的就绪数组，`maxevents` 不得超过数组容量；`timeout` 为 `-1` 时一直等，为 `0` 时不等，为正数时按毫秒等待。返回正数 `n` 时只处理数组的前 `n` 项，返回 `0` 表示没事件，`-1` 表示失败。

| `op` | 用法 |
| --- | --- |
| `EPOLL_CTL_ADD` | 登记新描述符及感兴趣的事件 |
| `EPOLL_CTL_MOD` | 更新已登记 fd 的事件或用户标签 |
| `EPOLL_CTL_DEL` | 取消监视；示例最后一个参数传 `NULL` |

`EPOLLIN` 关注可读，`EPOLLOUT` 关注可写；`EPOLLERR`、`EPOLLHUP` 即使没主动订阅也可能返回。判断可读/可写时用位测试，不用 `events == EPOLLIN`，因为同一事件可以有多个标志。

## 三、单进程示例

```text
main
  net_initializer(NULL, 8080)        创建监听套接字
  epoll_initializer(epoll_max, fd)  创建 epfd，将监听 fd 以 EPOLLIN 登记
  epoll_listen(fd)
    epoll_wait → 遍历本批返回的事件
      监听 fd   → accept_busines   → accept、新 fd 加入 epoll、发欢迎消息
      客户端 fd → response_busines → recv；有数据则回复，EOF 则 DEL + close
```

1. **网络初始化**：复用 IPv4 TCP 的 `socket → bind → listen`。给 IP 参数传 `NULL`，使用 `INADDR_ANY`，端口为 `8080`，监听 backlog 为 `128`。
2. **接入**：`accept` 返回新的客户端套接字。用 `EPOLL_CTL_ADD` 订阅它的 `EPOLLIN`，输出客户端 IP 和端口，用 `send(..., MSG_NOSIGNAL)` 发连接成功提示。
3. **响应**：省去以前的 `time` 判断，只要收到数据就回 `please tryagain.`。单进程 LT，读事件中调用一次 `recv`；用阻塞式 `recv` 时不能直接反复读到空，否则可能等在同一个连接上，整个监听循环都停住。
4. **断开**：有序关闭时 `recv == 0`，将该 fd 从 `epoll` 删除，再关闭它；`recv < 0` 是错误或暂时不可读，要按 `errno` 区分。断开也是可能触发的读侧事件，不等于有一条普通消息。

```bash
gcc epoll_server_demo.c -o server
./server
```

## 四、LT 和 ET

| | LT：水平触发 | ET：边缘触发 |
| --- | --- | --- |
| 设置示例 | `node.events = EPOLLIN;` | `node.events = EPOLLIN \| EPOLLET;` |
| 读到一半就回去等待 | 仍有数据可读，下次通常还会报告该 fd | 不能依赖没有状态变化时再提醒；没读完的数据可能暂时留在缓冲区 |
| 常见处理 | 可分轮处理；不对同一 fd 用阻塞读一直等 | 使用非阻塞 I/O，读/接入一直处理到 `EAGAIN` 或 `EWOULDBLOCK` |

“重复提醒”与“通知到了就交给你

LT 不是禁止进入下一轮，也不会挡住其他就绪 fd；它会继续报告还处于就绪状态的 fd

ET 也不是把未读数据立即丢掉，而是不要指望系统再给一次相同提醒，一批连接可能同时排队，通常要用非阻塞 `accept` 持续取，直到暂时没有连接。TCP 报文是否完整仍由应用层协议判断，LT/ET 都不会替应用划包。
