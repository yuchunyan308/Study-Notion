# Web 服务器架构详解：DNS、CDN、反向代理、NGINX、负载均衡、HTTP 协议协商与 WebSocket

> 一份从浏览器访问链路出发，系统梳理现代 Web 服务基础设施的学习笔记。
>
> 内容涵盖：DNS 解析、CDN 边缘分发、正向代理与反向代理、NGINX 工作原理、L4/L7 负载均衡、HTTP/1.1/HTTP/2/HTTP/3 协议协商、WebSocket 实时通信、典型部署架构、配置示例、排障命令与实战学习路线。

---

## 目录

1. [现代 Web 服务器架构总览](#一现代-web-服务器架构总览)
2. [DNS：互联网域名解析系统](#二dns互联网域名解析系统)
3. [CDN：全球内容分发网络](#三cdn全球内容分发网络)
4. [正向代理与反向代理](#四正向代理与反向代理)
5. [NGINX：Web 服务与反向代理入口](#五nginxweb-服务与反向代理入口)
6. [NGINX 反向代理实践](#六nginx-反向代理实践)
7. [负载均衡：多台服务器协同工作](#七负载均衡多台服务器协同工作)
8. [HTTP 协议协商：HTTP/1.1、HTTP/2 与 HTTP/3](#八http-协议协商http11http2-与-http3)
9. [WebSocket：实时双向通信](#九websocket实时双向通信)
10. [完整网站部署案例](#十完整网站部署案例)
11. [部署验证与故障排查](#十一部署验证与故障排查)
12. [核心概念对照与知识地图](#十二核心概念对照与知识地图)
13. [实战学习路线](#十三实战学习路线)
14. [官方文档与标准参考](#十四官方文档与标准参考)

---

# 一、现代 Web 服务器架构总览

## 1. DNS、CDN、NGINX、负载均衡分别解决什么问题？

现代网站通常不是一台服务器直接对外提供所有服务，而是由多个网络组件协作完成请求处理。

| 组件 | 核心问题 | 主要职责 |
|---|---|---|
| DNS | 用户要访问的域名对应哪里？ | 将域名解析为 IP 地址或服务信息 |
| CDN | 如何让内容更靠近用户？ | 边缘缓存、内容分发、网络加速和安全防护 |
| WAF | 如何识别恶意 Web 请求？ | 应用层攻击检测与访问规则控制 |
| 负载均衡器 | 请求交给哪台服务器？ | 流量分配、健康检查、故障摘除 |
| 反向代理 | 谁负责接收外部请求并转发？ | 统一入口、路由、代理、TLS 终止 |
| NGINX | 如何高效处理 HTTP 流量？ | Web 服务、反向代理、负载均衡、缓存等 |
| Web 应用 | 如何执行实际业务？ | 登录、商品、订单、用户、业务 API |
| Redis | 如何快速读取共享状态？ | 缓存、会话、计数器、发布订阅等 |
| 数据库 | 如何持久化业务数据？ | 关系数据、事务、索引与查询 |
| 消息系统 | 如何异步传递事件？ | 消息队列、发布订阅、服务间解耦 |
| WebSocket 服务 | 如何保持实时双向通信？ | 聊天、通知、游戏和实时状态推送 |

DNS 主要提供寻址信息，并不负责持续转发网页内容；CDN、反向代理和负载均衡才会参与 HTTP 流量的处理或转发。

## 2. 典型 Web 网站整体架构

```mermaid
flowchart TD
    U[用户客户端<br/>浏览器 / 手机 App / 桌面客户端]
    DNS[DNS 服务<br/>A / AAAA / CNAME / HTTPS]
    CDN[CDN 边缘网络<br/>缓存 / WAF / DDoS 防护 / TLS]
    LB[负载均衡器<br/>流量分配 / 健康检查]
    N[NGINX 反向代理集群<br/>TLS / HTTP 路由 / 静态资源]
    A1[应用实例 A]
    A2[应用实例 B]
    WS[WebSocket 服务]
    R[(Redis)]
    DB[(MySQL / PostgreSQL)]
    MQ[消息系统]

    U --> DNS --> CDN
    CDN -->|缓存命中| U
    CDN -->|缓存未命中 / 动态请求| LB
    LB --> N
    N --> A1
    N --> A2
    N --> WS
    A1 --> R
    A2 --> R
    A1 --> DB
    A2 --> DB
    WS --> MQ
    MQ --> WS
```

这是概念架构。实际部署中，CDN、WAF、负载均衡器和反向代理可能由同一家云厂商提供，也可能部署在不同设备、实例或集群上；具体顺序还会因架构设计而变化。

## 3. 一次真实的网站访问发生了什么？

以用户在 Chrome 中输入 `https://www.example.com` 为例：

| 步骤 | 发生的事情 | 相关技术 |
|---|---|---|
| 1 | 浏览器检查本地缓存、域名解析缓存 | Browser Cache、DNS Cache |
| 2 | 查询域名对应的网络地址 | DNS |
| 3 | 连接 CDN 或网站入口节点 | IP、TCP 或 QUIC |
| 4 | 验证服务器身份并建立安全通信 | TLS 1.3；HTTP/3 中由 QUIC 集成承载 |
| 5 | 协商或发现可用 HTTP 协议 | ALPN、Alt-Svc、DNS HTTPS 记录 |
| 6 | 请求到达 CDN 边缘节点 | CDN、WAF |
| 7 | 判断能否直接返回缓存内容 | CDN Cache |
| 8 | 缓存未命中时访问源站 | Origin / 回源 |
| 9 | 将请求分配给可用后端 | Load Balancer |
| 10 | 根据域名、路径等规则转发 | NGINX / Reverse Proxy |
| 11 | 执行业务逻辑 | Web Application |
| 12 | 查询缓存、数据库或消息系统 | Redis、PostgreSQL、消息队列 |
| 13 | 生成 HTTP 响应并沿链路返回 | HTTP Response |

并非每次访问都经过所有组件。例如，图片如果已经缓存在 CDN 边缘节点，可能直接由 CDN 返回，完全不经过源站。相反，创建订单的 POST 请求通常需要进入源站应用处理，不应被当作普通静态资源缓存。

---

# 二、DNS：互联网域名解析系统

## 1. 为什么需要 DNS？

计算机网络使用 IP 地址寻址，但人类更容易记住域名：

```text
142.250.72.14
```

比起记住 IP 地址，用户更习惯访问：

```text
google.com
github.com
openai.com
example.com
```

DNS（Domain Name System，域名系统）是一个分布式、层级化的命名与查询系统，负责将域名映射为 IP 地址或其他服务信息。

可以类比为：

| 现实生活 | 网络系统 |
|---|---|
| 联系人姓名 | 域名 |
| 电话号码 | IP 地址 |
| 电话查询服务 | DNS |
| 查到号码后拨打电话 | 根据 IP 建立网络连接 |

一个域名可以对应多个 IP，一个 IP 也可能服务多个域名。

## 2. DNS 的四种核心角色

### 2.1 Stub Resolver（客户端存根解析器）

运行在操作系统或客户端网络组件中，负责向 DNS 解析服务发起查询。应用通常不直接与根 DNS、顶级域 DNS 逐层交互。

### 2.2 Recursive Resolver（递归解析器）

代表客户端完成查找工作。常见的递归解析器包括运营商 DNS、企业 DNS，以及公共 DNS 服务，例如：

- Google Public DNS：`8.8.8.8`、`8.8.4.4`
- Cloudflare DNS：`1.1.1.1`、`1.0.0.1`

递归解析器一般先查缓存；缓存没有可用答案时，才继续向 DNS 层级体系查询。

### 2.3 Root Name Server（根 DNS 服务器）

DNS 层级体系的根。根服务器提供顶级域的委派信息，例如告诉解析器 `.com` 的下一步查询应前往哪些顶级域服务器。

### 2.4 Authoritative Name Server（权威 DNS 服务器）

保存某个 DNS 区域的权威记录，提供最终权威答案。例如 `www.example.com` 对应的 A、AAAA 或其他记录。

## 3. 递归解析流程

假设递归解析器没有缓存 `www.example.com` 的答案，典型查询过程如下：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant R as 递归 DNS
    participant Root as 根 DNS
    participant TLD as .com 顶级域 DNS
    participant Auth as example.com 权威 DNS

    C->>R: 查询 www.example.com
    R->>Root: 查询 www.example.com
    Root-->>R: 返回 .com 的委派信息
    R->>TLD: 查询 www.example.com
    TLD-->>R: 返回 example.com 的权威 DNS 信息
    R->>Auth: 查询 www.example.com
    Auth-->>R: 返回最终记录
    R-->>C: 返回解析结果并缓存
```

实际情况可能更简单：只要递归解析器已有尚未过期的缓存，就不必重新访问根 DNS、顶级域 DNS 和权威 DNS。

## 4. 常见 DNS 记录类型

| 类型 | 含义 | 示例或用途 |
|---|---|---|
| A | 域名映射到 IPv4 地址 | `www.example.com → 192.0.2.10` |
| AAAA | 域名映射到 IPv6 地址 | `www.example.com → 2001:db8::10` |
| CNAME | 域名别名 | `www → example.cdn-provider.net` |
| NS | 指定 DNS 区域的权威服务器 | `ns1.example.com` |
| MX | 邮件接收服务器 | 邮件系统路由 |
| TXT | 文本记录 | SPF、域名验证等 |
| CAA | 限定允许为域名签发证书的 CA | 证书颁发策略 |
| SRV | 发布特定服务的位置和端口 | 服务发现 |
| HTTPS | 发布 HTTPS 服务参数 | ALPN、端口及其他连接参数 |

### 4.1 A 和 AAAA

```dns
www.example.com.  A     192.0.2.10
www.example.com.  AAAA  2001:db8::10
```

一个域名可以同时发布 IPv4 和 IPv6 地址。

### 4.2 CNAME

```dns
www.example.com. CNAME example.cdn-provider.net.
```

CNAME 表示别名。解析器需要继续查询目标名称，才能获得最终地址记录。CNAME 与同一名称下的其他记录存在规范约束，不能随意混用。

### 4.3 MX

```dns
example.com. MX 10 mail.example.com.
```

它用于指示负责接收该域名邮件的服务器。邮件服务商通常会要求域名管理员配置 MX、SPF、DKIM、DMARC 等相关 DNS 记录。

### 4.4 HTTPS 记录

HTTPS 记录属于 SVCB（Service Binding）记录体系，可以发布 HTTPS 服务端点和连接参数，例如支持的 ALPN 协议、端口及其他提示信息。它能帮助客户端提前发现服务器提供的服务能力，是 DNS 与现代 HTTPS/HTTP/3 服务发现之间的联系之一。

## 5. TTL：DNS 缓存时间

TTL（Time To Live）表示 DNS 记录允许被缓存的时间。

例如：

```dns
www.example.com. 300 IN A 192.0.2.10
```

`300` 表示 300 秒，即 5 分钟。

如果网站把地址从 `192.0.2.10` 改为 `192.0.2.20`，已经缓存旧答案的递归解析器可能在 TTL 到期前继续返回旧地址。因此，DNS 变更不代表全世界的客户端会瞬时切换。

TTL 常用于：

- 控制 DNS 缓存时间；
- 服务器迁移；
- 故障切换；
- 流量调度；
- 域名变更。

降低 TTL 也不保证绝对即时切换，因为递归缓存、负缓存和客户端缓存等因素仍可能产生影响。

## 6. DNS 负载均衡

DNS 可以给同一个域名返回多个 IP：

```dns
www.example.com. A 203.0.113.10
www.example.com. A 203.0.113.20
www.example.com. A 203.0.113.30
```

DNS 服务商还可以根据地理位置、网络运营商、节点健康情况或预设策略返回不同记录，这通常称为 DNS 负载均衡或 DNS 流量调度。

但 DNS 处理的是域名解析，并不是每个 HTTP 请求。解析结果可能被客户端或递归解析器缓存，因此 DNS 调度不能完全替代应用层负载均衡。

## 7. Windows / Linux DNS 实践

Windows CMD：

```bash
# 查询域名
nslookup www.example.com

# 指定公共 DNS 查询
nslookup www.example.com 1.1.1.1

# 查看本机 DNS 缓存
ipconfig /displaydns

# 清理本机 DNS 缓存
ipconfig /flushdns
```

安装 `dig` 的系统：

```bash
dig www.example.com
dig www.example.com A
dig www.example.com AAAA

# 跟踪 DNS 委派查询链
dig +trace www.example.com
```

**本节要点：DNS 负责找到服务入口，不负责传输网页内容。**

---

# 三、CDN：全球内容分发网络

## 1. 为什么需要 CDN？

假设网站源站位于广州，用户分布在中国大陆、台湾、日本、美国和欧洲。如果所有请求都直接回到广州，远距离网络传输、运营商互联和国际链路拥塞可能增加延迟。

CDN（Content Delivery Network，内容分发网络）的基本思路，是在不同地区部署边缘节点，将内容缓存或分发到更接近用户的位置。

```text
没有 CDN：
美国用户 ───────────────→ 广州源站

使用 CDN：
美国用户 ─→ 美国边缘节点 ─→（需要时）广州源站
```

## 2. CDN 基本架构

```mermaid
flowchart TD
    O[源站 Origin Server]
    S[Origin Shield / 回源保护层]
    A[亚洲边缘 POP]
    E[欧洲边缘 POP]
    U[美洲边缘 POP]
    UA[亚洲用户]
    UE[欧洲用户]
    UU[美洲用户]

    O <--> S
    S <--> A
    S <--> E
    S <--> U
    UA --> A
    UE --> E
    UU --> U
```

常见组成：

- **边缘节点（Edge）**：直接服务终端用户；
- **缓存系统（Cache）**：存储可缓存资源；
- **回源系统（Origin Fetch）**：缓存未命中时访问源站；
- **调度系统**：选择接入节点和网络路径；
- **安全系统**：WAF、DDoS 防护、机器人检测等。

POP（Point of Presence）是网络服务接入点，通常是节点或数据中心集群，不一定只是一台服务器。

## 3. CDN 缓存命中与未命中

### 3.1 Cache HIT（缓存命中）

```text
用户请求
   ↓
CDN 边缘节点
   ↓
找到缓存对象
   ↓
直接返回用户
```

不需要访问源站。

### 3.2 Cache MISS（缓存未命中）

```text
用户请求
   ↓
CDN 边缘节点
   ↓
没有缓存对象
   ↓
回源请求
   ↓
源站返回资源
   ↓
CDN 根据规则缓存资源
   ↓
返回用户
```

后续请求可能命中刚才建立的缓存。

## 4. 不同资源的缓存策略

| 资源 | 常见缓存策略 |
|---|---|
| 带版本号或哈希的 CSS | 可长期缓存 |
| 带哈希文件名的 JS | 可长期缓存 |
| 图片 | 按更新频率设置缓存时间 |
| HTML 页面 | 根据业务决定缓存或重新验证 |
| 用户个人信息 API | 通常不使用共享缓存 |
| 订单 API | 通常不缓存 |
| 实时聊天连接 | 不按普通静态资源缓存 |

缓存策略必须结合资源是否公开、是否个性化、是否允许共享缓存来判断。

## 5. Cache-Control：HTTP 缓存控制

长期缓存静态资源的例子：

```http
HTTP/1.1 200 OK
Content-Type: image/png
Cache-Control: public, max-age=31536000, immutable
```

含义：

- `public`：允许共享缓存存储；
- `max-age=31536000`：新鲜有效期为一年；
- `immutable`：新鲜期内资源预期不会变化。

这适合使用内容哈希文件名的静态资源：

```text
app.8f92a1c.js
style.74abc2.css
```

文件内容变化时，构建工具生成新的文件名，浏览器就可以安全地继续缓存旧文件。

不希望被缓存保存的敏感响应可以使用：

```http
Cache-Control: private, no-store
```

常见指令：

| 指令 | 含义 |
|---|---|
| `public` | 允许共享缓存存储 |
| `private` | 仅允许私有缓存存储 |
| `no-cache` | 可以存储，但使用前必须重新验证 |
| `no-store` | 不应存储响应 |
| `max-age` | 客户端缓存的新鲜有效时间 |
| `s-maxage` | 共享缓存的新鲜有效时间 |

特别注意：`no-cache` 不等于 `no-store`。前者允许存储但要求重新验证；后者要求不存储。

## 6. Cache Key：缓存键设计

假设请求：

```text
https://example.com/product?id=1001
```

缓存系统需要判断两个请求是否对应同一缓存对象。基础 Cache Key 可能包含：

```text
协议 + 域名 + 路径 + 查询参数
```

因此：

```text
/product?id=1001
/product?id=1002
```

通常应该对应不同缓存对象。

有些场景还要考虑：

- Cookie；
- Authorization；
- Accept-Encoding；
- Accept-Language；
- 设备类型；
- 自定义请求头。

**缓存键配置错误可能导致用户数据串用。** 例如，若用户个人页面没有正确按身份隔离，却被共享缓存复用，就可能造成隐私信息泄露。因此账户、订单、个人资料等内容必须谨慎设置缓存策略。

## 7. Origin Shield：回源保护

全球大量边缘节点同时遇到缓存未命中时，可能同时向源站请求同一资源，形成回源压力。

Origin Shield 在边缘节点与源站之间增加共享缓存或回源聚合层：

```text
用户
  ↓
边缘节点
  ↓
Origin Shield
  ↓
源站
```

它可以减少重复回源，保护源站。大型 CDN 还会处理缓存击穿、缓存雪崩、热点资源和回源失败等问题。

## 8. CDN 不只是缓存

| 功能 | 作用 |
|---|---|
| DDoS 防护 | 缓解大规模流量攻击 |
| WAF | 检测和拦截恶意 Web 请求 |
| Bot Management | 管理自动化机器人流量 |
| TLS 终止 | 在边缘节点处理 HTTPS |
| 图片优化 | 转换图片格式、尺寸和质量 |
| Gzip / Brotli | 压缩文本资源 |
| 边缘计算 | 在边缘节点执行轻量逻辑 |
| 全球调度 | 选择适当的接入节点和路径 |

常见服务商包括：

- [Cloudflare](https://www.cloudflare.com/)：CDN、DNS、WAF、DDoS 防护和边缘计算；
- [Akamai](https://www.akamai.com/)：全球内容分发和网络安全；
- [Amazon CloudFront](https://aws.amazon.com/cloudfront/)：与 AWS 源站、对象存储和计算服务集成；
- [腾讯云 CDN](https://cloud.tencent.com/product/cdn)：内容分发和加速服务。

**本节要点：CDN 是分布式边缘交付体系，不只是存放图片的缓存服务器。**

---

# 四、正向代理与反向代理

## 1. 代理服务器是什么？

代理服务器（Proxy Server）是网络中的中介：接收一方请求，再代表这一方与另一方通信。常见分为正向代理和反向代理。

## 2. 正向代理（Forward Proxy）

正向代理代表客户端访问互联网：

```text
你的电脑
   ↓ 请求访问网站
正向代理服务器
   ↓ 代替客户端访问
目标网站服务器
```

从目标网站看来，请求通常来自代理服务器，而不是直接来自用户电脑。

常见应用：

- 企业统一网络出口；
- 网络访问控制与审计；
- 内容过滤；
- 代理缓存；
- 代理隧道。

客户端或网络管理员通常需要配置代理地址和端口。

## 3. 反向代理（Reverse Proxy）

反向代理代表服务器集群接收外部请求：

```text
用户
  ↓
统一域名 / 入口
  ↓
反向代理
  ├── 用户服务
  ├── 商品服务
  └── 订单服务
```

用户访问统一域名，不需要知道内部后端服务器的实际地址和数量。反向代理根据配置把请求转发到相应服务。

## 4. 正向代理与反向代理对比

| 对比 | 正向代理 | 反向代理 |
|---|---|---|
| 代表谁工作 | 客户端 | 服务器 |
| 主要隐藏谁 | 客户端 | 后端服务器 |
| 谁配置代理 | 通常是客户端或网络管理员 | 网站运维人员 |
| 主要用途 | 统一出口、访问控制、审计 | 负载均衡、路由、安全、缓存 |
| 常见软件 | Squid、企业代理 | NGINX、HAProxy |

形象理解：

- **正向代理**：你找中介帮你联系别人；
- **反向代理**：别人来到统一服务窗口，由窗口安排内部工作人员处理。

## 5. 反向代理能做什么？

| 功能 | 具体作用 |
|---|---|
| 统一入口 | 外部只需要访问一个或少量域名 |
| TLS 终止 | 在统一入口处理 HTTPS 加密连接 |
| 路由转发 | 按域名、路径等条件转发 |
| 负载均衡 | 分发到多个后端 |
| 静态资源服务 | 直接返回 HTML、CSS、JS、图片 |
| 缓存 | 缓存适合缓存的后端响应 |
| 访问控制 | IP 白名单、黑名单、限流 |
| 请求改写 | 修改请求头、路径和响应头 |
| 压缩 | Gzip、Brotli 等 |
| WebSocket 代理 | 转发双向长连接 |

---

# 五、NGINX：Web 服务与反向代理入口

## 1. NGINX 是什么？

[NGINX](https://nginx.org/) 是高性能、事件驱动的网络服务器软件。它可以承担：

- HTTP Web 服务器；
- HTTPS 服务器；
- 反向代理；
- HTTP 负载均衡；
- TCP / UDP 代理；
- HTTP 缓存；
- 静态文件服务；
- WebSocket 代理；
- HTTP/2 和（在相应版本、构建和配置条件下）HTTP/3 接入。

NGINX 通常不负责直接实现用户注册、订单结算等业务逻辑，而是负责接收、处理和转发网络流量。

## 2. 为什么 NGINX 能处理大量并发连接？

一种传统服务器设计是为每个连接或请求分配独立线程或进程。连接数量很大时，会带来线程/进程内存开销、调度开销、上下文切换和阻塞等待等成本。

NGINX 使用事件驱动、非阻塞 I/O 架构，由相对较少的工作进程管理大量连接。

### 2.1 Master / Worker 进程模型

```mermaid
flowchart TD
    M[Master Process<br/>读取配置、管理 Worker、平滑重载]
    W1[Worker 1<br/>事件循环 / 非阻塞 I/O]
    W2[Worker 2<br/>事件循环 / 非阻塞 I/O]
    W3[Worker 3<br/>事件循环 / 非阻塞 I/O]
    C[大量客户端连接]
    M --> W1
    M --> W2
    M --> W3
    W1 --> C
    W2 --> C
    W3 --> C
```

**Master Process（主进程）**：

- 读取和检查配置；
- 创建和管理 Worker；
- 重新加载配置；
- 管理 Worker 生命周期；
- 处理优雅退出。

**Worker Process（工作进程）**：

- 接收客户端连接；
- 读取并解析请求；
- 运行代理模块；
- 与后端通信；
- 将响应返回客户端。

### 2.2 事件驱动模型

例如后端需要 500 毫秒才能返回数据，事件驱动模型不要求 Worker 在这段时间内一直阻塞等待。Worker 可以先处理其他连接，收到后端响应事件后再继续处理原连接。

在 Linux 环境中，常见底层机制是 `epoll`；在 BSD/macOS 环境中，可使用 `kqueue`。

高并发不等于无限并发。文件描述符、内存、带宽、CPU、连接数限制和上游服务处理能力仍会约束实际容量。

## 3. NGINX 常见模块

| 模块 | 主要功能 |
|---|---|
| `ngx_http_core_module` | HTTP 核心功能 |
| `ngx_http_ssl_module` | HTTPS / TLS |
| `ngx_http_proxy_module` | HTTP 反向代理 |
| `ngx_http_upstream_module` | 后端服务器组与负载均衡 |
| `ngx_http_v2_module` | HTTP/2 |
| `ngx_http_v3_module` | HTTP/3 / QUIC（需相应构建支持） |
| `ngx_http_gzip_module` | Gzip 压缩 |
| `ngx_http_rewrite_module` | URL 重写 |
| `ngx_http_fastcgi_module` | FastCGI 转发 |
| `ngx_http_realip_module` | 真实客户端 IP 处理 |
| `ngx_stream_core_module` | TCP / UDP 代理 |

具体模块是否可用取决于 NGINX 版本、编译参数、发行版包和商业版本功能。

---

# 六、NGINX 反向代理实践

## 1. 最简单的反向代理配置

假设后端应用监听：

```text
127.0.0.1:8080
```

用户访问 `http://www.example.com`，由 NGINX 转发到后端。

```nginx
server {
    listen 80;
    server_name www.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 2. 关键配置解释

| 配置 | 含义 |
|---|---|
| `server` | 定义虚拟服务器配置块 |
| `listen 80` | 监听 TCP 80 端口 |
| `server_name` | 匹配请求中的域名 |
| `location /` | 匹配请求路径 |
| `proxy_pass` | 指定后端服务器 |
| `proxy_set_header` | 设置发往上游的请求头 |

最核心的配置是：

```nginx
proxy_pass http://127.0.0.1:8080;
```

它告诉 NGINX 将匹配到的请求代理给后端应用。

## 3. 为什么要传递代理请求头？

客户端真正连接的是 NGINX，后端应用看到的直接 TCP 对端通常是 NGINX。因此需要根据架构把原始请求的一些信息传递给后端。

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

- `Host`：保留原始访问域名；
- `X-Real-IP`：传递 NGINX 当前看到的客户端地址；
- `X-Forwarded-For`：追加代理链中的来源地址信息；
- `X-Forwarded-Proto`：告知后端原始请求使用 HTTP 还是 HTTPS。

**安全提醒：** 如果 NGINX 前面还有 CDN 或其他代理，`$remote_addr` 可能是上一层代理地址。需要正确配置可信代理列表和真实 IP 处理，不能无条件信任任意客户端提交的 `X-Forwarded-For`，否则来源 IP 可以被伪造。

## 4. `proxy_pass` 的 URI 行为

以下两种配置行为不同。

### 配置 A：`proxy_pass` 不带 URI 部分

```nginx
location /api/ {
    proxy_pass http://backend;
}
```

访问：

```text
/api/user
```

通常上游收到：

```text
/api/user
```

### 配置 B：`proxy_pass` 带 URI `/`

```nginx
location /api/ {
    proxy_pass http://backend/;
}
```

访问：

```text
/api/user
```

通常上游收到：

```text
/user
```

原因是第二种配置指定了 URI `/`，匹配的 location 前缀会被替换。实际 URI 替换还会受到变量、正则 location 等配置形式影响，部署前应使用 NGINX 官方文档核对。

---

# 七、负载均衡：多台服务器协同工作

## 1. 为什么需要负载均衡？

单台后端服务器处理能力有限。流量增长后，可以增加应用实例，由负载均衡器把请求分配给多台服务器：

```text
                ┌── Backend A
用户 → NGINX/LB ├── Backend B
                └── Backend C
```

负载均衡主要解决：

1. 分摊服务器负载；
2. 提高整体吞吐能力；
3. 提升可用性；
4. 支持横向扩展。

如果每台服务器的能力、请求复杂度和瓶颈完全一致，增加实例可能提升总处理能力；实际效果仍取决于数据库、缓存、网络和共享依赖等瓶颈。

## 2. L4 与 L7 负载均衡

### 2.1 L4：四层负载均衡

工作在传输层，主要依据：

- 源 IP；
- 目标 IP；
- TCP / UDP 端口；
- 传输层协议。

它通常不解析 HTTP 路径、Cookie 或 POST 参数，适合 TCP/UDP 转发、数据库连接和 TLS 透传等场景。

### 2.2 L7：七层负载均衡

工作在应用层，能够理解 HTTP 请求内容，例如：

```http
GET /api/users HTTP/1.1
Host: example.com
```

可以根据域名、路径、请求头或 Cookie 将不同请求转发给不同后端。

| 对比 | L4 | L7 |
|---|---|---|
| 工作层级 | 传输层 | 应用层 |
| 主要依据 | IP、端口、TCP/UDP | 域名、路径、HTTP 头等 |
| 是否理解 HTTP | 通常不需要 | 需要 |
| TLS 处理 | 可透传，也可由设备终止 | 检查加密 HTTP 内容时通常要终止 TLS |
| 常见用途 | TCP/UDP 转发、连接级调度 | API 路由、按路径分流、HTTP 规则 |

## 3. 常见负载均衡算法

### 3.1 Round Robin：轮询

假设有 A、B、C 三台服务器：

```text
请求 1 → A
请求 2 → B
请求 3 → C
请求 4 → A
请求 5 → B
请求 6 → C
```

优点：简单，适合服务器能力相近、请求耗时相近的情况。

不足：不考虑当前连接数、请求耗时和实际负载。

### 3.2 Weighted Round Robin：加权轮询

```text
A：weight=5
B：weight=3
C：weight=2
```

在相应调度实现下，大致按 50%、30%、20% 的权重比例分配请求，适合服务器性能不同的情况。

```nginx
upstream backend {
    server 192.168.1.10:8080 weight=5;
    server 192.168.1.11:8080 weight=3;
    server 192.168.1.12:8080 weight=2;
}
```

### 3.3 Least Connections：最少连接

倾向选择当前活跃连接数较少的服务器：

```nginx
upstream backend {
    least_conn;

    server 192.168.1.10:8080;
    server 192.168.1.11:8080;
    server 192.168.1.12:8080;
}
```

适合请求耗时差异较大或存在较多长连接的场景。但连接数不一定等于 CPU 或业务负载，仍需结合服务特性评估。

### 3.4 IP Hash：客户端 IP 哈希

```nginx
upstream backend {
    ip_hash;

    server 192.168.1.10:8080;
    server 192.168.1.11:8080;
    server 192.168.1.12:8080;
}
```

同一来源 IP 的请求通常映射到同一台服务器，可提供一定会话亲和性。

不足：多人可能共用同一个公网 IP；用户切换网络后 IP 可能变化；服务器增减也可能改变映射关系。

### 3.5 Generic Hash：通用哈希

```nginx
upstream backend {
    hash $request_uri consistent;

    server 192.168.1.10:8080;
    server 192.168.1.11:8080;
    server 192.168.1.12:8080;
}
```

以 URI 作为哈希键。`consistent` 使用一致性哈希机制，能够降低服务器增减时大量键重新映射的程度。可用于缓存分片或需要稳定映射的场景。

### 3.6 其他算法

一些负载均衡产品还支持随机、最少时间、基于响应时间或更复杂的加权策略。不同产品和版本支持范围不同。NGINX Open Source 与 NGINX Plus 的功能也存在差异。

## 4. 完整 NGINX upstream 配置示例

```nginx
http {
    upstream backend {
        least_conn;

        server 192.168.1.10:8080
               weight=3
               max_fails=3
               fail_timeout=10s;

        server 192.168.1.11:8080
               weight=2
               max_fails=3
               fail_timeout=10s;

        server 192.168.1.12:8080
               weight=1
               max_fails=3
               fail_timeout=10s;
    }

    server {
        listen 80;
        server_name www.example.com;

        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

这段配置：

1. 定义名为 `backend` 的后端服务器组；
2. 使用最少连接算法；
3. 配置三台服务器；
4. 设置不同权重；
5. 设置被动故障判定参数；
6. 将外部请求代理到这个服务器组。

`max_fails` 和 `fail_timeout` 属于被动健康检查相关参数，并不等于定时主动探测。开源 NGINX 主要依靠实际请求结果进行被动故障判定；NGINX Plus 还提供主动健康检查等高级能力。

## 5. 健康检查：服务器宕机怎么办？

健康检查用于判断后端是否可用，并在故障时停止向其分配流量。

### 被动健康检查

通过实际请求的失败情况判断后端是否异常。

### 主动健康检查

负载均衡器按周期主动发送探测请求，例如：

```http
GET /health HTTP/1.1
Host: backend.example.com
```

健康服务可以返回：

```http
HTTP/1.1 200 OK

OK
```

常见健康接口：

- `/health`：通用健康检查；
- `/health/live`：进程是否存活；
- `/health/ready`：应用是否已经准备好接收业务流量。

健康检查不宜无条件依赖所有下游服务。否则数据库短暂故障可能导致所有应用实例同时被判定不可用，引发级联故障。

## 6. Session 与负载均衡

如果 Session 仅存在单台应用服务器内存，用户下一次请求被分配到另一台服务器时，可能找不到原 Session：

```text
第一次请求：用户 A → Backend A → 登录成功，Session 存在 A
第二次请求：用户 A → Backend B → B 找不到该 Session
```

常见解决方案：

| 方案 | 原理 | 特点 |
|---|---|---|
| Sticky Session | 把用户尽量固定到特定后端 | 简单，但会降低调度灵活性 |
| Redis 共享 Session | 多台应用服务器共享会话数据 | 常见、易横向扩展 |
| JWT 等令牌认证 | 通过签名令牌验证身份 | 减少服务端会话依赖，但要管理令牌失效与刷新 |

生产系统通常倾向让应用尽量无状态，将必要共享数据放在 Redis 或数据库等共享存储中。移动用户网络切换时 IP 可能变化，因此不宜过度依赖 IP Hash 作为唯一会话方案。

---

# 八、HTTP 协议协商：HTTP/1.1、HTTP/2 与 HTTP/3

## 1. 为什么网站可以同时支持多个 HTTP 版本？

客户端和服务器可能同时支持 HTTP/1.1、HTTP/2、HTTP/3。实际使用哪个版本，取决于客户端能力、服务器能力、协议发现结果、协商结果和网络环境。

## 2. ALPN：应用层协议协商

ALPN（Application-Layer Protocol Negotiation）是 TLS 扩展，用于在 TLS 握手阶段协商应用层协议。

常见 ALPN 标识：

| 标识 | 协议 |
|---|---|
| `http/1.1` | HTTP/1.1 |
| `h2` | HTTP/2 over TLS |
| `h3` | HTTP/3 over QUIC 的应用协议标识 |

客户端可以在 TLS ClientHello 中声明支持的协议，服务器选择一个共同支持的协议。HTTP/2 over TLS 的 ALPN 标识是 `h2`。

## 3. HTTP/3 的服务发现

HTTP/3 使用 QUIC + TLS 1.3，不是传统 TCP/TLS 连接。客户端需要知道服务端提供 HTTP/3 的能力。

### 3.1 Alt-Svc 响应头

服务器可以通过 HTTP 响应告知客户端可使用 HTTP/3：

```http
Alt-Svc: h3=":443"; ma=86400
```

它表示该服务可以通过指定端口使用 HTTP/3，客户端可在有效期内缓存这项信息。

### 3.2 DNS HTTPS 记录

DNS HTTPS 记录可以发布 HTTPS 服务参数，例如 ALPN 和端口等，使客户端提前获知服务能力。

## 4. 简化的协议选择流程

```mermaid
flowchart TD
    A[浏览器访问 HTTPS 网站] --> B[DNS 解析]
    B --> C[获取服务地址与能力信息]
    C --> D{客户端与服务端支持 QUIC / HTTP/3？}
    D -->|是，且网络可用| E[QUIC + TLS 1.3]
    D -->|否或 UDP 不可用| F[TCP + TLS]
    E --> G[HTTP/3]
    F --> H{ALPN 协商}
    H -->|h2| I[HTTP/2]
    H -->|http/1.1| J[HTTP/1.1]
```

这不是说浏览器必须先完整尝试 HTTP/1.1，再升级 HTTP/2、HTTP/3。客户端会利用已有服务信息及协议协商机制选择连接方式。若 UDP 被网络环境阻止，客户端可能回退到 HTTP/2 或 HTTP/1.1。

## 5. NGINX 同时支持 HTTP/1.1、HTTP/2、HTTP/3 的配置示意

较新的 NGINX 版本和构建环境中，可以使用类似配置：

```nginx
server {
    # TCP 443：HTTPS / HTTP/1.1 / HTTP/2
    listen 443 ssl;
    http2 on;

    # UDP 443：HTTP/3 / QUIC
    listen 443 quic reuseport;
    http3 on;

    server_name example.com;

    ssl_certificate     /etc/nginx/cert.pem;
    ssl_certificate_key /etc/nginx/key.pem;

    # 告诉客户端可使用 HTTP/3
    add_header Alt-Svc 'h3=":443"; ma=86400' always;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**部署前必须核实：**

- 当前 NGINX 版本与构建是否支持 HTTP/2、HTTP/3；
- 是否具备对应模块和依赖；
- 证书路径和权限是否正确；
- 防火墙和云安全组是否放行 UDP 443；
- CDN、上游代理和网络路径是否允许 QUIC；
- 客户端是否支持 HTTP/3。

HTTP/3 模块的成熟度、构建方式和配置语法会随 NGINX 版本演进，应以部署版本的官方文档为准。旧版本的 HTTP/2 配置语法也可能不同。

## 6. 客户端到入口与入口到后端可以使用不同协议

例如：

```text
浏览器
  │ HTTP/3
  ▼
NGINX / CDN
  │ HTTP/1.1
  ▼
Python FastAPI
```

这是正常的代理架构。NGINX 在入口终止 QUIC/TLS，然后通过另一条独立连接向后端转发请求。外部使用 HTTP/3，不代表内部服务也必须使用 HTTP/3。

---

# 九、WebSocket：实时双向通信

## 1. 为什么需要 WebSocket？

普通 HTTP 主要采用请求—响应模式：客户端发起请求，服务器处理后返回响应。但在线聊天、实时行情、协作编辑、游戏和实时监控等场景，需要服务器能够主动向客户端发送消息。

WebSocket 提供客户端与服务器之间的全双工通信。

```text
客户端                  服务器
   <------- 消息 A
消息 B ------->
   <------- 消息 C
消息 D ------->
   <------- 消息 E
```

双方可以在同一条逻辑连接上独立发送数据，不必每次都重新发起普通 HTTP 请求。

## 2. WebSocket 与普通 HTTP 对比

| 对比 | 普通 HTTP | WebSocket |
|---|---|---|
| 通信模式 | 请求—响应 | 双向通信 |
| 连接 | 可复用，也可关闭 | 建立后通常长期保持 |
| 服务器主动推送 | 需要额外机制 | 原生支持 |
| 通信方向 | 通常由请求方发起 | 双方均可主动发送 |
| 常见场景 | 网站、API、文件请求 | 聊天、实时游戏、协同、推送 |

## 3. WebSocket 地址

- `ws://`：明文 WebSocket；
- `wss://`：通过 TLS 加密的 WebSocket。

生产环境通常使用 `wss://`。

浏览器 JavaScript 示例：

```javascript
const socket = new WebSocket("wss://example.com/chat");

socket.addEventListener("open", () => {
  console.log("WebSocket connected");
  socket.send("Hello Server");
});

socket.addEventListener("message", (event) => {
  console.log("Received:", event.data);
});

socket.addEventListener("close", () => {
  console.log("WebSocket closed");
});

socket.addEventListener("error", (event) => {
  console.error("WebSocket error:", event);
});
```

## 4. 经典 WebSocket 握手：HTTP/1.1 Upgrade

传统 WebSocket 使用 HTTP/1.1 Upgrade 机制建立连接。

客户端握手请求示意：

```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://example.com
```

关键字段：

| 字段 | 作用 |
|---|---|
| `Upgrade` | 请求升级到 WebSocket |
| `Connection` | 声明连接升级 |
| `Sec-WebSocket-Key` | 客户端随机生成的握手密钥 |
| `Sec-WebSocket-Version` | WebSocket 协议版本 |
| `Origin` | 标识发起请求的源 |

服务器接受升级时返回：

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: ...
```

`101 Switching Protocols` 表示切换成功。`Sec-WebSocket-Accept` 根据客户端 Key 和 RFC 6455 规定的算法生成，用于验证握手响应是否符合协议；它本身不是用户身份认证机制。

握手成功后，双方开始交换 WebSocket 数据帧，而不是继续传输普通 HTTP 请求和响应。

## 5. WebSocket 数据帧

WebSocket 支持文本消息和二进制消息。

文本消息示例：

```json
{
  "type": "chat",
  "user": "Alice",
  "message": "Hello!"
}
```

二进制消息可以承载图片、音频、游戏数据或设备数据。

常见帧类型：

| 类型 | 作用 |
|---|---|
| Text | 文本数据 |
| Binary | 二进制数据 |
| Ping | 心跳检测 |
| Pong | 心跳响应 |
| Close | 关闭连接 |

协议规定：客户端发送的 WebSocket 数据帧必须使用掩码，服务器发送给客户端的数据帧不需要使用该掩码。

## 6. 心跳机制

长时间没有数据传输时，防火墙、NAT 或代理设备可能清理空闲连接。客户端还可能误以为连接仍然可用。

WebSocket 支持 Ping / Pong 控制帧：

```text
客户端               服务器
  Ping  ------------>
        <------------ Pong
  Ping  ------------>
        <------------ Pong
```

生产系统还应设计：

- 心跳间隔；
- 心跳超时时间；
- 断线检测；
- 自动重连；
- 指数退避重连策略；
- 重连后的身份认证；
- 断线期间的消息补偿和去重。

## 7. WebSocket 与 HTTP/2、HTTP/3 的关系

经典 WebSocket 使用 HTTP/1.1 Upgrade。HTTP/2 不允许直接照搬 HTTP/1.1 的连接级 Upgrade 机制，因此定义了 Extended CONNECT 方式：

- RFC 8441：在 HTTP/2 上建立 WebSocket；
- RFC 9220：将相关机制扩展到 HTTP/3。

| 连接方式 | WebSocket 建立方式 |
|---|---|
| HTTP/1.1 | GET + Upgrade，成功时返回 101 |
| HTTP/2 | Extended CONNECT |
| HTTP/3 | Extended CONNECT |

标准支持不代表所有 Web 服务器、反向代理和 CDN 都已实现相应能力。传统 NGINX WebSocket 代理最常见的仍是 HTTP/1.1 Upgrade 方式。

## 8. NGINX 代理 WebSocket 配置

假设 WebSocket 后端运行在 `127.0.0.1:8080`：

```nginx
http {
    # 根据客户端是否请求升级协议，动态设置 Connection
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    upstream websocket_backend {
        least_conn;
        server 127.0.0.1:8080;
        server 127.0.0.1:8081;
    }

    server {
        listen 443 ssl;
        server_name example.com;

        location /ws/ {
            proxy_pass http://websocket_backend;

            # 经典 HTTP/1.1 Upgrade 方式
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;

            # 上游长时间没有数据时的读取超时
            proxy_read_timeout 3600s;
            proxy_send_timeout 3600s;

            # 不使用普通响应缓冲
            proxy_buffering off;
        }
    }
}
```

为什么要显式转发 `Upgrade` 和 `Connection`？因为这两个字段属于逐跳请求头（Hop-by-Hop Headers），普通反向代理不会自动将它们原样传给上游。NGINX 必须按 WebSocket 代理方式设置，后端才能理解客户端希望升级协议。

`proxy_read_timeout 3600s` 并不表示连接最多只能存活一小时，而是 NGINX 等待上游连续产生数据的超时时间。需要长期保持空闲连接时，应配合应用层心跳机制。

## 9. WebSocket 大规模部署问题

假设聊天系统有 10 万用户同时在线：

```text
100000 条 WebSocket 连接
          ↓
      NGINX 集群
          ↓
    WebSocket 服务集群
```

### 9.1 连接资源

需要关注：

- 文件描述符上限；
- Worker 连接数；
- 内存消耗；
- TCP 连接状态与端口资源；
- 网络带宽；
- 心跳和重连风暴。

### 9.2 长连接负载均衡

WebSocket 建立后通常固定在当前后端服务器上。负载均衡不会在每条 WebSocket 消息到来时重新选择后端，因此需要关注连接分布是否均匀，以及实例扩缩容时如何处理已有连接。

### 9.3 跨服务器消息广播

例如用户 A 连接 WebSocket Server A，用户 B 连接 WebSocket Server B。A 所在服务需要把消息传递给 B 所在服务，通常会引入消息中间件或发布订阅系统：

```mermaid
flowchart LR
    UA[用户 A] --> SA[WebSocket Server A]
    SA --> BUS[Redis Pub/Sub / NATS / Kafka / RabbitMQ]
    BUS --> SB[WebSocket Server B]
    SB --> UB[用户 B]
```

具体选择取决于可靠性、持久化、吞吐量、消息顺序和业务复杂度。

### 9.4 断线后的消息恢复

不能假设 WebSocket 永远在线。生产系统应考虑：

- 自动重连；
- 身份重新认证；
- 消息序号；
- 未读消息补发；
- 重复消息去重；
- 客户端状态恢复。

## 10. WebSocket、SSE 与 Long Polling 对比

| 技术 | 通信方向 | 典型场景 | 特点 |
|---|---|---|---|
| WebSocket | 双向 | 聊天、协同、游戏 | 长连接、双向通信 |
| SSE | 服务器到客户端 | 通知、实时日志 | 基于 HTTP，浏览器支持自动重连机制 |
| Long Polling | 请求—响应模拟推送 | 兼容性要求较高的简单推送 | 有等待与重复请求开销 |

选择建议：

- 需要客户端与服务器频繁双向发送消息：WebSocket；
- 只需要服务器持续向浏览器推送数据：SSE；
- 需要兼容旧环境或简单推送：可以考虑 Long Polling。

不必所有实时业务都使用 WebSocket。

---

# 十、完整网站部署案例

## 1. 项目目标

假设开发一个在线业务平台，包含：

- 用户注册和登录；
- 商品展示；
- 订单处理；
- 在线聊天；
- 实时通知；
- 管理后台。

## 2. 域名规划

| 域名 | 业务 |
|---|---|
| `www.example.com` | 前端网站 |
| `api.example.com` | 后端 API |
| `ws.example.com` | WebSocket 实时服务 |
| `admin.example.com` | 管理后台 |
| `static.example.com` | 静态资源 |

不同业务使用不同子域名，便于独立部署、扩容、配置缓存和安全策略，但也要同步考虑 Cookie 域、CORS、认证与跨域策略。

## 3. 技术栈示例

```text
前端：Vue 3 / HTML / CSS / JavaScript
后端：Python FastAPI
数据库：PostgreSQL
缓存：Redis
消息系统：NATS（也可考虑 Kafka、RabbitMQ 等）
入口：NGINX
边缘服务：CDN / WAF
```

## 4. 部署架构

```mermaid
flowchart TD
    B[Browser / Mobile App]
    DNS[DNS]
    CDN[CDN + WAF]
    LB[Load Balancer]
    N[NGINX]
    FE[Frontend：Vue 3 静态资源]
    API1[FastAPI 实例 1]
    API2[FastAPI 实例 2]
    WS[WebSocket 服务]
    DB[(PostgreSQL)]
    R[(Redis)]
    MQ[NATS / 消息系统]

    B --> DNS --> CDN --> LB --> N
    N --> FE
    N --> API1
    N --> API2
    N --> WS
    API1 --> DB
    API2 --> DB
    API1 --> R
    API2 --> R
    WS --> R
    WS --> MQ
```

## 5. NGINX 多业务路由配置示例

下面是一个用于理解结构的基础示例：

```nginx
http {
    upstream api_backend {
        least_conn;
        server 127.0.0.1:8001;
        server 127.0.0.1:8002;
    }

    upstream ws_backend {
        least_conn;
        server 127.0.0.1:9001;
        server 127.0.0.1:9002;
    }

    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    server {
        listen 80;
        server_name example.com;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        http2 on;
        server_name example.com;

        ssl_certificate     /etc/nginx/ssl/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/private.key;

        # 前端静态文件及 SPA 路由回退
        location / {
            root /var/www/frontend;
            try_files $uri $uri/ /index.html;
        }

        # 后端 API
        location /api/ {
            proxy_pass http://api_backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # WebSocket
        location /ws/ {
            proxy_pass http://ws_backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header Host $host;
            proxy_read_timeout 3600s;
            proxy_send_timeout 3600s;
            proxy_buffering off;
        }

        # 静态资源缓存示例
        location /assets/ {
            root /var/www/frontend;
            expires 30d;
            add_header Cache-Control "public, max-age=2592000";
        }
    }
}
```

这是基础配置示意，不应未经审查直接作为完整生产配置。生产部署还应完善 TLS 参数、访问日志、可信代理设置、限流、错误处理、服务器权限、静态资源版本化、备份和监控等。

Vue 单页应用通常应对带内容哈希的 JS/CSS 资源设置较长缓存，而 HTML 入口文件不宜与静态资源采用完全相同的长期缓存策略，以免版本更新后出现入口文件与资源版本不一致。

## 6. 不同业务请求的链路

### 6.1 浏览商品页面

```text
浏览器
  ↓
CDN
  ↓（缓存未命中或动态请求）
NGINX
  ↓
Vue 前端静态资源
```

如果静态资源已缓存，可能直接由 CDN 提供。

### 6.2 查询商品列表

```text
浏览器
  ↓
CDN / WAF
  ↓
NGINX
  ↓
负载均衡
  ↓
FastAPI
  ├── Redis
  └── PostgreSQL
```

### 6.3 创建订单

```text
浏览器
  ↓ POST /api/orders
NGINX
  ↓
FastAPI
  ↓
PostgreSQL
  ↓
订单处理结果
```

订单接口涉及数据写入，不应被误当成普通静态资源缓存。还应设计权限校验、幂等键、事务和重复提交保护等业务机制。

### 6.4 在线聊天

```text
浏览器
  ↓ WSS
NGINX
  ↓
WebSocket Server
  ↓
NATS / Redis 等消息系统
  ↓
其他用户连接所在的 WebSocket Server
```

---

# 十一、部署验证与故障排查

## 1. NGINX 常用命令

```bash
# 检查配置语法和引用文件
nginx -t

# 输出完整配置（注意可能含敏感信息，不要随意公开）
nginx -T

# 平滑重新加载配置
nginx -s reload

# 查看 NGINX 进程
ps aux | grep nginx

# 查看网络监听端口
ss -lntup
```

配置修改后通常先执行 `nginx -t`，确认无语法错误再 reload。

## 2. 查看访问日志与错误日志

常见目录：

```text
/var/log/nginx/
    access.log
    error.log
```

实时查看：

```bash
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

可以配置更有诊断价值的访问日志格式：

```nginx
log_format main
    '$remote_addr '
    '"$request" '
    '$status '
    '$request_time '
    '$upstream_addr '
    '$upstream_response_time '
    '$server_protocol '
    '"$http_user_agent"';

access_log /var/log/nginx/access.log main;
```

建议关注：

- 客户端 IP；
- 请求方法和路径；
- HTTP 状态码；
- 请求总耗时；
- 上游服务器地址；
- 上游响应时间；
- HTTP 协议版本；
- User-Agent。

注意日志可能包含 IP、路径、查询参数等敏感信息，应按安全和隐私要求配置脱敏、访问权限和保留期限。

## 3. 常见 HTTP 状态码与故障方向

| 状态码 | 含义 | 常见原因 / 优先检查方向 |
|---|---|---|
| 400 | Bad Request | 请求格式错误、请求头异常 |
| 401 | Unauthorized | 未认证、Token 或 Session 无效 |
| 403 | Forbidden | 权限策略、WAF、访问控制 |
| 404 | Not Found | 路径、NGINX location、后端路由 |
| 408 | Request Timeout | 客户端请求超时、网络问题 |
| 429 | Too Many Requests | 限流策略、请求频率过高 |
| 500 | Internal Server Error | 后端应用内部错误 |
| 502 | Bad Gateway | 上游连接失败、上游响应无效 |
| 503 | Service Unavailable | 服务不可用、过载或维护 |
| 504 | Gateway Timeout | 等待上游响应超时 |

502、504 不一定意味着 NGINX 自身故障。NGINX 可能只是把后端服务连接失败或响应超时表现出来，需要继续检查后端、数据库、Redis、网络和资源使用情况。

## 4. 网站无法访问时的排查顺序

```bash
# 1. 检查域名解析
nslookup example.com

# 2. 测试网络连通性（注意：Ping 失败不等于网站不可访问）
ping example.com

# 3. 检查 HTTPS 握手与响应头
curl -Iv https://example.com

# 4. 尝试 HTTP/2
curl -I --http2 https://example.com

# 5. 检查 NGINX 配置
nginx -t

# 6. 查看 NGINX 错误日志
tail -f /var/log/nginx/error.log

# 7. 直接检查后端健康接口
curl -v http://127.0.0.1:8080/health
```

`ping` 使用 ICMP，服务器或网络可能屏蔽 ICMP，所以 Ping 失败不一定意味着 HTTP 服务不可访问。

## 5. WebSocket 测试

可使用 `wscat`：

```bash
npm install -g wscat

wscat -c wss://example.com/ws/
```

连接成功后输入消息测试收发。

其他工具：

- [Postman](https://www.postman.com/)：API 与 WebSocket 测试；
- [websocat](https://github.com/vi/websocat)：命令行 WebSocket 客户端；
- Chrome DevTools：观察 WebSocket 握手和 Frames。

---

# 十二、核心概念对照与知识地图

## 1. 七大核心组件总结

| 组件 | 核心问题 | 主要任务 |
|---|---|---|
| DNS | 服务在哪里？ | 域名解析和服务发现 |
| CDN | 如何更快交付内容？ | 边缘缓存和内容分发 |
| 反向代理 | 谁来接收外部请求？ | 统一入口、请求转发 |
| NGINX | 如何处理网络流量？ | Web 服务、代理和路由 |
| 负载均衡 | 请求交给谁？ | 多服务器流量调度 |
| HTTP 协商 | 使用什么协议？ | ALPN、HTTP/3 服务发现 |
| WebSocket | 如何实时双向通信？ | 持久连接和消息交换 |

## 2. 容易混淆的概念

| 概念 A | 概念 B | 核心区别 |
|---|---|---|
| DNS | CDN | 寻址与内容交付 |
| CDN | 反向代理 | 全球边缘分发与服务端入口代理 |
| 正向代理 | 反向代理 | 代理客户端与代理服务器 |
| L4 负载均衡 | L7 负载均衡 | 传输层调度与应用层调度 |
| NGINX | FastAPI | 网络入口与业务应用 |
| Redis | MySQL | 缓存/数据结构服务与关系数据库 |
| HTTP | WebSocket | 请求—响应与持久双向通信 |
| HTTP/2 | HTTP/3 | TCP 传输与 QUIC 传输 |

## 3. 现代 Web 通信知识地图

```mermaid
flowchart TD
    A[用户访问 Web 网站]
    A --> B[DNS：域名解析]
    B --> C[CDN / WAF：边缘接入与安全]
    C --> D[HTTP 协议与 TLS / QUIC]
    D --> E[负载均衡 / 反向代理]
    E --> F[NGINX：入口、路由、代理]
    F --> G[Web 应用：FastAPI / Node.js 等]
    G --> H[Redis：缓存 / 会话]
    G --> I[数据库：持久化]
    G --> J[消息系统：异步通信]
    F --> K[WebSocket：实时双向连接]
```

可以把现代 Web 通信体系归纳为三个部分：

1. **找到服务：** DNS、域名、IP、服务发现；
2. **安全、高效地把请求交给服务器：** TCP、TLS、HTTP/1.1、HTTP/2、HTTP/3、CDN、NGINX、反向代理、负载均衡；
3. **执行业务并持续交互：** FastAPI、Node.js、数据库、Redis、消息系统、WebSocket。

---

# 十三、实战学习路线

建议不要只停留在阅读配置文件，而是动手部署一个小型 Web 服务集群，把 DNS、HTTPS、NGINX、负载均衡、缓存和实时通信真正串起来。

## 阶段一：基础网络服务

**学习内容：** DNS、Linux、HTTP、端口。

**实践目标：** 理解域名解析，在 Linux 上部署最简单的 Web 服务。

## 阶段二：NGINX 入口

**学习内容：** NGINX、TLS、`proxy_pass`。

**实践目标：** 部署 NGINX，配置静态文件、HTTPS 和反向代理。

## 阶段三：多实例负载均衡

**学习内容：** `upstream`、`least_conn`、健康检查。

**实践目标：** 运行两套 FastAPI 服务，由 NGINX 分发请求，观察访问日志和故障行为。

## 阶段四：缓存与 CDN

**学习内容：** Cache-Control、ETag、TTL、Cache Key、CDN 回源。

**实践目标：** 为静态资源配置缓存，观察缓存命中和未命中。

## 阶段五：实时通信

**学习内容：** WebSocket、Redis、消息广播。

**实践目标：** 使用 FastAPI WebSocket 实现聊天功能，接入 NGINX，并测试断线重连。

## 阶段六：完善生产架构

**学习内容：** 日志、监控、限流、故障恢复、QUIC、WAF。

**实践目标：** 增加监控、容量限制、故障演练，尝试验证 HTTP/2 和 HTTP/3。

### 学习进度清单

- [ ] 阶段一：基础网络服务
- [ ] 阶段二：NGINX 入口
- [ ] 阶段三：多实例负载均衡
- [ ] 阶段四：缓存与 CDN
- [ ] 阶段五：WebSocket 实时通信
- [ ] 阶段六：完善生产架构

---

# 十四、官方文档与标准参考

以下资料适合进一步查阅。协议标准以 RFC 为准，软件功能和配置以对应版本的官方文档为准。

## 1. NGINX

- [NGINX 官方网站](https://nginx.org/)
- [NGINX Documentation](https://nginx.org/en/docs/)
- [NGINX HTTP Proxy Module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [NGINX Upstream Module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- [NGINX WebSocket Proxying](https://nginx.org/en/docs/http/websocket.html)
- [NGINX HTTP/2 Module](https://nginx.org/en/docs/http/ngx_http_v2_module.html)
- [NGINX HTTP/3 Module](https://nginx.org/en/docs/http/ngx_http_v3_module.html)

## 2. DNS

- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 8484 — DNS Queries over HTTPS（DoH）](https://www.rfc-editor.org/rfc/rfc8484)
- [RFC 9460 — Service Binding and Parameter Specification via the DNS（SVCB）](https://www.rfc-editor.org/rfc/rfc9460)
- [RFC 9461 — Service Binding Mapping for DNS Servers and Clients](https://www.rfc-editor.org/rfc/rfc9461)

## 3. HTTP 与 WebSocket

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [RFC 6455 — The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455)
- [RFC 8441 — Bootstrapping WebSockets with HTTP/2](https://www.rfc-editor.org/rfc/rfc8441)
- [RFC 9220 — Bootstrapping WebSockets with HTTP/3](https://www.rfc-editor.org/rfc/rfc9220)

## 4. TLS 与 QUIC

- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 9001 — Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001)

## 5. CDN、Web 开发与后端

- [Cloudflare Developers](https://developers.cloudflare.com/)
- [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/)
- [MDN Web Docs（中文）](https://developer.mozilla.org/zh-CN/)
- [FastAPI 官方文档](https://fastapi.tiangolo.com/)
- [PostgreSQL 官方文档](https://www.postgresql.org/docs/)
- [Redis 官方文档](https://redis.io/docs/)

---

## 总结

现代 Web 网站不是“浏览器直接连接一台服务器”这么简单，而是由域名解析、边缘网络、安全入口、反向代理、负载均衡、应用服务、数据存储和实时通信等组件协作完成。

理解整套架构时，建议始终沿着真实请求链路思考：

```text
用户
  ↓
DNS：找到服务地址
  ↓
CDN / WAF：边缘接入、缓存与安全
  ↓
TCP + TLS / QUIC：建立安全传输
  ↓
HTTP/1.1 / HTTP/2 / HTTP/3：承载 Web 请求
  ↓
负载均衡：选择后端
  ↓
NGINX：反向代理与请求路由
  ↓
FastAPI / Node.js：执行业务
  ↓
Redis / PostgreSQL / 消息系统：访问数据和分发事件
  ↓
HTTP 响应或 WebSocket 消息返回用户
```

最适合进一步动手的项目，是搭建一套 **Vue 3 + FastAPI + NGINX + Redis + PostgreSQL + WebSocket** 小型服务集群，从 DNS、HTTPS、反向代理、负载均衡、缓存到实时通信逐一部署和验证。这样就能把网络协议知识与真实 Web 工程实践连接起来。
