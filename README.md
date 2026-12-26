# geto（limn123 版）

Fork 自 [xiajin88/geto](https://github.com/xiajin88/geto)（NodeProtocol v1.8.16）。原有功能全部保留，只做增补。

## 一键运行（root）

```bash
bash <(curl -fsL https://raw.githubusercontent.com/limn123/geto/main/install.sh || curl -fsSL https://cdn.jsdelivr.net/gh/limn123/geto@main/install.sh)
```

前一个地址报 503 时自动改用后一个（jsDelivr）。503 是 GitHub 的 CDN 节点繁忙（`Backend.max_conn reached`），不是脚本的问题。

装好后关掉 SSH 再登录，输入 `geto` 可再次调出菜单。

## 菜单

```
安装（可共存，一次装一种）
  1) VLESS + TCP + Reality + Vision     直连（最推荐）
  2) VLESS + XHTTP + Reality            直连（新传输）
  3) Hysteria2                          UDP 加速
  4) Shadowsocks 2022                   轻量
  5) SOCKS5 明文 + 账号密码             指纹浏览器
  6) VMess + WS                         直连（抗墙弱）
中转
  7) 添加中转（粘贴节点链接）
管理
  8) 查看配置 / 重新输出链接、二维码、Clash
  9) 卸载
安全（本版新增）
 10) 安全更新：关闭 MPTCP / 升级 Xray / 检查系统更新
 11) 端口加固：SOCKS5 和订阅端口只允许本机访问（给 AegisRoute 用）
 12) 撤销端口加固（SOCKS5 要给指纹浏览器直连时）
  0) 退出
```

**给 AegisRoute 用的服务器**：依次选 `1` → `3`（可选）→ `5` → `10` → `11` → `0`（每步出现提问直接回车）。
`3` Hysteria2 是备用前置：AegisRoute 默认用 Reality（TCP），Reality 断了自动换到 Hysteria2（UDP）。移动 / 电信晚高峰丢包多时它有时更稳，但有的地区运营商会限速 UDP；装了它记得在云服务器安全组放行对应的 **UDP** 端口。AegisRoute 2.1.6 起第一次打开有新手引导，会带着你走一遍。
**给指纹浏览器直连 SOCKS5 的服务器**：选 `1` → `5` → `10` → `0`，**不要**选 11。

## 相对上游的改动

| 改动 | 说明 |
|---|---|
| 菜单 10「安全更新」 | 关闭内核 MPTCP（2026-10 曝出 Linux 内核 IPv4 MPTCP 远程提权漏洞，Go 程序默认开 MPTCP），写入 `/etc/sysctl.d/99-np-no-mptcp.conf` 重启后保持；Xray 低于 v26.10.31（官方紧急安全修复版）就升级到最新版，升级前备份，配置检查不过或起不来自动回滚，连不上 GitHub 不改动；检查系统待装更新并提示（不自动升级系统）。 |
| 菜单 11「端口加固」 | 自动找出明文 SOCKS5 端口和 http 明文订阅端口，改成只允许服务器本机访问（raw 表 PREROUTING，TCP+UDP，IPv4+IPv6）；外部连不上，经 Reality 进来再连 SOCKS5 不受影响；登记开机任务，重启后自动恢复；可重复运行。 |
| 菜单 12「撤销端口加固」 | 删除上面的规则、开机任务和脚本。 |
| Clash 配置补 `support-x25519mlkem768: true` | 新版 Xray 的 Reality 需要 X25519MLKEM768，mihomo / Clash Verge 不加这项会一直 `REALITY authentication failed`。所有生成 Clash 配置的地方（安装输出、订阅文件、中转）都已补上。 |
| Hysteria2 输出证书指纹 | 安装 Hysteria2 时计算自签证书的 SHA-256（hex）写入节点元数据，安装完成输出和菜单 8 都会显示「证书指纹（SHA-256，v2rayN 固定证书用）」。旧版元数据没有该字段时，会从 `/etc/hysteria` 的 yaml 读取证书路径现场重算。新版 Xray 已移除 `allowInsecure`，v2rayN 请填这个指纹到「固定证书 → 证书指纹（SHA-256）」，并保持「跳过证书验证」为 Off。 |
| Hysteria2 分享链接带证书指纹 | `hysteria2://` 链接追加 `pinSHA256=<指纹>`（Hysteria 官方链接格式）。AegisRoute 等支持的客户端导入后按指纹校验自签证书，不再需要跳过证书验证；不认识这个参数的客户端会忽略它，原有的 `insecure=1` 保留。旧节点同样从证书现场重算。 |
| 修复 BBR 队列规则键名 | 原脚本把 `net.core.default_qdisc` 写成 `net.core.default.qdisc`，该行不会生效；现已改正，让 BBR 配套的 `fq` 真正落地。 |
| 网络调优时顺带关闭 MPTCP | 装任意节点时自动执行。 |
| 已装的 Xray 太旧时自动升级 | 装新节点时如果发现已有 Xray 低于 v26.10.31，会先安全升级（带回滚）。 |
| 自身下载地址 | 服务器上的 `geto` 命令从本仓库获取。 |
| 重跑安装命令会更新 `geto` | 上游装过一次后就不再更新服务器上保存的 `geto`；现在重跑一键命令时，保存的版本比较旧就换成新版，下载失败则保留旧版并在菜单上提示。 |
| GitHub 报 503 时自动换线路 | 下载脚本自身和 Xray 官方安装脚本时，依次试 raw.githubusercontent.com、GitHub API、jsDelivr。上游只走 raw，遇到 503 就装不上 Xray。 |
| 版本号 | `1.8.16-np5` |

上游原有功能全部保留；修复了 Hysteria2 证书指纹和 fq 键名两处上游遗漏。
