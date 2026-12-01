# 从基站解密到境外出网：5G 用户面、eSIM 漫游与 SNI

[原文《从一根电话线到一把私钥：通信网络中的信任边界》](aka.md)讨论了身份裁决权放在哪里，以及为什么 gNB 不持有 USIM 的长期根密钥。这篇补充沿着一条访问网站的连接继续往下走。**空口密文在 gNB 终止，应用层密文继续前行，而普通 TLS 握手中的 SNI 可以被路径上的某些观察者读到。** 三者对应不同的信任边界。

## 一、空口的逐包加密在 gNB 终止

以 5G 独立组网（SA）的 IP 数据会话为例。AKA 完成鉴权并建立密钥层级后，终端与 gNB 可以用派生的接入层密钥保护用户面。启用加密时，PDCP 在两端加解密用户面 PDU。在拆分式基站里，用户面的 PDCP 位于 **gNB-CU-UP**，这个终点可能在集中部署的机房。用户面加密和密码学完整性保护分别由会话安全策略控制，因此也需要分别判断是否启用。[1][ref-33501][2][ref-38401]

gNB 处理完 PDCP 后，恢复的是用户 IP 包。这个 IP 包若承载 HTTPS，里面的 HTTP 请求和响应仍受 TLS 保护。随后，接入网通常用 **GTP-U** 把用户 IP 包封装起来，经 **N3** 送往 UPF。到了这里，终端与 gNB 之间那层逐包保护已经结束。GTP-U 通过隧道标识把报文送入相应会话，本身只负责封装和转发，外层若需要加密，要靠独立的机制。[1][ref-33501][3][ref-29281]

3GPP TS 33.501 §9.3 要求 N3 上的用户数据受到机密性、完整性与抗重放保护，也要求 gNB 实现 IPsec。规范同时把是否采用密码学方案交给运营商，并说明物理安全环境可以涵盖接入节点之外的其他网元和链路。若部署以 IPsec ESP 保护 N3，报文在这一段会获得一层新的密码学保护，终点可以是核心网侧的安全网关。若部署依赖物理安全，这一段的信任就落在实际机房、设备和传输链路的控制上。§5.3.6 也明确要求，对处理或存放用户面明文的 gNB 组成部分落实物理防护或在安全环境中处理明文。[1][ref-33501]

这使物理基础设施的**完整性和可靠性**变得关键。机柜和光配线架的访问控制、回传线路的管理，以及转发设备和运维权限的完整性，共同决定谁有机会读取或干预未受额外密码学保护的流量。备电、冗余链路和故障切换则决定服务能否在断电、断纤或设备故障后持续运行。前者依赖可信的物理与运维边界，后者保障可用性。以太网 CRC 能发现随机传输错误，密码学完整性校验处理的则是未经授权的修改。[1][ref-33501]

## 二、跨国 eSIM 漫游时，谁能看到 SNI

eSIM 改变的是运营商订阅配置的安装方式。数据在哪里接入互联网，要看该订阅的漫游安排和 PDU 会话的路由。以境外订阅在中国大陆接入访问网、访问境外网站为例，3GPP 定义了两种可用于理解这个问题的路径。[5][ref-gsma][4][ref-23501]

| 漫游方式 | 用户数据怎么走 | 网站连接在哪里进入外部数据网络 |
| :--- | :--- | :--- |
| 归属路由（Home Routed） | 手机接入境内 gNB。用户包经 N3 到访问网 UPF，再经 N9 到归属网 UPF | 从归属侧经 N6 出网。在这个例子中，假定出网口位于境外 |
| 本地疏导（Local Breakout） | 手机接入境内 gNB。用户包经 N3 到访问网 UPF | 由访问网经 N6 本地出网，本例中出网口位于境内 |

跨运营商的 N9 还有独立的信任边界。3GPP 定义的 IPUPS 可以检查 GTP-U 报文是否属于活动会话，并丢弃畸形报文。这样的会话校验与承载链路是否加密是两个问题。[1][ref-33501]

对使用普通 TLS 1.3、未使用 ECH 的网站连接，浏览器在最初的 `ClientHello` 中以明文发送 **SNI**，通常就是要访问的主机名。HTTP 路径、请求头和正文随后处在 TLS 的加密范围内。只要观察者能取得内层握手，就可以读到 SNI。例如，具备相应流量可见性的 gNB-CU-UP、访问网 UPF、归属网 UPF 或出网后的路径节点都属于可能的观察点。对只有外层流量可见性的中途节点，判断要分两步。GTP-U 本身可以被解析，具备解封能力的观察者仍可能读到内层 SNI。若这一段还受加密的 IPsec ESP 保护，只有外层视野的观察者就无法直接提取它。[3][ref-29281][1][ref-33501][6][ref-tls]

如果连接成功使用 **ECH**（Encrypted Client Hello），实际目标的 SNI 位于加密的内层 `ClientHello`，外层仍可能出现公开名称，目标 IP 等其他网络元数据也依然可能可见。因此，**跨国 eSIM 漫游中 SNI 可以被检测到**，准确含义是普通握手到达了能够看到内层流量的观察点。[7][ref-ech]

## 三、为什么有些归属路由的流量没有被 GFW 拦截

