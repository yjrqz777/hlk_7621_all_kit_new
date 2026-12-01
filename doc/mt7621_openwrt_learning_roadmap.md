# MT7621 + OpenWrt 路由与边缘网关详细学习路线（6–8 周实战指南）

本学习路线承接你现有的 **2 年+ MCU 量产基础**、**MT7621 极简 Linux 启动链积累**与 **OpenWrt 编译经验**，按 **“核心原理 → 源码阅读 → 上板实操 → 压测/排障沉淀”** 的闭环拆解四大实战模块与四组高频面试深挖题，帮助你在 **6–8 周**内具备社招网通/智能网关/工业网关岗位的直接竞争力。

## 每天的学习总结为 hexo的blog 
- font-matter 如下，需要补充。
- 每个文章 3-5 分钟可以读完。

```
---
title:
date:
description:
categories:
  - openwrt
top_img: /img/linux.jpg
cover: /img/linux.jpg
tags:
---
```


## 学习节奏与抗遗忘机制

| 阶段 | 周期 | 核心主题 | 阶段产出与里程碑 |
|---|---|---|---|
| 阶段一 | 第 1–2 周 | MT7621 底层移植、DSA 网口与 HWNAT 千兆调优 | 完成 DTS 定制、VLAN 隔离、`iperf3` 三模式压测对比报告 |
| 阶段二 | 第 3–4 周 | OpenWrt 核心四件套（Package + UCI + ubus + procd + LuCI） | 跑通自研 C 守护进程 `gw_daemon`（热重载 + 保活 + Web 控制） |
| 阶段三 | 第 5 周 | 内核收发包路径、Netfilter 策略与抓包排障 | 落地 QoS/VPN 或多 WAN，沉淀 2 份 Wireshark 故障排查案例 |
| 阶段四 | 第 6 周 | MT7621 + MCU 协处理器串口协议、MQTT 与代理 OTA | 跑通网关与下挂 MCU 双向通信及远程分片 OTA 升级闭环 |
| 阶段五 | 第 7–8 周 | 系统裁剪、稳定性排障、简历重构与面试冲刺 | 48h 压测无泄漏记录、GitHub 工程仓库整理与首轮投递 |

**防遗忘执行约定**：每完成一个小节，在个人博客对应笔记开头补充 **3 行 TL;DR（核心结论 + 1 条验证命令 + 1 个踩坑点）**；所有实操配置和代码统一提交到 Git 仓库，面试前只刷自己的 TL;DR 索引和压测图表即可快速唤醒记忆。

---

## 阶段一：底层移植与千兆转发调优（第 1–2 周）

### 1.1 必学知识点
* **MT7621A 硬件与网络拓扑**：理解双核 MIPS1004Kc、内置千兆交换芯片 **MT7530**、RGMII/GMAC 内部连接关系以及硬件加速引擎 **PPE（Packet Processing Engine）** 的基本角色。
* **设备树（DTS / DTSI）机制**：理解 `mt7621.dtsi` 与板级 `.dts` 的继承与节点覆盖、`compatible` 驱动匹配规则、`pinctrl` 引脚复用、GPIO 按键/LED 定义以及 SPI Flash 分区表（`u-boot` / `u-boot-env` / `factory` / `firmware`）。
* **DSA（Distributed Switch Architecture）架构**：理解为什么 OpenWrt 现代版本用 DSA 替代传统 `swconfig`——每个物理交换机端口在 Linux 中直接映射为独立网络接口（如 `wan`、`lan1`–`lan4`），通过 `bridge` 与 `bridge-vlan` 实现硬件级二层转发与 VLAN 隔离。
* **转发加速原理**：区分纯软件 NAT、Software Flow Offloading（内核快速路径跳过完整 Netfilter 钩子）与 Hardware Flow Offloading（MT7621 PPE 硬件表项接管已建立连接的数据流）。

