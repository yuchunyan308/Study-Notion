# TCP 与 HTTPS 握手细节

先看全貌。访问 `https://example.com` 时，HTTP 请求发出前要先完成三件事：

```
DNS 解析 → TCP 三次握手（1 RTT）→ TLS 握手（TLS 1.3 为 1 RTT）→ 发送 HTTP 请求
```

RTT 是往返时延。TCP 负责建立可靠的传输通道，TLS 在这条通道上协商密钥并验证身份。

---

## 一、TCP 三次握手

### 1. 过程

```
客户端                                   服务器
  │  (CLOSED)                      (LISTEN，已 bind+listen)
  │ ── SYN, seq=x ──────────────────▶ │
  │  (SYN_SENT)                       │ (SYN_RCVD)
  │ ◀── SYN+ACK, seq=y, ack=x+1 ──── │
  │ ── ACK, ack=y+1 ────────────────▶ │
  │  (ESTABLISHED)                    │ (ESTABLISHED)
```

- **第一次 SYN**：客户端选一个随机的初始序列号 x，表示"我想连你"。
- **第二次 SYN+ACK**：服务器确认收到（ack=x+1），同时带上自己的初始序列号 y。
- **第三次 ACK**：客户端确认 y（ack=y+1）。这一步可以携带数据。

握手时双方还会在 TCP 选项里协商这些参数：

- **MSS**：单个报文段的最大数据长度。
- **Window Scale**：窗口放大因子，让窗口能超过 64KB。
- **SACK**：选择性确认，只重传真正丢失的包。
- **Timestamps**：用于测量 RTT 和防止序号回绕。

### 2. 为什么是三次

- **两次不够**：服务器无法确认客户端能收到自己的数据，而且网络中滞留的旧 SYN 会让服务器白白建立连接、浪费资源。
- **三次刚好**：双方都证明了"我能发、我能收"，并且各自的初始序列号都得到了对方确认。
- **四次多余**：第二步已经把 SYN 和 ACK 合并发送，没必要再拆开。

初始序列号要随机，这样可以防止旧连接的包被误认为新连接的数据，也能增加伪造连接的难度。

### 3. 服务器内核里发生了什么

Linux 内核为每个监听 socket 维护两个队列：

| 队列 | 存放什么 | 相关参数 |
|---|---|---|
| 半连接队列（SYN 队列） | 收到 SYN、握手未完成的连接 | `net.ipv4.tcp_max_syn_backlog` |
| 全连接队列（accept 队列） | 握手完成、等待应用 `accept()` 的连接 | `min(somaxconn, listen 的 backlog)` |

- **SYN Flood 攻击**：攻击者大量发 SYN 不回第三次 ACK，把半连接队列塞满。防御手段是 **SYN Cookie**（`net.ipv4.tcp_syncookies=1`），它不保存状态，把信息编码进序列号里。
- **全连接队列溢出**：应用处理太慢，`accept()` 不及时，新连接会被丢弃或重置。可以用 `ss -ltn` 看 `Recv-Q` 是否接近 `Send-Q`。NGINX 的 `listen 80 backlog=1024;` 就是调这个队列。

### 4. 四次挥手

```
主动关闭方                              被动关闭方
  │ ── FIN ────────────────────────▶ │  (主动方 FIN_WAIT_1)
  │ ◀── ACK ───────────────────────── │  (主动方 FIN_WAIT_2，被动方 CLOSE_WAIT)
  │        ……被动方可能还在发数据……
  │ ◀── FIN ───────────────────────── │  (被动方 LAST_ACK)
  │ ── ACK ────────────────────────▶ │
  │  (TIME_WAIT，等 2MSL 后关闭)        │ (CLOSED)
```

- **为什么是四次**：TCP 是全双工，两个方向要分别关闭。收到 FIN 只表示对方不再发送，自己可能还有数据要发，所以 ACK 和 FIN 往往不能合并。
- **TIME_WAIT**：主动关闭方在最后要等待 2MSL（Linux 固定约 60 秒）。这样既能保证最后一个 ACK 丢失时对方重发的 FIN 还能得到响应，也能让旧连接的残留包在网络中消失。
- **常见排障信号**：
  - **大量 TIME_WAIT**：短连接很多的服务里很正常，优先考虑用长连接（keep-alive）解决。
  - **大量 CLOSE_WAIT**：几乎一定是应用代码没有调用 `close()`，属于程序 bug。

### 5. 握手之后：可靠性机制（简述）