公开测量表明，GFW 能对某些途经其过滤路径的 HTTPS 连接按 SNI 执行封锁。QUIC 的初始握手也已有按 SNI 封锁的实测记录。由此可以把问题拆成三步：**报文是否经过过滤点，过滤点是否能解析内层握手，那里是否执行对应的封锁规则。** 手机在境内只说明无线接入点的位置。[8][ref-gfweb][9][ref-quic]

对于本地疏导，访问网在境内把用户 IP 流量送入外部数据网络。若去往境外网站的路径经过部署了相应规则的过滤点，这条连接就可能按 SNI 被拦截。对于**在境外出网的归属路由**，越过国境的是运营商之间承载用户流量的漫游隧道，网站连接作为普通互联网流量出现在境外出口。若该跨境互联没有经过针对公网 HTTPS 部署的过滤处理，或沿途设备没有解析漫游隧道的内层握手，常见的公网 SNI 封锁就不会在这条路径上触发。即使访问网的 UPF 能读到内层 SNI，也要看那里是否部署并执行了对应规则。[4][ref-23501][8][ref-gfweb]

运营商之间的漫游互联承载许多用户会话，按外层链路或隧道端点粗粒度封禁，影响范围会远超一个目标网站。这可以解释为何公网规则不能简单照搬到漫游互联上。对于某一次具体的访问，网页能打开只表明这条连接没有遇到有效的拦截。要区分是路由没经过过滤点、过滤点没看到内层握手，还是规则未执行，需要该会话的路径和观测数据。公开的公网测量无法据此确认某家运营商的漫游互联策略。[4][ref-23501][8][ref-gfweb]

原文用 Keyless CDN 说明长期密钥的位置与会话解密的位置可以分离。漫游把同一问题延伸到了流量路径：**空口解密点决定谁能看见用户 IP 包，应用加密决定谁能读到业务内容，漫游出口与沿途策略决定哪些观察点有机会按 SNI 拦截连接。**

如果还想追问边缘节点拿到会话权限后能做什么，见[《鉴权之后，gNB 和 BNG 获得了什么权限？》](aka-edge-delegation.md)。

## 参考资料

1. [3GPP TS 33.501，Release 18](https://www.etsi.org/deliver/etsi_ts/133500_133599/133501/18.10.00_60/ts_133501v181000p.pdf)，§4.2.2、§5.3.6、§5.3.8、§5.9.3.4、§6.6、§9.3。
2. [3GPP TS 38.401，Release 18](https://www.etsi.org/deliver/etsi_ts/138400_138499/138401/18.06.00_60/ts_138401v180600p.pdf)，§3.1 对 gNB-CU-UP 的定义。
3. [3GPP TS 29.281，Release 18](https://www.etsi.org/deliver/etsi_TS/129200_129299/129281/18.01.00_60/ts_129281v180100p.pdf)，GTP-U 的封装与用户面接口。
4. [3GPP TS 23.501，Release 18](https://www.etsi.org/deliver/etsi_TS/123500_123599/123501/18.12.00_60/ts_123501v181200p.pdf)，§4.2.4 漫游架构与 §5.6.3 会话路由。
5. [GSMA SGP.22 v2.7](https://www.gsma.com/solutions-and-impact/technologies/esim/gsma_resources/sgp-22-v2-7/)，消费设备的远程 SIM 配置技术规范。
6. [IETF RFC 8446，TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)与 [RFC 6066，TLS 扩展](https://www.rfc-editor.org/rfc/rfc6066.html)。
7. [IETF RFC 9849，TLS Encrypted Client Hello](https://www.rfc-editor.org/rfc/rfc9849.html)，§1、§5。
8. [Hoang 与 Feamster，Measuring the Great Firewall’s Multi-layered Web Filtering Apparatus](https://www.usenix.org/publications/loginonline/measuring-great-firewall%E2%80%99s-multi-layered-web-filtering-apparatus)，HTTP 与 HTTPS 过滤的测量。
9. [Zohaib 等，Exposing and Circumventing SNI-based QUIC Censorship of the Great Firewall of China](https://www.usenix.org/conference/usenixsecurity25/presentation/zohaib)，USENIX Security 2025。

[ref-33501]: https://www.etsi.org/deliver/etsi_ts/133500_133599/133501/18.10.00_60/ts_133501v181000p.pdf
[ref-38401]: https://www.etsi.org/deliver/etsi_ts/138400_138499/138401/18.06.00_60/ts_138401v180600p.pdf
[ref-29281]: https://www.etsi.org/deliver/etsi_TS/129200_129299/129281/18.01.00_60/ts_129281v180100p.pdf
[ref-23501]: https://www.etsi.org/deliver/etsi_TS/123500_123599/123501/18.12.00_60/ts_123501v181200p.pdf
[ref-gsma]: https://www.gsma.com/solutions-and-impact/technologies/esim/gsma_resources/sgp-22-v2-7/
[ref-tls]: https://www.rfc-editor.org/rfc/rfc8446.html
[ref-ech]: https://www.rfc-editor.org/rfc/rfc9849.html
[ref-gfweb]: https://www.usenix.org/publications/loginonline/measuring-great-firewall%E2%80%99s-multi-layered-web-filtering-apparatus
[ref-quic]: https://www.usenix.org/conference/usenixsecurity25/presentation/zohaib
