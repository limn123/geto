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
常用节点（可以都装，互不影响）
  1) VLESS + TCP + Reality + Vision   最通用，Hysteria2 连不上时换它
  3) Hysteria2（UDP）                 平时主用，晚高峰更稳
  5) SOCKS5 明文 + 账号密码           给指纹浏览器用，不加密

其他节点（一般不用装）
  2) VLESS + XHTTP + Reality          1 号连不好时可以试试
  4) Shadowsocks 2022                 简单轻量，伪装不如 Reality
  6) VMess + WS                       老协议，容易被封

中转
  7) 添加中转      流量先到这台，再转到另一台

管理
  8) 查看节点      看链接、二维码、Clash 配置
  9) 卸载          删一个节点，或全部删掉

安全
 10) 安全更新      修漏洞、开自动重启，装完选一次
 11) 端口加固      SOCKS5 只能经加密节点使用，外面连不上
 12) 撤销加固      指纹浏览器要直连 SOCKS5 时选

  0) 退出          下次输入 geto 再打开
```

**一般用法**：依次选 `1` → `3` → `10` → `0`（每步出现提问直接回车）。
`1` 走 TCP，`3` 走 UDP，两个都装，一个不好用就换另一个。晚高峰丢包多时 `3` 往往更稳，但有的地区运营商会限速 UDP；装了它记得在云服务器安全组放行对应的 **UDP** 端口。

**SOCKS5 只经加密节点使用**：选 `1` → `3`（可选）→ `5` → `10` → `11` → `0`。客户端先连 Reality 或 Hysteria2，再经它连 SOCKS5，外面连不上 SOCKS5 端口。

**给指纹浏览器直连 SOCKS5 的服务器**：选 `1` → `5` → `10` → `0`，**不要**选 11。

## 相对上游的改动

| 改动 | 说明 |
|---|---|
| 菜单 10「安全更新」 | 关闭内核 MPTCP（2026-10 曝出 Linux 内核 IPv4 MPTCP 远程提权漏洞，Go 程序默认开 MPTCP），写入 `/etc/sysctl.d/99-np-no-mptcp.conf` 重启后保持；Xray 低于 v26.10.31（官方紧急安全修复版）就升级到最新版，升级前备份，配置检查不过或起不来自动回滚，连不上 GitHub 不改动；检查系统待装更新并提示（不自动升级系统）。 |
| 菜单 11「端口加固」 | 自动找出明文 SOCKS5 端口和 http 明文订阅端口，改成只允许服务器本机访问（raw 表 PREROUTING，TCP+UDP，IPv4+IPv6）；外部连不上，经 Reality 进来再连 SOCKS5 不受影响；登记开机任务，重启后自动恢复；可重复运行。 |
| 菜单 12「撤销加固」 | 删除上面的规则、开机任务和脚本。 |
| Clash 配置补 `support-x25519mlkem768: true` | 新版 Xray 的 Reality 需要 X25519MLKEM768，mihomo / Clash Verge 不加这项会一直 `REALITY authentication failed`。所有生成 Clash 配置的地方（安装输出、订阅文件、中转）都已补上。 |
| Hysteria2 输出证书指纹 | 安装 Hysteria2 时计算自签证书的 SHA-256（hex）写入节点元数据，安装完成输出和菜单 8 都会显示「证书指纹（SHA-256，v2rayN 固定证书用）」。旧版元数据没有该字段时，会从 `/etc/hysteria` 的 yaml 读取证书路径现场重算。新版 Xray 已移除 `allowInsecure`，v2rayN 请填这个指纹到「固定证书 → 证书指纹（SHA-256）」，并保持「跳过证书验证」为 Off。 |
| Hysteria2 分享链接带证书指纹 | `hysteria2://` 链接追加 `pinSHA256=<指纹>`（Hysteria 官方链接格式）。支持的客户端导入后按指纹校验自签证书，不再需要跳过证书验证；不认识这个参数的客户端会忽略它，原有的 `insecure=1` 保留。旧节点同样从证书现场重算。 |
| 修复 BBR 队列规则键名 | 原脚本把 `net.core.default_qdisc` 写成 `net.core.default.qdisc`，该行不会生效；现已改正，让 BBR 配套的 `fq` 真正落地。 |
| 网络调优时顺带关闭 MPTCP | 装任意节点时自动执行。 |
| 已装的 Xray 太旧时自动升级 | 装新节点时如果发现已有 Xray 低于 v26.10.31，会先安全升级（带回滚）。 |
| 自身下载地址 | 服务器上的 `geto` 命令从本仓库获取。 |
| 重跑安装命令会更新 `geto` | 上游装过一次后就不再更新服务器上保存的 `geto`；现在重跑一键命令时，保存的版本比较旧就换成新版，下载失败则保留旧版并在菜单上提示。 |
| GitHub 报 503 时自动换线路 | 下载脚本自身和 Xray 官方安装脚本时，依次试 raw.githubusercontent.com、GitHub API、jsDelivr。上游只走 raw，遇到 503 就装不上 Xray。 |
| Hysteria2 崩溃后自动重启 | 官方服务文件没有这项设置，崩溃后会一直停着；现在 3 秒后自动拉起。 |
| 服务器重启后端口仍然放行 | 脚本加的 iptables 放行规则重启会丢；现在开机 15 秒后按已装节点自动补上（每次开机只补一次）。 |
| 限制 Xray 日志大小 | 每小时检查一次，单个日志超过 20MB 就只留最后 5MB，不用重启 Xray。 |
| 已装的服务器怎么用上这三项 | 更新 `geto` 后选一次菜单 10，不用重装节点。 |
| 版本号 | `1.8.16-np6` |

上游原有功能全部保留；修复了 Hysteria2 证书指纹和 fq 键名两处上游遗漏。
