---
title: "Linux 服务器高阶编程（17）：Socket 编程基础"
published: 2026-11-15T01:00:00Z
updated: 2026-11-15T01:00:00Z
description: "整理 Linux Socket 的 IPv4 地址与字节序转换，梳理 TCP 建连和收发、UDP 数据报接口，以及服务端套接字初始化。"
image: ""
tags:
  - Linux
  - Socket
  - 网络编程
  - TCP
  - UDP
  - IPv4
  - 学习笔记
category: Linux 服务器高阶编程
draft: false
pinned: false
comment: true
readingTime: 16
lang: zh_CN
---

# Linux 服务器高阶编程（17）：Socket 编程基础

## 一、Socket 在 Linux 中是什么

Socket 是操作系统提供的网络通信端点。Linux 用文件描述符引用它，程序中通常用 `int` 接收描述符。

```c
int sockfd;
```

Linux 基础规则：

- 创建成功返回非负文件描述符。
- 创建失败返回 `-1`。
- 不再使用时调用 `close(sockfd)`。
- 不能以 `sockfd == 0` 判断一定失败，因为 0 也可能是合法描述符。

## 二、IPv4 地址结构体 `sockaddr_in`

```c
struct sockaddr_in addr;
```

主要关注三个字段：

```c
addr.sin_family;         // 地址族
addr.sin_port;           // 网络字节序端口
addr.sin_addr.s_addr;    // 网络字节序 IPv4 地址
```

典型初始化：

```c
struct sockaddr_in addr = {0};
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = htonl(INADDR_ANY);
```

### 1. 地址族要与结构体匹配

 `AF_INET` 配合 `sockaddr_in` 表示 IPv4。

IPv6 使用 `AF_INET6`，相应地址结构体是 `sockaddr_in6`，不能只把前一个示例的常量改成 `AF_INET6` 就认为所有字段都能照用。

### 2. 信息取决于上下文

同样是 `sockaddr_in`：

- `bind` 使用的通常是本地地址。
- `connect` 使用的是要连接的远端服务器地址。
- `accept` 输出的是这次连接的对端客户端地址。
- `sendto` 输入的是目标地址。
- `recvfrom` 可输出本次数据报的来源地址。

## 三、网络字节序与主机字节序

### 1. 大端、小端

对一个多字节整数：

- 大端：低地址保存高位字节。
- 小端：低地址保存低位字节。

网络字节序采用大端。常见 x86 主机采用小端

### 2. 四个整数转换函数

| 接口 | 方向 | 宽度 | 用途 |
| --- | --- | --- | --- |
| `htons` | 主机到网络 | 16 位 | 端口 |
| `ntohs` | 网络到主机 | 16 位 | 输出收到的端口 |
| `htonl` | 主机到网络 | 32 位 | 32 位协议数值 |
| `ntohl` | 网络到主机 | 32 位 | 还原 32 位协议数值 |

名字中的 `s/l` 对应接口的 16/32 位宽度

```c
addr.sin_port = htons(8080);
printf("port = %u\n", (unsigned)ntohs(addr.sin_port));
```

## 四、字符串 IP 与二进制 IP 的转换

### 1. `inet_addr`

```c
addr.sin_addr.s_addr = inet_addr("192.168.1.1");
```

IPv4 字符串转换写法

返回值是网络字节序地址

### 2. `inet_pton`

```c
inet_pton(AF_INET, "192.168.1.1", &addr.sin_addr);
```

参数依次为地址族、IP 字符串、存放结果的地址

### 3. `inet_ntop`

```c
char cip[INET_ADDRSTRLEN];

inet_ntop(AF_INET, &client_addr.sin_addr,
          cip, sizeof(cip));
```

传的是 IP 地址成员的地址

## 五、`INADDR_ANY`

```c
addr.sin_addr.s_addr = htonl(INADDR_ANY);
```

用于本地绑定时，表示接受面向本机任意 IPv4 本地接口的连接/数据

## 六、`socket()`：创建端点

```c
int socket(int domain, int type, int protocol);
```

例

```c
int tcpfd = socket(AF_INET, SOCK_STREAM, 0);
int udpfd = socket(AF_INET, SOCK_DGRAM, 0);
```

| 参数 | 含义 |
| --- | --- |
| `AF_INET` | IPv4 地址族 |
| `SOCK_STREAM` | 流式 TCP |
| `SOCK_DGRAM` | 数据报 UDP |
| `0` | 选择与地址族及类型匹配的默认协议 |

返回值是本进程的文件描述符，不是对方进程的描述符，也不是“把对方的 Socket 数字传过来”

## 七、`bind()`

```c
int bind(int sockfd, const struct sockaddr *addr,
         socklen_t addrlen);
```

片段

```c
struct sockaddr_in addr = {0};
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = htonl(INADDR_ANY);

if (bind(sockfd, (struct sockaddr *)&addr,
         sizeof(addr)) == -1) {
    perror("bind call failed");
}
```

三个参数是待绑定的套接字、本地地址、地址结构体大小

## 八、`listen()`

```c
int listen(int sockfd, int backlog);
```

例

```c
listen(server_sock, 128);
```

服务器等待客户端连接时使用监听套接字

`backlog` 与待接受连接队列容量相关

## 九、`accept()`

### 1. 两类 Socket

```c
int server_sock;    // 监听、接受新连接
int client_sock;    // 与某一个已连接客户端通信
```

监听套接字用于接入；成功 `accept` 返回新的已连接套接

### 2. 调用

```c
int accept(int sockfd, struct sockaddr *addr,
           socklen_t *addrlen);
```

```c
struct sockaddr_in client_addr;
socklen_t addrlen;

addrlen = sizeof(client_addr);
client_sock = accept(server_sock,
                     (struct sockaddr *)&client_addr,
                     &addrlen);
```

