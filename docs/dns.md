# DNS、IPv6 与连接检测

## Shadowrocket

主 DNS 和备用 DNS 均使用阿里 DNS 与 DNSPod 的 DoH，关闭系统 DNS 回退。默认关闭 IPv6。若在仅支持 IPv6 的网络中无法联网，可临时将 `ipv6` 改为 `true` 后重新检查路由和出口。

## Stash

- 业务域名及节点域名使用阿里 DNS / DNSPod DoH；DoH 服务器域名使用阿里 IP 地址形式的 DoH 引导解析，未配置 `system` 或明文 DNS，启用 TLS 证书校验。
- `follow-rule: false`，加密 DNS 直接出站。它不代表 DNS 经由代理出口，也不能承诺覆盖应用自带的所有 DNS 行为；加密解析服务不可达时不添加系统 DNS 兜底。
- 首条规则 `IP-CIDR6,::/0,REJECT,no-resolve` 拦截进入 Stash 规则匹配的 IPv6 目标；它不为匹配额外解析域名，不会关闭系统 IPv6，也不会限制代理服务器自行解析域名后使用 IPv6 出站。它与 Shadowrocket 的 `ipv6 = false` / `prefer-ipv6 = false` 不完全等价。
- 第二条规则 `PROTOCOL,STUN,REJECT,no-track` 拦截识别为 STUN 的连接，`no-track` 仅隐藏对应连接记录。可能影响 WebRTC、语音/视频通话或其他依赖 STUN 的功能；它不等于禁用全部 WebRTC，也不能保证识别所有加密封装中的 STUN。
- Stash 默认 Tunnel 仅启用 IPv4。检查客户端“网络设置 → 启用 Tunnel IPv6 路由”及流量接管范围；未进入 Stash 的流量不受这些规则约束，不能把关闭该开关等同于全面禁用 IPv6。
- Fake IP 例外包含 localhost、local、lan、localdomain、home.arpa、NTP Pool，以及原有的 Apple、iCloud、小红书域名。例外仅使 DNS 返回真实地址，不自动改变分流策略，也不保证公共 DNS 能解析内网名称。Google 跳转使用 Stash `http.url-rewrite`；HTTP 已配置对应域名的 HTTP 引擎，HTTPS 需要另行配置并信任 MitM 证书。仓库不提供证书、不默认开启 MitM。
- `CustomDirect.list` 内的 `USER-AGENT` 规则保留，但匹配依赖 HTTP 请求头可见性，不能保证加密流量也会命中。

## 检测步骤

分别在 Wi-Fi 和蜂窝网络下，用日常浏览器进行对照测试。

1. 关闭代理，打开 [IPPure](https://ippure.com/)，记录公网 IP 和 DNS 检测结果。
2. 启用配置和节点，确认测试网站的连接命中了代理规则，再检查页面的 `My IP` 是否符合预期。
3. 切换节点、网络或策略后，重新建立连接并刷新检测页。

### DNS

打开 [DNS 检测](https://ippure.com/DNS-Leak-Detect.html)，查看解析器出口。Stash 配置让 DoH 直连，解析器出口和代理出口可以不同。若出现意外的本地运营商解析器，检查客户端 DNS 设置、浏览器安全 DNS 和流量接管范围。仅凭地区相同无法判断是否使用了系统 DNS。

### WebRTC

打开 [WebRTC 检测](https://ippure.com/Browser-WebRTC-Leak-Detect.html)，对比页面显示的地址与测试前记录的公网 IP。

- 出现本地真实公网 IP，说明测试页面能看到该地址。检查代理接管范围和 STUN 连接。
- 仅出现局域网地址（如 `192.168.x.x`），说明暴露了内网地址信息，无法由此推断真实公网 IP 也已暴露。
- 仅出现预期代理出口，说明本次测试未观察到其他出口。STUN 超时或无结果时，无法据此排除泄露。

地址暴露的区别见 [RFC 8828](https://www.rfc-editor.org/rfc/rfc8828.html)。