- **序号与确认**保证有序，**超时重传与快速重传**处理丢包。
- **滑动窗口**做流量控制，防止发送方压垮接收方。
- **拥塞控制**（慢启动、拥塞避免，算法有 CUBIC、BBR）防止压垮网络。新连接的初始窗口很小，这是"连接复用"能提速的原因之一。

---

## 二、TLS 握手（以 TLS 1.3 为主）

### 1. TLS 要解决的三个问题

| 目标 | 手段 |
|---|---|
| **机密性**：别人看不到内容 | 对称加密（AES-GCM、ChaCha20） |
| **完整性**：内容不被篡改 | AEAD 认证加密 |
| **身份认证**：确认对面是真的服务器 | 数字证书 + 签名 |

对称加密快，但需要双方持有同一把密钥。握手要做的核心事情，就是在不安全的网络上**安全地协商出这把密钥**。

### 2. TLS 1.3 握手流程（1-RTT）

```
客户端                                              服务器
  │ ── ClientHello ──────────────────────────────▶ │
  │    · 支持的 TLS 版本、密码套件                     │
  │    · key_share（ECDHE 临时公钥）                  │
  │    · SNI（要访问的域名）、ALPN（h2/http1.1）        │
  │                                                 │
  │ ◀── ServerHello（选定套件 + 服务器的 key_share）── │
  │     ════ 此后的握手消息都已加密 ════               │
  │ ◀── EncryptedExtensions                         │
  │ ◀── Certificate（证书链）                         │
  │ ◀── CertificateVerify（用私钥签名）                │
  │ ◀── Finished                                    │
  │                                                 │
  │ ── Finished ─────────────────────────────────▶ │
  │ ══════════ 之后是加密的应用数据（HTTP）══════════   │
```

**密钥是怎么来的**：

1. 客户端和服务器各生成一对**临时的** ECDHE 密钥，交换公钥（即 key_share）。
2. 双方各自用"自己的私钥 + 对方的公钥"算出同一个**共享秘密**，这个秘密从未在网络上传输。
3. 共享秘密经 HKDF 密钥派生，得到握手阶段密钥，再派生出应用数据阶段的对称密钥。

因为密钥对是临时的，用完即丢，所以即使服务器证书私钥日后泄露，也无法解密历史流量。这叫**前向保密（Forward Secrecy）**。

### 3. 证书验证：怎么确认对方是真的

客户端收到证书链后会检查：

1. **信任链**：服务器证书 → 中间 CA → 根 CA，根证书必须在本机信任库里。
2. **域名匹配**：证书的 SAN 字段要包含你访问的域名。
3. **有效期**：当前时间在证书有效期内。
4. **吊销状态**：通过 CRL 或 OCSP 检查，服务器可以用 **OCSP Stapling** 主动附带证明，省掉客户端额外请求。
5. **CertificateVerify**：服务器用证书对应的私钥对握手内容签名，证明它真的持有私钥，而不只是拿着一份公开证书。

这一步挡住的是中间人攻击。攻击者可以转发证书，但没有私钥就签不出有效签名。

### 4. 几个关键扩展

- **SNI**：一个 IP 上可能托管很多域名，客户端在 ClientHello 里说明要访问哪个域名，服务器才知道发哪张证书。SNI 目前是明文的，**ECH（Encrypted Client Hello）** 正在解决这个隐私问题。
- **ALPN**：在握手里顺便协商应用层协议，比如选 `h2` 还是 `http/1.1`，省去额外往返。
- **会话恢复与 0-RTT**：再次连接时可以用上次的 PSK 跳过证书环节，甚至在第一个包里就携带数据（0-RTT）。代价是 0-RTT 数据有**重放攻击**风险，只适合幂等请求，比如 GET。

### 5. TLS 1.2 对比

TLS 1.2 需要 **2 个 RTT**：

```
ClientHello →
            ← ServerHello, Certificate, ServerKeyExchange, ServerHelloDone
ClientKeyExchange, ChangeCipherSpec, Finished →
            ← ChangeCipherSpec, Finished
```

| 对比项 | TLS 1.2 | TLS 1.3 |
|---|---|---|
| 握手往返 | 2-RTT | 1-RTT（可 0-RTT） |
| 握手消息加密 | 证书等明文传输 | ServerHello 之后全部加密 |
| 密钥交换 | 可选 RSA（无前向保密）或 ECDHE | 只保留 ECDHE/DHE，强制前向保密 |
| 不安全算法 | 仍可能配置出 RC4、3DES、CBC 等 | 全部删除，只留 AEAD 套件 |

