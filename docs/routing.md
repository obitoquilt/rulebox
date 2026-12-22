# 分流优先级

两端均按顺序匹配，命中首条规则后停止。下列顺序适用于进入客户端规则匹配的流量。

## Shadowrocket

1. `Tailscale.list` → `TAILSCALE`。
2. 依次匹配 CustomReject、CustomProxy、CustomDirect，分别拒绝、代理、直连。
3. 香港银行、Apple、Microsoft、局域网、UnBan → 直连。
4. 中国域名、中国媒体 → 直连。
5. BanAD、BanProgramAD → 拒绝。
6. 中国公司 IP、中国 IP、`GEOIP,CN` → 直连。
7. `FINAL,PROXY` → 当前选中的代理节点。

Tailscale 地址范围：匹配 `fd7a:115c:a1e0::/48` 与 `100.64.0.0/10` 后交给 `TAILSCALE` 策略；`100.64.0.0/10` 不再通过 `tun-excluded-routes` 提前绕过规则匹配。当前配置关闭 IPv6，IPv6 网段是否被接管需在设备上验证。

## Stash

内置 [Tailscale 节点](stash.md#tailscale) 运行时，Stash 先自动路由当前 Tailnet 的设备地址和 MagicDNS 域名。其余流量再按以下顺序匹配。

1. IPv6 目标 → `REJECT`；被识别为 STUN 的连接 → `REJECT`，不显示连接记录。
2. `CustomReject.list` → `REJECT`。
3. `CustomProxy.list` → 节点选择。
4. `CustomDirect.list` → `DIRECT`。
5. `HKBank.list` → 香港银行。
6. 局域网 → `DIRECT`。
7. `CustomAI.list` → AI 服务；Apple → Apple；Microsoft → Microsoft；TikTok、YouTube、Telegram → 对应策略组。
8. UnBan 直连例外 → `DIRECT`。
9. 通用广告规则 → 广告拦截。
10. 中国域名、媒体、中国 IP 与 `GEOIP,CN` → `DIRECT`。
11. `MATCH,漏网之鱼`。

在 `rules` 内，IPv6 / STUN 拦截优先于其他分流规则，因此即使目标在直连列表或局域网范围，也不会跳过这两项检查。AI 规则放在 Apple、Microsoft 通用规则之前，让 `humb.apple.com` 和列出的 Azure 依赖跟随 AI 出口。自定义直连优先级高于服务分类，因此 Kimi、DeepSeek 等现有直连例外不受 AI 策略组切换影响。将“广告拦截”切为 `DIRECT` 只影响通用广告规则，不会解除 `CustomReject.list` 的明确拒绝。

四个原有自定义列表继续与 Shadowrocket 共用。Stash 新增 [`CustomAI.list`](../Clash/CustomAI.list)，整合 MetaCubeX 的三个 AI 列表，并根据官方网络说明补充具体依赖；当前 87 条规则，覆盖范围、共享主机取舍和来源见 [AI 规则说明](ai-rule-sources.md)。其余规则引用 ACL4SSR。Stash 规则集更新间隔为 24 小时；AI 列表由本仓库整理维护，不会自动合并上游更新。

`CustomProxy.list` 中的 `skytigris.cn` 跟随“节点选择”；`CustomDirect.list` 中的 `ytimg.com` 仍直连，不受 YouTube 策略组切换影响。共享 CDN、验证或统计主机可能被多个服务使用，实际分组以规则命中为准。其他流媒体没有单独分类，最终按剩余规则或“漏网之鱼”处理。

详细差异见 [两端配置对照](stash-shadowrocket-differences.md)。
