# 📺 IPTV Proxy

**IPTV 代理 + Web 管理面板 · 一键部署**

[English](README.en.md) | **简体中文**

代理 / 重定向 / 改写 / DASH 四种转发模式 | EPG 节目单 · 台标 · 回看 · 定时录制 | Token 鉴权 + IP 封禁

![arch](https://img.shields.io/badge/arch-amd64%20%7C%20arm64%20%7C%20armv7-blue)
![service](https://img.shields.io/badge/service-systemd%20%7C%20OpenRC%20%7C%20procd-green)
![panel](https://img.shields.io/badge/panel-Web%20UI-orange)

---

## 🚀 安装

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/YanG-1989/rust/main/IPTV%20Proxy/iptv-proxy.sh)



打开管理菜单，选 1 安装。装的时候会问三个问题，全部回车走默认值也行：

问题	默认
面板端口	19899
面板账号	admin
面板密码	admin
自动识别 CPU 架构（amd64 / arm64 / armv7），装到 /opt/iptv-proxy，按系统自动选择服务托管方式并开机自启：

系统	服务托管
Debian / Ubuntu / CentOS 等	systemd
Alpine	OpenRC
OpenWrt / iStoreOS	procd（/etc/init.d/ 脚本）
装完二进制不会覆盖已有的 config.toml，所以更新版本直接再跑一次选 1，频道和设置都不会丢。

路由器 / 软路由（iStoreOS / OpenWrt）
脚本会自动识别 /etc/rc.common，走 procd 托管，写入 /etc/init.d/iptv-proxy 并 enable，重启后自启。

面板监听 [::] 双栈，记得在 iStoreOS 的「网络 → 防火墙」里放行对应 TCP 端口。

二进制与配置在 /opt/iptv-proxy/，程序自身写的日志在 /opt/iptv-proxy/iptv-proxy.log（菜单 7 或 iptv-proxy log 直接看）。

若系统既无 systemd / OpenRC 也无 procd，脚本会提示跳过后台托管，可手动前台运行：
cd /opt/iptv-proxy && ./iptv-proxy config.toml

🎛️ 面板
地址 http://服务器IP:19899/panel，账号 admin / admin（请尽快改）。

频道、分组、EPG、缓存、安全管控全在面板里配；订阅地址在「分组管理」页生成。

面板端口默认监听 [::] 双栈。记得在防火墙 / 云安全组放行对应 TCP 端口。

🧰 常用命令
装好后脚本已软链到 PATH，可全局使用 iptv-proxy。

命令	作用
iptv-proxy	打开管理菜单
iptv-proxy update	更新二进制到最新版（保留配置）
iptv-proxy reinstall	重装（先备份配置再清空重来）
iptv-proxy port <N>	改面板端口
iptv-proxy pass <密码> [账号]	改面板密码 / 账号（忘密码也能改，不用进面板）
iptv-proxy restart	重启服务
iptv-proxy log	看运行日志
iptv-proxy url	打印面板地址
iptv-proxy uninstall	卸载
改端口和改密码都是直接改 config.toml 并重启服务，改完旧登录会话失效，需要重新登录。

📂 文件位置
text
/opt/iptv-proxy/
├── iptv-proxy          二进制
├── config.toml         配置（面板里改的东西都存这）
├── iptv-proxy.log      运行日志
└── cache/              切片缓存、台标、EPG 数据
卸载时会问要不要一起删 /opt/iptv-proxy，选 N 就只停服务、保留数据，重装即恢复。

ℹ️ 说明
ffmpeg 可选：只有面板「视频素材」的 MP4 → HLS 转码用得上，不装不影响正常代理。

面板密码在配置里存的是 SHA-256，明文不落盘。

想换下载源：IPTV_URL=https://你的地址/iptv-proxy-linux-{arch} bash <(curl -fsSL ...)

ELF 校验不依赖 file 命令，hexdump（-e / -C）与 od（-tx1 / -tx）双回退，BusyBox 环境也可用。

为什么 iStoreOS 上原来装完不自启？ 老版本脚本只识别 systemd / OpenRC；v1.1.1 起新增了 procd 分支，iStoreOS / OpenWrt 也能正常托管并开机自启。

📝 更新日志
v1.1.1
新增 OpenWrt / iStoreOS 的 procd 服务支持：写入 /etc/init.d/iptv-proxy（#!/bin/sh /etc/rc.common + USE_PROCD=1），procd 跟踪进程、崩溃自动重启、配置变化自动重载、enable 开机自启。

增强 ELF 校验的 BusyBox 兼容性：hexdump -e 不可用时回退到 hexdump -C；od -tx1 不可用时回退到 od -tx。

cmd_status / cmd_log / cmd_uninstall 增加 procd 分支，行为与 systemd / OpenRC 一致。

install_cli 提前确保 /usr/local/bin 存在。

v1.1.0
初始公开版本：自动识别 amd64 / arm64 / armv7，systemd / OpenRC 托管，一键安装、更新、改端口、改密码、卸载。

最近更新见 CHANGELOG.md。

text

### 改动要点

| 位置 | 改动 |
| --- | --- |
| 顶部徽章 | `systemd \| OpenRC` → `systemd \| OpenRC \| procd` |
| 安装段 | 把「systemd（Alpine 用 OpenRC）」这句话换成一张**系统 → 服务托管**对照表，并新增 **路由器 / 软路由（iStoreOS / OpenWrt）** 小节 |
| 说明段 | 补充 ELF 校验的 BusyBox 兼容性，以及「为什么 iStoreOS 原来装完不自启」的解释 |
| 更新日志 | 把原来看起来像占位的内容，换成 v1.1.0 / v1.1.1 两条真实的变更记录 |

> ⚠️ 顺带提醒：你 fork 之后 README 里的安装 URL 还在指 `YanG-1989/rust`，记得一起改成 `1dok/rust`，否则用户跑到的还是上游那个不带 procd 的旧脚本。装完后 `/opt/iptv-proxy/iptv-proxy.sh` 里写入的 `SELF_URL` 也要跟你 fork 保持一致（脚本 v1.1.1 已默认指向 `1dok/rust`）。
