# Rulebox

Shadowrocket（小火箭）与 Stash 分流配置，支持国内直连、广告拦截和加密 DNS。**两份主配置都不含机场节点或登录凭据。**

[快速使用](#快速使用) · [分流对比](#分流对比) · [自定义规则集](#自定义规则集) · [连接检测](#连接检测) · [维护与文档](#维护与文档)

## 快速使用

### Shadowrocket

```text
https://raw.githubusercontent.com/obitoquilt/rulebox/refs/heads/main/shadowrocket-rules/nodnsleak.ini
```

在「配置」中点右上角 `+`，粘贴地址并下载，选中该配置。回到首页选择自己的代理节点并连接。

访问 Tailscale 网络前，请确认已有名为 `TAILSCALE` 的节点或策略，否则对应网段没有可用的出站目标。

[查看配置文件](shadowrocket-rules/nodnsleak.ini) · [备用下载地址](https://obitoquilt.github.io/rulebox/shadowrocket-rules/nodnsleak.ini)

### Stash

```text
https://raw.githubusercontent.com/obitoquilt/rulebox/refs/heads/main/stash-rules/config.yaml
```

1. 用上面的地址导入主配置。复制 [覆写模板](stash-rules/subscription.stoverride.example)，另存为 `subscription.local.stoverride`。
2. 将模板中的 `url` 换成自己的 Stash/Clash YAML 节点订阅地址，保留名称 `Airport`。仅在本地保存，勿提交或分享。
3. 导入并启用覆写，更新订阅和规则集。在「节点选择」中选中可用节点或非空地区组，再开启代理。

**可选：连接 Tailscale**。在 Stash 5.1.1 的代理列表中打开 `TAILSCALE` 节点菜单 → Tailscale → 开始认证，按提示登录。节点运行后，Stash 自动路由同一 Tailnet 内的设备 IP 和 MagicDNS 域名。无需填写密钥或修改机场覆写。[查看使用说明](docs/stash.md#tailscale)

**订阅为空或地区组没有节点时，流量可能直连。** 更新订阅后请重新检查所选节点和地区组。

[查看配置文件](stash-rules/config.yaml) · [订阅格式与策略组说明](docs/stash.md)

## 分流对比

下表列出默认行为。规则按顺序首次命中生效，具体例外见 [分流优先级](docs/routing.md)。

| 流量 | Shadowrocket | Stash |
| --- | --- | --- |
| 局域网、中国域名与中国 IP | 直连 | 直连 |
| 香港银行、Apple、Microsoft | 直连 | 各自默认直连，可切换 |
| AI 服务、TikTok、YouTube、Telegram | 按通用规则匹配 | 各自默认跟随「节点选择」，可切换 |
| Tailscale | 交给 `TAILSCALE` | 内置 `TAILSCALE` 节点自动路由 |
| 通用广告 | 拒绝 | 默认拒绝，可切换为直连 |
| 其他流量 | 当前代理节点 | 「漏网之鱼」默认跟随「节点选择」 |

Stash 的服务策略可选直连、节点选择或地区组。香港、台湾、日本、新加坡、美国、英国、德国七个地区组按延迟自动选节点。

## 自定义规则集

修改分流时，先确认规则集的适用客户端。两端共用的列表更新后会影响两端。

| 规则文件 | 用途 | 适用客户端 |
| --- | --- | --- |
| [CustomDirect.list](Clash/CustomDirect.list) | 直连 | 两端 |
| [CustomProxy.list](Clash/CustomProxy.list) | 代理，Stash 跟随「节点选择」 | 两端 |
| [CustomReject.list](Clash/CustomReject.list) | 拒绝，独立于通用广告开关 | 两端 |
| [HKBank.list](Clash/HKBank.list) | 香港银行 | 两端 |
| [Tailscale.list](Clash/Tailscale.list) | Tailscale 网段 | Shadowrocket |
| [CustomAI.list](Clash/CustomAI.list) | AI 服务及共享依赖（含 hCaptcha） | Stash |

## 连接检测

分别在 Wi-Fi 和蜂窝网络下对比启用前后的 [公网 IP](https://ippure.com/)、[DNS 出口](https://ippure.com/DNS-Leak-Detect.html) 和 [WebRTC 地址](https://ippure.com/Browser-WebRTC-Leak-Detect.html)。

两端使用阿里 DNS 和 DNSPod 的 DoH，关闭系统 DNS 回退。两者都不可用时，域名解析可能失败。Stash 的 DoH 直连，DNS 出口可能与代理出口不同。WebRTC 仅显示局域网地址或 STUN 超时，均不足以判断真实公网 IP 是否暴露。详见 [检测步骤与结果解读](docs/dns.md#检测步骤)。

## 维护与文档

修改后按 [校验命令与设备验收清单](docs/validation.md) 检查。两端引用 ACL4SSR 的 `master` 分支，上游更新也可能改变分流结果。

- [Stash 与 Shadowrocket 配置对照](docs/stash-shadowrocket-differences.md)
- [AI 规则来源与覆盖范围](docs/ai-rule-sources.md)
- [DNS、IPv6、STUN 与重写](docs/dns.md)

## 许可证

Rulebox 的原创配置、规则、脚本和文档采用 [GNU GPL 第 3 版](LICENSE)（`GPL-3.0-only`），仅限第 3 版。第三方内容保留各自的版权和许可条款。

- [CustomAI.list](Clash/CustomAI.list) 同样采用 `GPL-3.0-only`，随附 [许可证副本](Clash/LICENSE.CustomAI)。来源与修改记录见 [AI 规则说明](docs/ai-rule-sources.md)。
- [HKBank.list](Clash/HKBank.list) 参考 [Bwy999/Surge](https://github.com/Bwy999/Surge#license)，上游声明采用 MIT 许可。
- [Shadowrocket 配置](shadowrocket-rules/nodnsleak.ini) 参考了 [nodnsleak-pk.ini](https://cf.buliang0.cf/shadowrocket-rules/nodnsleak-pk.ini)。原文件未注明许可证，本仓库的 GPL 授权不涵盖其中的第三方内容。
