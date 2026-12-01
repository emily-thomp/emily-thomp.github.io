# 从光猫到 BNG：固定宽带的接入链路何时加密？

[原文《从一根电话线到一把私钥》](aka.md)用 PPPoE 和 5G 比较了入网鉴权。由此可以追问：从家里的调制解调器或光猫，到运营商处理宽带鉴权的节点，中间每一段有没有加密？**普通 ADSL、VDSL 的铜线段通常没有原生业务加密。GPON 和 XGS-PON 的光纤接入段可以按制式和配置加密，保护通常在 OLT 终止。** 要回答整个路径的问题，还要继续看 OLT 或 DSLAM 到 BNG 的汇聚段。 [1][ref-1][2][ref-2][3][ref-3][4][ref-4]

## 一、先找出三个协议各自在哪里终止

| 层次 | 典型的两端 | 处理什么 |
| --- | --- | --- |
| DSL 或 PON 接入链路 | DSL 调制解调器与 DSLAM，或 ONU/ONT 与 OLT | 恢复线路上的数据，结束接入协议。启用 PON 加密时，也在这两个端点加解密相应载荷。 |
| 宽带业务会话 | 拨号设备与 BNG（以 PPPoE 为例） | 建立 PPP 会话、执行接入策略。使用集中式 AAA 时，BNG 通常经由 RADIUS 向服务器核验凭据并取得授权。 |
| HTTPS | 客户端与 TLS 服务端（可能是 CDN 边缘节点） | 保护握手后的应用数据，覆盖接入链路、运营商汇聚和之后的互联网路径。 |

家庭设备可以把调制解调器、路由器和拨号客户端装在同一个盒子里。桥接模式也可以让独立路由器负责 PPPoE 拨号，调制解调器或光猫负责接入链路。对采用 IPoE 的部署，BNG 可依据接入线路、DHCP 和运营商策略建立会话。无论哪种设备摆法，接入协议和业务鉴权都可以在不同节点终止。 [5][ref-5][6][ref-6][7][ref-7]

## 二、铜线 DSL 通常怎样保护用户流量

ADSL 和 VDSL 通过一对双绞铜线连接用户侧调制解调器与运营商侧 DSLAM。DMT 调制、线路训练、扰码和纠错的作用是传递和恢复比特。普通 DSL 接入本身没有给用户载荷提供一层依赖秘密密钥的加密。每户通常有独立的一对铜线，共用线缆束的线路也不按 PON 的方式将各户业务在下行广播给其他用户设备。接入段的隔离很大程度上依赖线路和配线设施受到控制。 [1][ref-1][2][ref-2]

PPPoE 规定如何在以太网上建立和承载 PPP 会话。即使 PPP 用 CHAP 完成了挑战应答，成功鉴权也不会自动加密后续的 IP 包。PPP 有单独的可选加密协商机制，实际有没有这一层保护要看双方是否另外启用。这里的结论针对电话双绞线上的 DSL。另一类铜介质接入，例如同轴电缆上的 DOCSIS，另有用于保护线缆接入段的 BPI+ 机制。 [5][ref-5][8][ref-8][9][ref-9][10][ref-10]

## 三、PON 为什么要加密，能保护到哪一端

在典型 PON 中，一台 OLT 通过无源分光器连接多户 ONU。OLT 发出的下行光信号会到达同一分光树上的多个 ONU。因此，即使各 ONU 在正常工作时只处理属于自己的流量，标准仍要考虑同树设备观察其他用户下行数据的风险。 [3][ref-3]

| 制式 | 接入段加密的范围 |
| --- | --- |
| **GPON（ITU-T G.984.3）** | 基本机制使用 AES-128 CTR 保护配置为加密的下行 GEM 载荷。其基础威胁模型依赖光分配网的方向性隔离来限制 ONU 观察其他 ONU 的上行流量。这个机制不能作为上行载荷已加密的依据。 |
| **XGS-PON（ITU-T G.9807.1）** | 对非默认 XGEM 端口，OLT 可配置是否加密、仅下行加密还是上下行都加密，以及使用单播或广播密钥。仅凭光猫标着 XGS-PON，无法判断该业务端口实际启用了哪个方向。 |

这些机制的密码学端点是 **ONU 与 OLT**。它们保护的是相应的 PON 载荷。从 OLT 转发往 BNG 时，原有 PON 密文已经在 OLT 终止。若汇聚段另有链路加密，应按该机制的端点重新判断保护范围。上行光路的方向性和机房的实际访问控制能限制观察机会，密码学机密性则由启用的加密机制提供。 [3][ref-3][4][ref-4]

## 四、同一个 HTTPS 包经过光猫、OLT 和 BNG 时

