# gonet UDP 模块学习笔记

本文档基于当前仓库 `udp` 目录代码，目标是帮助你快速看懂这个项目里 UDP 的实现方式。

## 1. 模块定位

- UDP 位于 `udp/`，依赖下层 `ipv4/` 提供的收发能力。
- 对上提供三类接口：`Reader`、`Writer`、`ReadWriter`（见 `udp/udp_interface.go`）。
- 关键常量在 `udp/udp_common.go`：
  - `udpHeaderSize = 8`
  - `maxUDPPacketLength = 65507`
  - `receiveBufferSize = 1000`

## 2. 对外 API（你会直接用到）

### 2.1 读

```go
r, err := udp.NewReader(localPort, ip)
data, err := r.Read(maxLen)
err = r.Close()
```

- `NewReader(port, ip)`：在 `(port, ip)` 上注册接收。
- `Read(size)`：阻塞读，返回最多 `size` 字节。
- `Close()`：解除绑定（unbind）。

### 2.2 写

```go
w, err := udp.NewWriter(srcPort, dstPort, dstIP)
n, err := w.Write(payload)
err = w.Close()
```

- `NewWriter(src, dest, dstIP)`：构造 UDP 发送端。
- `Write(data)`：自动封装 UDP 头并计算校验和，然后通过 IPv4 发送。

### 2.3 读写合并

```go
rw, err := udp.NewReadWriter(localPort, remotePort, ip)
defer rw.Close()
```

- `NewReadWriter` 内部就是 `NewReader + NewWriter` 组合。

## 3. 接收路径（重点）

核心在 `udp/udp_read_manager.go`。

### 3.1 readManager 初始化

- 全局单例：`globalReadManager`。
- `newReadManager()` 会：
  1. 调 `ipv4.NewReader(ipv4.IPAll, ipv4.IPProtoUDP)` 订阅所有 UDP IPv4 包。
  2. 初始化缓冲索引：`map[Port]map[ipv4.Hash]chan []byte`。
  3. 启动 goroutine `readAll()` 持续分发包。

### 3.2 readAll 分发逻辑

每次循环读取一个 IPv4 包后，执行：

1. 从 UDP 头取目标端口 `dst`。
2. 长度 `< 8` 直接丢弃（小包保护）。
3. 校验 UDP checksum，不通过就丢弃。
4. 去掉 8 字节 UDP 头，保留 payload。
5. 在 `buff[dst]` 查找接收者：
   - 先精确匹配远端 IP：`portBuf[header.Rip.Hash()]`
   - 再兜底匹配通配 IP：`portBuf[ipv4.IPAllHash]`
6. 非阻塞写入目标 channel：
   - channel 满时丢包（不会阻塞全局收包循环）。

> 这里实现的是“按端口 + 远端 IP”分发，不是完整 socket 语义，但足够用于项目实验。

### 3.3 bind / unbind

- `bind(port, ip)`：
  - 若 `(port, ip)` 未占用，则创建 `chan []byte`（容量 `receiveBufferSize`）并返回。
  - 若已占用，返回错误：`Another application is already listening...`
- `unbind(port, ip)`：从映射里删除对应项。

## 4. 发送路径（重点）

核心在 `udp/udp_writer.go`。

`Write(x []byte)` 的步骤：

1. 计算 `headerLen = 8 + len(payload)`。
2. 构造 UDP 头：
   - 源端口 2 字节
   - 目标端口 2 字节
   - 长度 2 字节
   - 校验和先填 `0, 0`
3. `data := append(header, payload...)`。
4. 用 `ipv4.CalcTransportChecksum(...)` 算校验和并回填 `data[6], data[7]`。
5. 调底层 `ipv4.Writer.WriteTo(data)` 发送。

额外细节：

- `NewWriter` 会通过 `ipv4.GlobalRoutingTable.Query(dstIP)` 选择本地源 IP `lip`。

## 5. 测试与验证

- `udp/udp_rw_test.go`：
  - `TestReadWriteLocal`：回环地址基础收发。
  - `TestReadWriteLocalFragmentation`：通过放大 payload 触发更复杂路径。
  - `TestReadWriteExternal`：当前被 `Skip`。
- `udp/udp_write_test.go`：当前 `Skip("This test doesn't work properly")`，依赖 Python helper。

## 6. 学习时可重点关注的问题

1. 为什么 `readAll` 使用非阻塞 `select` 写 channel（吞吐 vs 丢包）。
2. `bind` 键设计为什么是 `port + ip`，它模拟了什么语义。
3. UDP length 与 payload 长度关系如何保证一致。
4. checksum 为什么要依赖 IP 层信息（pseudo header）。
5. `Close()` 在 reader/writer 上的语义是否完整（writer 当前是 no-op）。

## 7. 一条最小调用链（从应用视角）

1. 应用 `NewReader(20102, ipv4.LoopbackIPAddress)`。
2. 应用 `NewWriter(20000, 20102, ipv4.LoopbackIPAddress)`。
3. `Write("hello")` -> UDP 封包 -> IPv4 发包。
4. `readManager.readAll()` 收到包并校验。
5. payload 投递到 reader 的 channel。
6. `Read(maxUDPPacketLength)` 取出 payload。

---

如果你后续想把这份笔记升级成“可直接跑的 UDP 实验指南”，可继续补：

- 一段可执行示例程序（`cmd/udp-demo`）
- 本机抓包命令与字段对照
- 与 `tcp/` 模块的最小对比清单
