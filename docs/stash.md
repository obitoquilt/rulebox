# Stash 节点订阅与策略组

先按 [快速使用](../README.md#快速使用) 导入主配置和私有覆写。

## Tailscale

主配置内置独立的 `TAILSCALE` 节点。它不加入「节点选择」、地区测速组或服务策略组。普通互联网流量仍按原有规则分流。

首次使用时，在 Stash 代理列表打开 `TAILSCALE` 节点菜单，进入 Tailscale 页面并开始认证。完成授权后返回 Stash，确认节点已连接。无需将 `auth-key` 写入仓库。

Stash iOS 3.6+ 支持自动路由。节点运行后，当前 Tailnet 的 MagicDNS 后缀和各设备的 Tailscale IPv4、IPv6 地址优先于 `rules` 匹配。无需导入小火箭的 `Tailscale.list`，也无需改动公共 DNS 或删除 IPv6 拦截规则。验证时可分别用设备 IP 和完整域名（如 `nas.example.ts.net`）访问已有权限的服务。

参考 [Stash 内置 Tailscale](https://stash.wiki/features/nat-traversal) 和 [节点参数与认证流程](https://stash.wiki/proxy-protocols/proxy-types#tailscale)。

## 订阅格式

覆写只添加 `proxy-providers`，不会导入服务商的规则、DNS 或策略组。订阅响应必须是包含非空 `proxies` 列表的 Stash/Clash YAML，不能直接填 Base64 节点链接订阅。

覆写显示名称 `name` 可自定义。若旧覆写使用 `private-subscription`，请将 provider 键改为 `Airport`。添加其他 provider 时，需同步加入“节点选择”和七个地区组的 `use` 列表。

真实订阅只保存在设备本地；仓库已忽略 `stash-rules/*.local.stoverride`。公开主配置更新不会包含或更新你的私人订阅地址。不要把私人覆写改成其他名称后提交到仓库，也不要在日志或截图中公开完整订阅 URL。

## 策略组

| 策略组 | 默认选择 | 可选项 |
| --- | --- | --- |
| 节点选择 | 首次手动选择可用节点 | Airport 订阅节点、已有节点的地区组 |
| Apple、Microsoft | `DIRECT` | 节点选择、有效地区组 |
| AI 服务、TikTok | 节点选择 | 有效地区组、`DIRECT` |
| YouTube、Telegram、漏网之鱼 | 节点选择 | 有效地区组、`DIRECT` |
| 香港银行 | `DIRECT` | 节点选择、有效地区组 |
| 广告拦截 | `REJECT` | `DIRECT` |

配置固定保留香港、台湾、日本、新加坡、美国、英国、德国七个地区组，按此顺序放在“漏网之鱼”之后。每个地区组从 Airport 中筛选相应节点，地区内按延迟自动选择，每 600 秒检查，闲置时跳过测试。

只有“节点选择”和地区组通过 `use: [Airport]` 引用订阅节点。业务策略组不直接引用 Airport，避免显示机场的具体节点；它们通过 `proxies` 明确列出节点选择、有效地区组和 `DIRECT`。广告拦截仅提供 `REJECT` / `DIRECT`。地区组通过 `filter` 按常见中英文名称、旗帜和国家代码筛选节点；特殊命名需要调整筛选表达式。节点名称和延迟不能证明实际出口地区或服务可用性，需实际验证。

用户在 Stash 3.4.1 上反馈：启用 `include-all: true` 的服务组只有订阅节点，显式的 `DIRECT`、节点选择及地区组引用均未显示。当前改用官方样例的 `use` + `proxies` 结构，避免依赖二者的合并行为；是否恢复显示需在该设备更新后确认。

服务选择“节点选择”时，会跟随其当前选择。选择地区组时，会使用该地区组自动选出的节点，出口可能随测速结果变化；多个服务引用同一个地区组时会共用其选择。更新到此版本后，重新检查各服务的选择与地区组是否包含节点。

参考：[Stash 策略组](https://stash.wiki/proxy-protocols/proxy-groups)、[覆写配置](https://stash.wiki/configuration/override)、[规则集合](https://stash.wiki/rules/rule-set)、[远程代理集](https://stash.wiki/proxy-protocols/proxy-providers)、[DNS](https://stash.wiki/features/dns-server)、[IPv6](https://stash.wiki/faq/ipv6-compatible)、[HTTP 重写](https://stash.wiki/http-engine/rewrite)。
