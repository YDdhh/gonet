# gonet ARP 模块学习笔记

这份笔记对应当前仓库 `arp/` 与 `ipv4/arpv4.go` 的实现，目标是帮助你快速看懂该项目里的 ARP 工作方式。

## 1. ARP 在项目中的位置

- `arp` 包是一个“通用 ARP 管理层”，并不只服务 IPv4。
- 通过 `ProtocolDealer` 接口，把不同 `EtherType` 的“协议地址逻辑”注入进来。
- 当前仓库里，`ipv4/arpv4.go` 注册了 `EtherTypeIP` 对应的 ARP dealer（ARPv4 表）。

简单理解：

- `arp` 负责：收 ARP 包、发 ARP 请求、回 ARP 应答、等待请求结果。
- `arpv4Table` 负责：维护 `IPv4 -> MAC` 映射、提供序列化/反序列化和通知机制。

## 2. 关键文件速览

- `arp/arp.go`：模块初始化、注册表、收包分发、请求流程。
- `arp/arp_packet.go`：ARP 报文解析与序列化。
- `arp/arp_types.go`：`ProtocolDealer` / `ProtocolAddress` 接口定义。
- `arp/arp_utils.go`：操作码与常量（如超时）。
- `ipv4/arpv4.go`：IPv4 场景下的具体 ARP 表实现。

## 3. 初始化与注册机制

### 3.1 `arp.init()`

`arp` 包在初始化时会：

1. `ethernet.Bind(ethernet.EtherTypeARP)` 绑定 ARP 以太网帧读取器。
2. 初始化 `ethernetProtocolDealers`（`map[EtherType]ProtocolDealer`）。
3. 启动 goroutine `dealer()` 循环处理 ARP 帧。

### 3.2 `Register(tp, dealer)`

- 禁止注册 `EtherTypeARP` 自己。
- 同一 `EtherType` 只允许绑定一次。
- 注册后，收到该 `ptype` 的 ARP 包会交给这个 dealer 处理。

当前实际注册点：

- `ipv4/initARPv4Table()` 中调用：`arp.Register(ethernet.EtherTypeIP, table)`。

## 4. ARP 报文结构与编解码

`packet` 字段（见 `arp/arp_packet.go`）：

- `htype`：硬件类型（以太网是 1）
- `ptype`：协议类型（IPv4 对应 `EtherTypeIP`）
- `hlen/plen`：硬件地址/协议地址长度
- `oper`：操作码（1=request, 2=reply）
- `sha/spa`：发送方 MAC / 协议地址
- `tha/tpa`：目标方 MAC / 协议地址

流程：

- `parsePacket()`：先解析固定头。
- `parsePacketWithType()`：借助 dealer 的 `Unmarshal` 解析协议地址。
- `MarshalPacket()`：序列化成可发的 ARP payload。

## 5. 收包主循环 `dealer()`（核心）

`dealer()` 每次读到 ARP 帧后大致执行：

1. 解析 ARP 头，拿到 `ptype` 与 `oper`。
2. 找到对应 `ProtocolDealer`，并要求 `htype == ethernetHType`。
3. 完整解析地址字段（`sha/spa/tha/tpa`）。
4. 先做学习：`pd.Add(p.spa, p.sha)`，把“发送方地址对”写入缓存。
5. 按 `oper` 分支：
   - **Request**：如果 `tpa` 等于本机协议地址，则构造 Reply 并单播回请求方 `sha`。
   - **Reply**：无需直接回应（`Add` 时已经通知等待方）。
   - 其它操作码：丢弃并告警。

这里有个很实用的点：

- 不管 request 还是 reply，只要包合法，都会先 `Add`，即“被动学习邻居表”。

## 6. 主动请求流程 `arp.Request()`（核心）

`Request(tp, raddr)` 是“发 ARP 请求并等待结果”的同步方法：

1. 通过 `ethernetProtocolDealers[tp]` 取 dealer。
2. 构造 ARP Request：
   - `sha = ethernet.ExternalMACAddress`
   - `spa = pd.GetAddress()`
   - `tha = ethernet.ExternalBroadcastAddress`
   - `tpa = raddr`
3. `ethernet.WriteSingle(..., EtherTypeARP, request)` 广播出去。
4. 在 `pd.GetReplyNotifier()` 上注册监听 channel。
5. 在循环里等待：
   - 超时（`requestTimeout = 500ms`）返回 `ARP request timed out`
   - 收到通知后调用 `pd.Lookup(raddr)`，查到即返回 MAC。

这套机制避免了“收到任意 ARP reply 就立刻返回”的误判，而是以查表成功为准。

## 7. IPv4 的 ARP Dealer：`arpv4Table`

见 `ipv4/arpv4.go`。

### 7.1 表结构

- `table map[Hash]*ethernet.MACAddress`
- `tableMutex *sync.RWMutex`
- `replyNotifier *notifiers.Notifier`

### 7.2 关键方法

- `Lookup(ip)`：读锁查表。
- `LookupRequest(ip)`：先查缓存，失败则 `Request(ip)` 主动请求。
- `Add(ip, mac)`：写锁更新并 `Broadcast(ip)` 通知等待方。
- `Unmarshal([]byte)`：把协议地址字节反序列化为 `*ipv4.Address`。
- `GetAddress()`：返回本机协议地址（当前为 `ExternalIPAddress`）。

### 7.3 初始化预置

`initARPv4Table()` 里会先加入两条映射：

- `LoopbackIPAddress -> LoopbackMACAddress`
- `ExternalIPAddress -> ExternalMACAddress`

## 8. ARP 与 IPv4 发送链路怎么串起来

触发点在 `ipv4/NewWriter()`：

1. 路由确定网关：`gateway := GlobalRoutingTable.gateway(dst)`。
2. 查（或请求）网关 MAC：`globalARPv4Table.LookupRequest(gateway)`。
3. 拿到 MAC 后创建 `ethernet.NewEthernetWriter(dstMAC, EtherTypeIP)`。

所以：**ARP 是 IPv4 发包前的二层地址解析前置步骤**。

## 9. 当前实现里的注意点

1. `arp.go` 顶部有注释 `TODO add mutex for protection`：`ethernetProtocolDealers` map 访问并发保护可加强。
2. `requestTimeout` 目前固定 500ms，复杂网络可能偏短。
3. `Add` 允许覆盖旧映射（注释里曾考虑禁止覆盖）。
4. 目前只处理 `htype == ethernet` 场景。

## 10. 一条最小时序（从“发 IPv4 包”视角）

1. 应用创建 IPv4 writer。
2. `LookupRequest(gateway)` 发现 ARP 表无记录。
3. `arp.Request()` 广播 ARP 请求。
4. 对端回 ARP reply。
5. `dealer()` 收包并 `pd.Add(spa, sha)`。
6. `replyNotifier` 唤醒等待者，`Lookup` 成功。
7. IPv4 writer 获得目标 MAC，开始正常发送 IP 数据帧。

---

如果你愿意，我下一步可以补一版 `notes/arp-vs-udp-notes.md`，把 `ARP` 与你刚写的 `UDP` 笔记做“分层对照图”（二层解析 vs 四层收发），更方便复习。 

//test fetch