生产环境建议启用 TLS 1.2 + 1.3，关闭 1.0 和 1.1。

---

## 三、总耗时：为什么"连接复用"这么重要

假设 RTT 为 50ms，访问一个 HTTPS 页面，在收到第一个字节之前：

| 步骤 | TLS 1.2 | TLS 1.3 |
|---|---|---|
| DNS | 1 RTT（常有缓存） | 同左 |
| TCP 握手 | 1 RTT | 1 RTT |
| TLS 握手 | 2 RTT | 1 RTT |
| HTTP 请求-响应 | 1 RTT | 1 RTT |
| **合计（不含 DNS）** | **4 RTT ≈ 200ms** | **3 RTT ≈ 150ms** |

这也是几项优化背后的逻辑：

- **HTTP keep-alive / HTTP/2 多路复用**：一个连接传多个请求，握手只做一次。
- **TLS 会话恢复**：减少重复握手成本。
- **CDN**：缩短 RTT，把服务器放得离用户更近。
- **HTTP/3（QUIC）**：基于 UDP，把传输层握手和 TLS 1.3 合并，**首次连接 1-RTT，恢复连接 0-RTT**。它还解决了 TCP 的队头阻塞问题。

---

## 四、动手观察

```bash
# 1. 看完整握手过程（TCP 连接 + TLS 版本/套件/证书信息）
curl -v https://example.com

# 2. 查看 TLS 细节：证书链、协商的协议与套件
openssl s_client -connect example.com:443 -servername example.com -tls1_3

# 3. 抓包看 TCP 三次握手（另开终端执行 curl 触发）
sudo tcpdump -nn -i any 'tcp port 443 and host example.com'
#    Flags [S] = SYN，[S.] = SYN+ACK，[.] = ACK

# 4. 各状态连接数统计
ss -tan | awk 'NR>1{print $1}' | sort | uniq -c
ss -tan state time-wait | wc -l

# 5. 监听队列情况
ss -ltn        # Recv-Q 接近 Send-Q 说明全连接队列快满了
```

用 **Wireshark** 抓一次效果最直观。可以用过滤器 `tcp.flags.syn==1` 看握手，用 `tls.handshake` 看 ClientHello、ServerHello 等每一步，展开就能看到上面说的密码套件、key_share 和 SNI。

**NGINX 中的相关配置**：

```nginx
server {
    listen 443 ssl http2 backlog=1024;
    server_name example.com;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;        # 关闭老旧版本
    ssl_session_cache shared:SSL:10m;     # 会话缓存，支持恢复
    ssl_session_timeout 1d;
    ssl_stapling on;                      # OCSP Stapling
    ssl_stapling_verify on;

    keepalive_timeout 65;                 # 连接复用，摊薄握手成本
}
```

---

## 五、常见故障速查

| 现象 | 大概率原因 | 排查方向 |
|---|---|---|
| 连接超时（Connection timed out） | SYN 发出去没人回 | 防火墙或安全组拦截、服务器没开机、路由问题 |
| 连接被拒绝（Connection refused） | 收到了 RST | 目标端口没有进程监听，`ss -tlnp` 确认 |
| 握手失败（handshake failure） | 双方没有共同支持的协议或套件 | 对比 TLS 版本与 cipher 配置 |
| 证书过期 / 域名不匹配 | 证书有效期或 SAN 问题 | `openssl s_client` 查看证书，检查是否配了正确的 SNI |
| 证书不受信任 | 链不完整或自签 | 服务器要配置 **fullchain**（含中间证书） |
| 大量 CLOSE_WAIT | 应用没有关闭连接 | 检查应用代码 |
| 大量 TIME_WAIT | 短连接过多 | 启用 keep-alive、连接池 |
| 偶发连接失败且 SYN 重传 | 全连接或半连接队列溢出 | 调大 backlog、somaxconn，排查应用的 accept 速度 |

---

## 六、要点回顾

- **TCP 三次握手**用来确认双方收发能力并同步初始序列号，内核里对应半连接和全连接两个队列，SYN Cookie 用来防 SYN Flood。
- **四次挥手**源于全双工的双向关闭，TIME_WAIT 保证最后一个 ACK 可靠到达。CLOSE_WAIT 多说明应用没有关闭连接。
- **TLS 的本质**是用 ECDHE 协商对称密钥，用证书和签名验证身份。TLS 1.3 把握手压到 1-RTT，强制前向保密，并加密了大部分握手内容。
- **性能优化的主线**是减少握手次数（复用、恢复）和缩短 RTT（CDN、HTTP/3）。