### 1.2 必看源码与配置文件
* 板级设备树：`target/linux/ramips/dts/mt7621_*.dts` 与 `mt7621.dtsi`
* 网络配置文件：`/etc/config/network`、`/etc/config/firewall`、`/etc/config/dhcp`
* 内核驱动目录（通读关键初始化与收发包入口即可）：`drivers/net/dsa/mt7530.c`、`drivers/net/ethernet/mediatek/mtk_eth_soc.c`、`drivers/net/ethernet/mediatek/mtk_ppe.c`

### 1.3 上板实操清单
1. **DTS 定制与验证**
   * 在板级 `.dts` 中确认或新增 1 路可用 UART（如 `uartlite2` / `uartlite3`，供阶段四接 MCU）并检查 `pinctrl` 无冲突。
   * 适配 1 颗 LED 与 1 个物理按键，编译烧录后通过 `/sys/class/leds/` 控制亮灭，并在 `/etc/rc.button/` 下验证按键事件触发。
2. **DSA 网口与 VLAN 隔离**
   * 在 `/etc/config/network` 中配置 `br-lan`（启用 `vlan_filtering`），划分 VLAN 10（主业务网段 `192.168.10.0/24`）与 VLAN 20（隔离设备网段 `192.168.20.0/24`）。
   * 使用 `bridge vlan show`、`ip addr` 与 `ip route` 确认接口状态，并在防火墙中配置 VLAN 20 禁止访问 VLAN 10 但允许访问外网。
3. **千兆转发三模式压测（核心简历数据）**
   * 搭建拓扑：`PC-A (LAN 口) <-> MT7621 (NAT 转发) <-> PC-B (WAN 口，模拟公网跑 iperf3 -s)`。
   * 分别在以下三种配置下执行 `iperf3 -c <WAN_IP> -P 4 -t 30`（单向）与 `--bidir`（双向），同时在路由器端运行 `mpstat -P ALL 1` 和 `top` 记录 CPU `sirq`（软中断）占比：
     * 模式 1：关闭 Flow Offloading（纯软件转发）
     * 模式 2：开启 Software Flow Offloading（`/etc/config/firewall` 中 `option flow_offloading '1'`）
     * 模式 3：开启 Hardware Flow Offloading（`option flow_offloading_hw '1'`）
   * 压测期间执行 `cat /proc/net/nf_conntrack | grep OFFLOAD` 或查看 `nft list ruleset`，确认流表已被硬件接管。

### 1.4 阶段一通关自测
* 能不看笔记画出 MT7621 的 `WAN/LAN 物理口 -> MT7530 -> GMAC -> 内核协议栈` 数据流向图。
* 能用自己的实测数据解释：为什么纯软件千兆打流时 CPU 软中断居高不下，而开启 HWNAT 后 CPU 骤降。

---

## 阶段二：OpenWrt 核心框架开发（第 3–4 周）

### 2.1 必学知识点
* **OpenWrt Package 构建体系**：理解 `package/` 目录结构、`Build/Prepare`、`Build/Compile`、`Package/<name>/install` 宏定义、依赖声明（`DEPENDS:=+libubox +libubus +libuci`）以及单包快速编译命令（`make package/gw_daemon/compile V=s`）。
* **`libubox` 基础库**：掌握事件循环 **`uloop`**（定时器 `uloop_timeout`、文件描述符监听 `uloop_fd`、子进程监听 `uloop_process`）以及 **`blobmsg`**（构建/解析类似 JSON 的二进制 TLV 消息）。
* **UCI（Unified Configuration Interface）**：理解 `/etc/config/*` 统一配置规范，掌握命令行（`uci get/set/commit`）与 C 语言 `libuci` 读写接口。
* **`ubus` 进程间通信**：理解核心守护进程 `ubusd` 如何基于 **Unix Domain Socket** 充当消息总线，掌握对象注册（`ubus_add_object`）、方法回调（RPC）、主动调用（`ubus_invoke`）与事件订阅/发布（`ubus_send_event`）。
* **`procd` 与 `netifd`**：理解 `procd` 作为 PID 1 的职责（进程托管、崩溃 `respawn`、配置变更 `service_triggers` 热重载）；了解 `netifd` 如何统一管理接口状态并在 `ubus` 上暴露 `network.interface.*` 对象。
* **LuCI 轻量前端**：了解新版 OpenWrt LuCI 的客户端 JS View 架构，以及通过 `/usr/share/rpcd/acl.d/` 配置 `rpcd` 权限，让网页直接调用自定义 `ubus` 接口。