- 第一参数：本地监听套接字。
- 第二参数：输出对端地址信息。
- 第三参数：长度的传入传出参数，因此传地址。
- 成功：返回新的通信描述符。
- 失败：返回 -1，设置 `errno`。

阻塞模式下，没有待接受的连接时会等待。

### 3. `addrlen` 每轮重新赋值

调用前，它告诉系统提供的地址缓冲区有多大；调用后，它可被更新为实际地址长度

```c
while (1) {
    addrlen = sizeof(client_addr);
    client_sock = accept(server_sock,
                         (struct sockaddr *)&client_addr,
                         &addrlen);
    /* 后续处理 */
}
```

“篮子能装多少、实际装了多少”解释传入传出

### 4. N 个连接对应多少描述符

```text
N 个已连接客户端 → N 个通信 Socket + 1 个监听 Socket
```

## 十、`connect()`：客户端主动发起连接

```c
int connect(int sockfd, const struct sockaddr *addr,
            socklen_t addrlen);
```

客户端先创建自己的套接字，再构造服务器地址：

```c
struct sockaddr_in server_addr = {0};
server_addr.sin_family = AF_INET;
server_addr.sin_port = htons(8080);
inet_pton(AF_INET, "127.0.0.1", &server_addr.sin_addr);

if (connect(sockfd, (struct sockaddr *)&server_addr,
            sizeof(server_addr)) == -1) {
    perror("connect call failed");
}
```

阻塞 Socket 的连接调用可能等待，可能因拒绝、超时、不可达等失败

## 十一、`recv()`：读取字节

```c
ssize_t recv(int sockfd, void *buf, size_t len, int flags);
```

- `sockfd`：已连接的通信端点。
- `buf`：保存收到内容的缓冲区。
- `len`：本次最多接收多少字节，不得超出缓冲区。
- `flags`：本次调用选项。

TCP 中区分结果：

```text
n > 0  → 收到了 n 字节
n == 0 → 对端有序关闭发送方向，接收流到达末尾
n < 0  → 出错，检查 errno
```

`flags == 0` 常见阻塞读行为

## 十二、`send()`

```c
ssize_t send(int sockfd, const void *buf,
             size_t len, int flags);
```

接收时的最大容量，与发送时的有效数据长度不是同一个概念。

假设有一个很大的数组，只放入几个字节：

```c
char buf[1024] = "hello";
```

发送字符串正文时可使用：

```c
send(client_sock, buf, strlen(buf), MSG_NOSIGNAL);
```

不是不加分析地发送 1024 字节。

### 1. `sizeof` 与 `strlen`

- `sizeof(buf)`：当 `buf` 是此处的数组时，得到数组总字节数。
- `strlen(buf)`：到第一个 `\0` 为止的字符串长度，不包含终止字符。
- 如果 `buf` 是指针，`sizeof(buf)` 得到的是指针大小，更不是消息长度。

### 2. `MSG_NOSIGNAL`

管道读端关闭后的写入：向已关闭连接写数据可能触发 `SIGPIPE`，默认处理可能结束进程。

Linux 可使用 `MSG_NOSIGNAL` 抑制这次发送产生的该信号，但发送仍可能失败，仍要检查返回值和 `errno`

`send` 成功返回表示接受了多少字节供发送

## 十三、UDP：`recvfrom()` 与 `sendto()`

“收发数据，再加上对端地址信息”

```c
ssize_t recvfrom(int sockfd, void *buf, size_t len, int flags,
                 struct sockaddr *src_addr,
                 socklen_t *addrlen);

ssize_t sendto(int sockfd, const void *buf, size_t len, int flags,
               const struct sockaddr *dest_addr,
               socklen_t addrlen);
```

前四个参数分别对应套接字、数据、大小和选项。

例

```c
struct sockaddr_in from;
socklen_t fromlen = sizeof(from);

ssize_t n = recvfrom(udpfd, buf, sizeof(buf), 0,
                     (struct sockaddr *)&from, &fromlen);
```

例

```c
sendto(udpfd, buf, data_len, 0,
       (struct sockaddr *)&dest, sizeof(dest));
```

区别：`recvfrom` 的来源地址是输出，长度是传入传出；`sendto` 的目标地址和长度是输入。

## 十四、封装 `net_initializer`

典型 TCP 服务端的准备工作集中到：

```c
int net_initializer(char *ip, int port);
```

顺序

```text
socket 创建
  → 准备本地地址结构体
  → bind 绑定
  → listen 监听
  → 返回监听描述符
```

参数逻辑：

- `ip == NULL`：绑定本地任意 IPv4 接口。
- 非空 `ip`：使用调用者指定的本地 IP。
- `port`：用于 `htons(port)`

```c
int net_initializer(char *ip, int port)
{
    int server_sock = socket(AF_INET, SOCK_STREAM, 0);
    if (server_sock == -1) {
        perror("socket call failed");
        return -1;
    }

    struct sockaddr_in server_addr = {0};
    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(port);

    if (!ip) {
        server_addr.sin_addr.s_addr = htonl(INADDR_ANY);
    } else {
        if (inet_pton(AF_INET, ip, &server_addr.sin_addr) != 1) {
            fprintf(stderr, "invalid IPv4 address\n");
            close(server_sock);
            return -1;
        }
    }

    if (bind(server_sock, (struct sockaddr *)&server_addr,
             sizeof(server_addr)) == -1) {
        perror("bind call failed");
        close(server_sock);
        return -1;
    }

    if (listen(server_sock, 128) == -1) {
        perror("listen call failed");
        close(server_sock);
        return -1;
    }

    return server_sock;
}
```
