# 配置校验与设备验收

在仓库根目录执行以下命令。

## Stash

安装 Python 3.10+ 和校验依赖后执行（也可在自己的虚拟环境中执行）：

```text
python -m pip install -r scripts/requirements.txt
python scripts/validate_stash.py
python scripts/validate_stash.py --online
```

离线校验要求主配置只声明无凭据的最简 `TAILSCALE` 节点，并检查 YAML 重复键、策略组引用和环路、业务组不暴露具体订阅节点、地区组排序与筛选、默认选择、DNS 配置、IPv6/STUN 拦截顺序、两端共享规则源是否保留和自定义分流样例；覆盖 AI 核心/上传/登录依赖与匹配边界、公网/局域网 IPv6、直连例外中的 STUN，以及普通 TCP/UDP 不被误拦截的情况。`--online` 额外下载全部公开规则集，并检查 Apple、Microsoft、TikTok、YouTube、Telegram、中国域名及兜底等代表性路由；不会读取或请求私人节点订阅。自定义列表路由以本地版本为准，联网模式也检查已发布的自定义列表 URL 是否可读取。

新增本地列表尚未发布时，可执行 `python scripts/validate_stash.py --online --allow-unpublished-local`；只容许本仓库自定义列表的 404，并输出警告、使用本地内容。发布后必须重新执行默认的 `--online` 校验。

GitHub Actions 在 Windows、Linux、macOS 上执行离线校验，避免上游网络波动阻断每次提交。这个脚本不是 Stash 内核，不能代替客户端导入与运行验证。

## Shadowrocket

Windows PowerShell：

```powershell
./scripts/validate_config.ps1
```

Linux 或 macOS 的 Bash/Zsh：

```bash
sh ./scripts/validate_config.sh
```

两个脚本都使用自身所在位置查找默认配置，因此不要求当前目录必须是仓库根目录；也可以把配置路径作为参数传给 Shell 脚本。Linux 和 macOS 不需要安装 PowerShell。GitHub Actions 会在每次 push 和 pull request 时分别使用两端的原生脚本执行同一项结构校验。

## 设备验收

分别在 Wi-Fi 和蜂窝网络下检查以下项目，修改策略后用新连接验证。

- [ ] 两端配置、规则集与节点订阅更新成功，实际出口符合预期。
- [ ] Shadowrocket 的 Tailscale 流量命中 `TAILSCALE` 且目标可达，单独记录 IPv6 接管情况。
- [ ] 在 Stash 登录 `TAILSCALE` 后，用同一 Tailnet 设备的 IPv4、IPv6 和 MagicDNS 完整域名分别访问已授权服务，确认普通网站仍按原策略分流。脚本不模拟客户端自动路由。
- [ ] Stash 的“节点选择”含可用节点，所选地区组非空。
- [ ] 香港银行、Apple、Microsoft 只显示直连、节点选择和七个地区组。AI 服务、TikTok、YouTube、Telegram、漏网之鱼也不直接显示订阅节点。
- [ ] 各服务命中对应策略组，未匹配流量命中“漏网之鱼”。
- [ ] Stash 拒绝进入规则匹配的 IPv6 目标和识别出的 STUN 连接。排查时可临时移除 `no-track` 查看记录，测试后恢复。
- [ ] 完成 [DNS 与 WebRTC 检测](dns.md#检测步骤)。