### 2.2 上板实操清单
1. **搭建自定义 C Package `gw_daemon`**
   * 在 `package/gw_daemon/` 下编写标准 OpenWrt `Makefile`、`src/main.c`、`files/gw_daemon.config` 与 `files/gw_daemon.init`。
   * 进程主框架采用单线程非阻塞 **`uloop`** 事件循环（嵌入式网关最经典、最稳健的并发模型）。
2. **接入 UCI 配置读取与热重载**
   * 定义配置文件 `/etc/config/gw_daemon`（包含采样周期、串口设备路径、上报开关、日志级别等参数）。
   * 编写 `procd` 脚本，配置 `procd_set_param respawn` 与 `procd_add_reload_trigger "gw_daemon"`。
   * 验证：执行 `kill -9 $(pidof gw_daemon)` 观察自动拉起；执行 `uci set gw_daemon.main.interval='5' && uci commit gw_daemon && reload_config` 验证配置热更新。
3. **注册 `ubus` 接口并联动系统状态**
   * 注册 `gw.status` 对象，提供 `get` 方法，返回 JSON（含系统运行时间、内存占用、WAN 口连接状态——通过内部调用 `netifd` 的 `network.interface.wan` 获取、当前配置参数）。
   * 注册 `gw.control` 对象，提供 `set_led` 或 `reload` 方法，支持通过 `ubus call gw.control ...` 实时控制开发板硬件。
4. **集成 1 个极简 LuCI 页面**
   * 配置 `rpcd` ACL 权限文件，编写 1 个状态展示与参数设置页，在浏览器中完成“读取 `ubus` 实时状态 + 修改保存 UCI 配置”。

### 2.3 阶段二通关自测
* 能画清 `LuCI 浏览器 -> uhttpd/rpcd -> ubusd (Unix Domain Socket) -> gw_daemon` 的完整调用链。
* 能讲清 `uci commit` 后 `reload_config` 如何比对配置哈希并通知 `procd` 触发目标服务的 `reload_service`。

---

## 阶段三：网络策略、内核路径与抓包排障（第 5 周）

### 3.1 必学知识点
* **Linux 内核收发包完整路径（面试必考）**：
  * 收包：网卡触发硬中断 → 关闭中断并调度 `NET_RX_SOFTIRQ` 软中断 → **NAPI** 轮询批量收包构造 `sk_buff` → `netif_receive_skb`。
  * 二/三层处理：经 DSA 剥离开关标签 → 若在网桥下走网桥转发/泛洪，若为三层路由则进入 `ip_rcv` → **Netfilter `PREROUTING`**（连接跟踪 `conntrack`、DNAT）→ 路由表查找（FIB）。
  * 转发与发包：命中转发走 **`FORWARD`**（过滤/防火墙规则）→ **`POSTROUTING`**（SNAT/MASQUERADE）→ 邻居子系统（ARP 封装 MAC 头）→ 队列规则（`qdisc` / QoS）→ 网卡驱动发送。
  * **硬件加速绕行点**：首包走完整内核慢路径并建立 `conntrack` 与 PPE 表项；后续同流数据包直接在硬件交换/PPE 层完成路由与 NAT 改写并转发，绕过内核软中断与 Netfilter。
* **`nftables` 与常见路由业务**：掌握 `table / chain / rule` 基本语法、NAT 规则、`conntrack` 状态匹配、基于 `tc`（HTB/CAKE）或 `nftables` 的终端限速，以及 WireGuard VPN 或 `mwan3` 多 WAN 策略路由。
* **抓包分析方法论**：熟练使用 `tcpdump` 按接口、协议、端口、VLAN 过滤抓包，并导出 `.pcap` 到 Wireshark 分析三次握手、重传（TCP Retransmission）、ICMP 差错报文与 MTU/MSS 协商。