以一条使用下行加密的 GPON 宽带为例。网站发回的数据先以 TLS 密文进入运营商网络，经 BNG 和汇聚网到达 OLT。OLT 再为相应的下行 PON 载荷加密，光猫收到后去掉这一层。用户设备上的 TLS 客户端最终解密应用数据。同一份数据在光纤段可以同时受 PON 和 TLS 保护，在汇聚段也可能只保留 TLS 保护。若业务改用明文 HTTP，PON 加密仍可保护配置范围内的光纤段，而应用内容在 OLT 解封后便可由能获取该段流量的观察者读取。 [3][ref-3][7][ref-7]

因此，要判断「调制解调器或 ONU 到鉴权节点有没有加密」，可以先问**接入制式是什么、哪个方向启用了什么加密、谁持有解密密钥**，再看接入节点到 BNG 之间是否另有保护。PON 上的解密权限属于相应接入设备，宽带业务准入由 BNG 与 AAA 流程处理。这两项职责可以放在不同位置，正如[《鉴权之后，gNB 和 BNG 获得了什么权限？》](aka-edge-delegation.md)讨论的那样。

## 五、铜线宽带鉴权之后，运营商怎样认出后续报文？

在典型的 **DSL + PPPoE** 接入中，鉴权通过后，运营商依靠**接入线路与已认证会话的绑定**判断后续报文归属。物理端口是这条绑定的起点。 [5][ref-5][6][ref-6][8][ref-8]

- ** MDF（主配线架） ** 把用户侧的铜线经过跳线接到指定的 DSLAM 线路端口。配线架是无源设施，只负责物理连接。
- **DSLAM**从线路端口接收并解调信号。接入网可以用逻辑接入接口、VLAN 或线路标识将线路信息传到汇聚侧，具体方式取决于部署。
- **BNG**终止 PPPoE 会话，并按接入接口等上下文将报文归入已认证的用户会话。以一种实际实现为例，BNG 用接入接口、源 MAC 地址和 PPPoE Session ID 做匹配。这些字段表明报文符合当前会话的绑定条件。 [5][ref-5][6][ref-6]

若没有另外启用密码学保护，普通 DSL + PPPoE 的后续业务帧通常**没有由用户端生成、供 BNG 逐帧验证的密码学来源凭证**。CHAP 的挑战应答验证的是会话建立或重新鉴权时对共享秘密的掌握。源 MAC 地址和 PPPoE Session ID 是匹配字段，本身不提供逐帧的来源认证或防篡改保证。 [5][ref-5][8][ref-8][9][ref-9]

因此，**线路端口回答「报文从哪条接入线路进来」，鉴权回答「哪个账户获准建立会话」，会话绑定负责把两者关联起来。** 后续归属判断依赖铜线与配线关系的完整性，也依赖 DSLAM、汇聚网和 BNG 正确传递并执行这些绑定。单凭接到某个物理端口，无法推定一个新建的 PPPoE 会话已经通过账户鉴权。

[ref-1]: https://www.itu.int/rec/T-REC-G.992.5/en "ITU-T G.992.5，ADSL2plus"
[ref-2]: https://www.itu.int/rec/T-REC-G.993.2/en "ITU-T G.993.2，VDSL2"
[ref-3]: https://www.itu.int/rec/dologin_pub.asp?id=T-REC-G.984.3-202003-I%21Amd1%21PDF-E&lang=f&type=items#page=98 "ITU-T G.984.3 Amendment 1，§12"
[ref-4]: https://www.itu.int/rec/dologin_pub.asp?id=T-REC-G.9807.1-202505-I%21Amd1%21PDF-E&lang=e&type=items#page=221 "ITU-T G.9807.1 Amendment 1，XGEM 端口加密配置"
[ref-5]: https://www.rfc-editor.org/rfc/rfc2516.html "RFC 2516，PPPoE"
[ref-6]: https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/asr9k-r6-8/bng/configuration/guide/b-bng-cg-asr9000-68x.pdf#page=108 "Cisco ASR 9000 BNG 配置指南，用户会话"
[ref-7]: https://www.rfc-editor.org/rfc/rfc8446.html "RFC 8446，TLS 1.3"
[ref-8]: https://www.rfc-editor.org/rfc/rfc1994.html "RFC 1994，PPP CHAP"
[ref-9]: https://www.rfc-editor.org/rfc/rfc1968.html "RFC 1968，PPP Encryption Control Protocol"
[ref-10]: https://account.cablelabs.com/server/alfresco/c8b29990-9e31-4c2c-82d0-e89144c3462f#page=21 "CableLabs DOCSIS 3.1 Security Specification，BPI+"