### 3.2 上板实操清单
1. **落地 1–2 个实用网络特性**
   * 实现基于指定 MAC/IP 的终端上下行限速（QoS），用 `iperf3` 验证限速前后带宽变化。
   * 搭建 **WireGuard VPN** 组网（或配置双 WAN 故障切换 `mwan3`），验证主链路断开后的自动切换或跨网段加密互通。
2. **主动复现并排查 2 个经典故障（留存 Wireshark 截图与笔记）**
   * **故障 1：MTU 分片丢包 / 黑洞问题**：在隧道或调小 WAN 口 MTU（如 `1400`）场景下，关闭 `mtu_fix`（TCP MSS Clamping），复现小包 `ping` 通但大包/网页加载卡死的现象；用 `tcpdump` 抓到 `ICMP Fragmentation Needed` 或持续 TCP 重传，再开启 `mtu_fix` 验证恢复。
   * **故障 2：VLAN Tag 错位或 NAT 环回（Hairpin NAT）失败**：故意配置一端带 Tag 一端不带 Tag，或从内网访问公网端口映射地址失败，用 `tcpdump` 在 `lan` / `br-lan` / `wan` 三个接口分层抓包定位丢包节点并修复。

### 3.3 阶段三通关自测
* 面试官问“内网一台设备 `ping` 得通外网 IP 但打不开网页”，你能按 `DNS -> TCP 握手 -> MTU/MSS -> 防火墙/NAT` 分层给出具体的 `tcpdump` 排查命令。

---

## 阶段四：差异化杀手锏——MT7621 + MCU 协处理器联动（第 6 周）

### 4.1 必学知识点
* **Linux 串口编程与事件驱动整合**：掌握 `termios` 配置（原始模式 Raw Mode、波特率、关闭回显与规范模式）、设置 `O_NONBLOCK`，并将串口 `fd` 注册进阶段二已有的 `uloop_fd` 中，做到单进程无锁处理 `ubus` + 串口 + 定时器。
* **工业级二进制串口协议设计**：理解流式字节的粘包/拆包问题，采用环形缓冲区（Ring Buffer）+ 有限状态机解析：`帧头(0xAA 0x55) + 版本/命令字 + 序列号 SEQ + 长度 LEN + 载荷 PAYLOAD + CRC16`，并实现 ACK 确认、超时重传与周期心跳检测。
* **MQTT 通信与断网容错**：在 OpenWrt 上集成 `libmosquitto`，掌握 TLS 加密连接、遗嘱消息（LWT，设备离线自动告警）、断网自动重连与主题（Topic）设计。
* **网关代理 MCU 远程 OTA 架构**：掌握“云端下发固件 URL 与 SHA256 → 网关下载并校验完整性 → 通知 MCU 进入 Bootloader → 串口按 256/512 字节分片下发并逐片 ACK → 整包校验后跳转新固件（失败回滚）”的全流程。

### 4.2 上板实操清单
1. **硬件接线与基础通信**：将手头熟悉的 MCU（如 STM32）通过 UART（注意 3.3V TTL 电平与共地）接到 MT7621 的闲置串口，验证双向收发无乱码。
2. **协议栈与 `ubus` 打通**：在 `gw_daemon` 中实现串口状态机解析，MCU 定时上报模拟传感器/运行状态；执行 `ubus call gw.status get` 可直接看到下挂 MCU 的在线状态、固件版本与实时数据；支持通过 `ubus` 下发控制指令点亮 MCU 板载 LED。
3. **接入 MQTT 与代理 OTA 闭环**：在局域网 PC 启动 `mosquitto` Broker，实现云端订阅网关状态并下发 OTA 升级指令；演示一次完整的 MCU 固件版本升级，并刻意拔掉一次串口线验证超时重传与异常保护不导致网关守护进程崩溃。

### 4.3 阶段四通关自测
* 能从“系统架构师”视角讲清：为什么网关侧和 MCU 侧要这样划分职责（Linux 负责复杂网络/TLS/断点下载，MCU 负责强实时/低功耗采集与执行）。

---

## 阶段五：系统裁剪、稳定性排查与面试冲刺（第 7–8 周）

### 5.1 系统裁剪与稳定性工程实践
1. **固件体积与内存裁剪**
   * 通过 `make menuconfig` 与 `make kernel_menuconfig` 裁剪不需要的内核模块、调试符号与文件系统，对比裁剪前后的镜像大小（`.bin`）、Flash 剩余空间（`df -h`）与开机可用内存（`free -m`）。
2. **48 小时稳定性与泄漏排查**
   * 编写脚本循环高频调用 `ubus` 接口并保持串口持续通信，运行 48 小时。
   * 定时记录 `gw_daemon` 的 `/proc/<pid>/status`（关注 `VmRSS`、`VmSize`）和 `ls /proc/<pid>/fd | wc -l`，确认无内存泄漏与文件描述符（FD）泄漏；学习在 x86 宿主机用 `valgrind` 或 `-fsanitize=address` 提前扫清 C 代码越界与泄漏问题。
3. **内核崩溃（Oops / Panic）基础定位**
   * 了解如何在 `menuconfig` 开启调试符号，掌握拿到 `dmesg` 中的 `epc` / `ra` 地址后，使用交叉工具链的 `mipsel-openwrt-linux-addr2line` 或 `objdump -d` 反向定位到具体 C 代码行号的方法。

### 5.2 面试前必须吃透的 4 组高频深挖题

| 高频题组 | 核心追问点 | 答题必须覆盖的关键点 |
|---|---|---|
| **1. OpenWrt 四件套底层机制** | `ubus` 底层是什么？改完 UCI 怎么触发热重载？`netifd` 干什么？ | `ubusd` 基于 Unix Domain Socket；`uci commit` + `reload_config` 对比配置摘要后通知 `procd` 触发 `service_triggers`；`netifd` 维护接口/设备状态机并通过 `ubus` 与 `hotplug` 对外联动 |
| **2. 内核数据包完整路径** | 包从 LAN 进 WAN 出经过哪些模块？HWNAT 绕过了什么？ | 网卡中断 → NAPI → DSA/网桥 → Netfilter 5 Hook（`PREROUTING` / `FORWARD` / `POSTROUTING`）→ 路由表 → `conntrack` & SNAT → `qdisc` 发包；HWNAT 首包建表，后续包由 MT7621 PPE 硬件直接转发，绕过软中断与 Netfilter |
| **3. 系统裁剪与稳定性排查** | Flash/RAM 紧张怎么裁？进程 OOM、内存泄漏、内核 Oops 怎么查？ | 裁剪无用 `kmod`/LuCI 组件/日志缓存、选合适压缩算法（SquashFS + XZ）；用 `/proc/<pid>/status`、`/proc/<pid>/fd`、`dmesg`（OOM Killer 日志）、`valgrind`/ASan 及 `addr2line` 定位根因 |
| **4. 个人项目与 MCU 迁移优势** | 为什么从单片机转网通？自学项目如何保证工程质量？ | 强调从裸机/RTOS 升级到 Linux 网络系统的长期规划；用实测压测数据、48h 稳定记录、抓包案例以及“Linux 网关 + MCU 协处理器 OTA”的真实闭环证明工程能力 |

<!-- ### 5.3 投递与复盘节奏
* **第 4 周末（阶段二跑通后）**：即可更新简历并整理 GitHub 仓库（把 MT7621 网关项目与《MT7621 极简 Linux 系列》置顶），面向深圳/珠三角的**网通品牌厂、智能家居中控网关厂、工业物联网网关厂**开启首轮试水投递。
* **第 5–8 周（边面边补）**：每面完一家记录面试官追问最深的 2–3 个问题，直接反推阶段三至阶段五的实验重点，并同步补充到个人博客的排障/总结笔记中。 -->
