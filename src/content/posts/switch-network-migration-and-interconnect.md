---
title: "S6220 交换机网段迁移与专网互联排错：VLAN、静态路由、errdisable、双网卡"
description: "S6220 三层交换机网段割接与运营商专网互联记录：VLAN 30 互联、/30 地址、静态路由、端口 errdisable 恢复、Ubuntu netplan 双网卡不配网关、traceroute 路径验证。"
pubDatetime: 2026-12-03T14:52:00+08:00
tags:
  - "S6220"
  - "交换机"
  - "网络迁移"
  - "专网互联"
  - "静态路由"
  - "errdisable"
  - "双网卡"
  - "排障"
---

> 最近因为业务对接需求，需要把现场内网从原来的 10 网段整体迁移到新的内网网段，同时还要和运营商的 5G 专网做互联，打通到现场终端的路由。整个过程是第一次独立配交换机，踩了几个坑，特此记录，方便以后查阅。
>
> 设备型号：INOP S6220-24S4X-S 交换机，软件版本 10.001.020。

---

## 0. 一页速查

| 现象 | 先查什么 | 怎么处理 |
| --- | --- | --- |
| 光口 `errdisable (link-flap)`、互联口 DOWN | `show interface status`、`show ip interface vlan 30` | 接口下 `shutdown` → `no shutdown` |
| 老交换机建不出 VLAN 三层口 | `show vlan brief` | 先进 `vlan database` 建 VLAN，再配 `interface vlan` |
| 终端网段不通，但默认路由正常 | `show ip route`、`ip route get <目标IP>` | 检查静态路由下一跳是否指向互联对端 |
| 双网卡服务器流量走错出口 | `ip route show`、`ip route get <目标IP>` | 第二张网卡只配地址，**绝不配网关** |
| 改完网关后间歇性不通 | `ip neigh show`、`ip route show` | `ip neigh flush all` 或重启网络栈刷新 ARP / 路由 |
| 割接后忘记保存 | `show running-config` | `write memory`，否则重启丢失 |

网络拓扑（地址为示例）：

```mermaid
flowchart LR
    SERVER["业务服务器<br/>ens3f0: 198.51.100.10<br/>ens3f1: 192.168.10.100"]
    SW["S6220 三层交换机<br/>vlan10: 198.51.100.1<br/>vlan30: 203.0.113.2"]
    RTR["内网路由器<br/>198.51.100.254"]
    PEER["运营商互联<br/>203.0.113.1"]
    TERM["现场终端<br/>172.16.10.0/24"]
    PARTNER["合作方网络<br/>192.168.10.0/24"]

    SERVER -- "ens3f0 / vlan10" --> SW
    SERVER -- "ens3f1 直连（无网关）" --> PARTNER
    SW -- "默认路由" --> RTR
    SW -- "静态路由" --> PEER
    PEER --> TERM
```

---

## 一、需求背景

先梳理清楚双方对接的参数和网段规划。下文中的地址均为示例地址，仅用于说明配置思路：

- **业务内网**：原 `192.0.2.0/24`，按对接要求迁移到 `198.51.100.0/24`
- **互联地址段**：`203.0.113.0/30`
  - 对端（运营商侧）：`203.0.113.1`
  - 本端（交换机）：`203.0.113.2`
- **现场终端网段**：`172.16.10.0/24`，实际是 CPE 下发给终端的地址
- **合作方现网**：`192.168.10.0/24`，合作方接入交换机接在一台二层交换机上，服务器有一张额外的网卡接入该网段，用于对接合作方原有系统
- **路由需求**：
  - 本端去往 `172.16.10.0/24`，下一跳指向 `203.0.113.1`
  - 对端去往 `198.51.100.0/24`，下一跳指向 `203.0.113.2`（由对方配置）
- **公网出口**：内网路由器 LAN 口改到 `198.51.100.254`，交换机默认路由指过去

简单说就是：把原有的业务 VLAN 10 的网关从 `192.0.2.1` 改成 `198.51.100.1`，同时新建一个互联 VLAN 30，配互联地址 `203.0.113.2/30`，写一条静态路由去终端网段。最后调整下连的服务器和路由器地址。另外，服务器需同时接入 `198.51.100.0/24` 和合作方 `192.168.10.0/24`，需要处理好双网卡路由问题。

---

## 二、当前交换机状态

交换机连上去先看了下现有配置：

```bash
show interface status   # 查看端口状态
show vlan brief         # 查看 VLAN 划分
```

关键信息：

- `eth-0-4` 到 `eth-0-8` 属于 **VLAN 10**（原业务口）
- `eth-0-25` 是个万兆光口，状态 `errdisable`，后面才知道是跟运营商对接的那个口
- `eth-0-1`、`eth-0-2` 等其他口都在默认 VLAN 1 里
- 存在 VLAN 20，但当时没有使用

---

## 三、具体配置步骤

### 1. 修改业务 VLAN 10 的网关地址

原来 VLAN 10 的三层接口配的是 `192.0.2.1/24`，现在要改成 `198.51.100.1/24`。

```bash
enable
configure terminal

interface vlan 10
 no ip address                         # 删掉原地址
 ip address 198.51.100.1 255.255.255.0
 no shutdown
 exit
```

这条命令的意思是进入 VLAN 10 的虚接口，把之前配的旧网段地址去掉，换成新的 `198.51.100.1`，这个地址就是以后内网设备的网关。

### 2. 调整默认路由（公网出口）

内网有一台路由器负责上公网，原本的 LAN 口是 `192.0.2.254`，迁移后要改成 `198.51.100.254`，交换机上的默认路由也要跟着变。

```bash
no ip route 0.0.0.0 0.0.0.0 192.0.2.254        # 删掉旧默认路由
ip route 0.0.0.0 0.0.0.0 198.51.100.254        # 新增指向新路由器地址
end
write memory                                    # 保存配置
```

### 3. 修改服务器地址（含合作方网卡配置）

业务服务器原来配的 `192.0.2.10`，需要改成 `198.51.100.10`。同时服务器还有另一张网卡 `ens3f1` 接在合作方 `192.168.10.0/24` 网段的二层交换机上，用于和合作方原有系统通信。服务器是 Ubuntu，用 netplan 管理网络。最终 netplan 配置如下：

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens3f0:
      dhcp4: no
      addresses:
        - 198.51.100.10/24
      routes:
        - to: default
          via: 198.51.100.1
      nameservers:
        addresses:
          - 223.5.5.5
          - 114.114.114.114
    ens3f1:
      dhcp4: no
      addresses:
        - 192.168.10.100/24
      # 注意：该网卡绝不能配置网关，否则会产生默认路由冲突
```

这里的要点是 `ens3f1` 只配 IP 和掩码，不写 `gateway4` 或 `routes`，这样服务器只会通过 `ens3f0` 出外网和专网，而 `192.168.10.0/24` 的直连通信不受影响。

执行 `sudo netplan try` 测试，确认没问题后 `apply` 让配置生效。

### 4. 创建互联 VLAN 30 并配置端口

这台交换机的软件版本比较老，**必须先通过 `vlan database` 创建 VLAN，否则没法在三层接口下配置**。需要新建一个 VLAN 30 专门用来和运营商对接，物理口是 `eth-0-25`（万兆光口）。

```bash
vlan database
 vlan 30                         # 在 VLAN 数据库中创建 VLAN 30
 exit

interface eth-0-25
 no switchport access vlan       # 清除端口原有 VLAN 绑定
 switchport mode access           # 设置端口为 access 模式
 switchport access vlan 30        # 把端口划入 VLAN 30
 exit
```

### 5. 配置互联地址

给 VLAN 30 的三层接口配上本端的互联 IP `203.0.113.2/30`。

```bash
interface vlan 30
 ip address 203.0.113.2 255.255.255.252
 no shutdown
 exit
```

这里掩码用 `255.255.255.252`，即 `/30`，这个网段只有两个可用 IP：`203.0.113.1` 和 `203.0.113.2`，刚好双方各用一个。

### 6. 添加到现场终端的静态路由

去往 `172.16.10.0/24` 的流量，下一跳扔给运营商侧 `203.0.113.1`。

```bash
ip route 172.16.10.0 255.255.255.0 203.0.113.1
```

---

## 四、排错一：端口 errdisable 恢复

配置完查看状态时发现 `eth-0-25` 显示 `Error Disabled (link-flap)`，也就是链路震荡导致端口被自动关闭了。`show ip interface vlan 30` 也显示 `DOWN`，互联不通。

这个口之前可能就是插着线但没配好，交换机检测到频繁 up/down 就给 disable 了。解决方法是手动重启该端口：

```bash
interface eth-0-25
 shutdown
 no shutdown
 exit
```

之后再看，端口状态变成了 `UP`，VLAN 30 也 `UP` 了。

---

## 五、配置验证

### 查看 VLAN 信息

```bash
Switch# show vlan brief
VLAN ID  Name                           State   STP ID  Overlay   Member ports
                                                                  (u)-Untagged, (t)-Tagged
======= =============================== ======= ======= ========= ========================
1       default                         ACTIVE  0       disable   eth-0-1(u) eth-0-2(u) ...
10      VLAN0010                        ACTIVE  0       disable   eth-0-4(u) eth-0-5(u)
                                                                  eth-0-6(u) eth-0-7(u)
                                                                  eth-0-8(u)
20      VLAN0020                        ACTIVE  0       disable
30      VLAN0030                        ACTIVE  0       disable   eth-0-25(u)
```

可以看到 VLAN 30 已正常，`eth-0-25` 也被划进去了。

### 查看三层接口

```bash
Switch# show ip interface vlan 30
Interface vlan30
  Interface current state: UP
  Internet address(es):
    203.0.113.2/30 broadcast 203.0.113.3
```

### 查看路由表

```bash
Switch# show ip route
...
Gateway of last resort is 198.51.100.254 to network 0.0.0.0

S*       0.0.0.0/0 [1/0] via 198.51.100.254, vlan10
S        172.16.10.0/24 [1/0] via 203.0.113.1, vlan30
C        198.51.100.0/24 is directly connected, vlan10
C        198.51.100.1/32 is in local loopback, vlan10
C        203.0.113.0/30 is directly connected, vlan30
C        203.0.113.2/32 is in local loopback, vlan30
```

可以看到：

- 默认路由指向 `198.51.100.254`（公网出口）
- 去往 `172.16.10.0/24` 走 `203.0.113.1`（专线）
- 直连网段 `198.51.100.0/24` 和 `203.0.113.0/30` 都存在

路由表说明：哪怕拔掉路由器、默认路由不可达，`172.16.10.0/24` 这条静态路由依然有效，因为它直接关联到 `vlan30` 的下一跳，不依赖默认路由。

---

## 六、服务器侧路由验证与排错

### 1. 查看服务器路由表

```bash
ubuntu@ubuntu:~$ ip route show
default via 198.51.100.1 dev ens3f0 proto static
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
172.18.0.0/24 dev br-ad1c5ec3e58f proto kernel scope link src 172.18.0.1
172.19.0.0/24 dev br-8bc365b5e9a1 proto kernel scope link src 172.19.0.1
192.168.10.0/24 dev ens3f1 proto kernel scope link src 192.168.10.100
198.51.100.0/24 dev ens3f0 proto kernel scope link src 198.51.100.10
```

默认网关指向交换机 `198.51.100.1`，`ens3f1` 只有直连路由 `192.168.10.0/24`，无多余网关，正确。

### 2. 检查去往终端的路由决策

```bash
ubuntu@ubuntu:~$ ip route get 172.16.10.10
172.16.10.10 via 198.51.100.1 dev ens3f0 src 198.51.100.10 uid 1000
    cache
```

系统明确选择从 `ens3f0` 发出，下一跳是交换机，不会走合作方那张网卡。

### 3. 实际路径测试（traceroute）

```bash
traceroute to 172.16.10.1 (172.16.10.1), 30 hops max, 60 byte packets
 1  198.51.100.1   0.536 ms  0.821 ms  1.150 ms
 2  203.0.113.1    7.632 ms  7.814 ms  7.926 ms
 3  172.20.8.25    4.928 ms  4.870 ms  4.859 ms
 4  172.20.8.10    8.088 ms  8.078 ms  8.165 ms
 5  172.20.0.30    4.886 ms 172.20.0.26  4.817 ms  4.807 ms
 6  172.16.10.1   15.319 ms  14.910 ms  25.068 ms
```

路径分析：

- 第一跳：本端交换机（`198.51.100.1`）
- 第二跳：运营商互联地址（`203.0.113.1`）
- 后续节点均为 `172.20.x.x`、`172.21.x.x`，这些是运营商 5G 专网内部的承载网节点，完全属于私有网络，最后到达现场终端 `172.16.10.1`

全程没有出现任何公网 IP，证明流量确实是走的专网。

---

## 七、排错二：网关变更后路由异常与恢复

在实际调试中遇到过一种诡异现象：服务器网关填写 `198.51.100.254`（路由器）时，访问 `172.16.10.0/24` 不通；改回 `198.51.100.1` 仍然不通，似乎流量绕到了合作方网络或外网。后来只是来回修改了几次 gateway，甚至参数没变，再应用就好了。

**原因分析（可能叠加）：**

1. **ARP 缓存残留**
   之前可能某个时刻服务器错把 `203.0.113.1` 或 `198.51.100.1` 的 MAC 解析到了合作方网段的设备上。修改网关会触发 netplan 重启网络栈，清空 ARP 表，重新学习后恢复正常。

2. **路由表未即时刷新**
   netplan 修改后未执行 `apply` 或 systemd-networkd 未完全重启，导致内核路由表仍然存在旧条目。来回改动并重新应用迫使路由表彻底刷新。

3. **对端设备状态同步**
   本端接口曾经 errdisable，链路 flapping 可能导致对端设备的 MAC 表或 ARP 条目老化异常。本端最终稳定后，对端可能需要几个 ARP 请求周期才能重新学习。

4. **双网卡路由优先级扰动**
   如果 `ens3f1` 无意中获得了网关（例如 DHCP），就会出现两条默认路由，系统可能会随机选择。我们已明确禁止 `ens3f1` 的网关，但如果之前配置中有残留，就会导致间歇性故障。

**总结**：问题不在交换机配置本身，而在服务器端的路由 / ARP 缓存或双网卡冲突。最终状态是稳定的，所有测试均符合预期。

---

## 八、拔掉路由器对专网通信的影响验证

我们做了简单推理和实际验证：将内网路由器断电或拔线，此时服务器仍能 ping 通 `172.16.10.x`，原因就是交换机上的静态路由不依赖默认路由。唯一的影响是外网访问中断。

这印证了设计的合理性：专网业务与公网出口解耦，任意一方故障不影响另一方。

---

## 九、注意事项总结

1. **端口 errdisable**：遇到链路震荡导致的 disable，直接 `shutdown` / `no shutdown` 一般就能恢复，如果反复出现可能要查物理链路或光模块。
2. **VLAN 创建**：这台交换机的老版本必须先在 `vlan database` 下创建 VLAN，不能直接写 `interface vlan 30` 自动生成，不然会报错。
3. **静态路由对端也要配**：本端只配了去 `172.16.10.0/24` 的路由，对方也需要配一条回程路由指向本端 `203.0.113.2`，否则数据包有去无回。
4. **保存配置**：所有改动做完后务必 `write memory` 或 `copy running-config startup-config`，不然重启就丢了。
5. **服务器双网卡**：额外网卡**绝对不能配网关**，否则会产生路由冲突，导致专网流量走向错误出口。
6. **ARP 缓存问题**：修改网络参数后如果出现异常，可尝试 `ip neigh flush all` 或重启网络清空 ARP 表。
7. **验证手段**：不要仅靠 ping 判断路径，配合 `traceroute` 和 `ip route get` 能精确定位流量走向。

---

## 十、常用命令归纳

### 交换机侧（INOP S6220）

| 命令 | 用途 | 示例 |
|------|------|------|
| `enable` | 进入特权模式 | - |
| `configure terminal` | 进入全局配置模式 | - |
| `show interface status` | 查看所有端口状态、速率、模式 | `show interface status` |
| `show vlan brief` | 查看 VLAN 列表及成员端口 | `show vlan brief` |
| `show ip route` | 查看路由表 | `show ip route` |
| `show ip interface vlan <ID>` | 查看 VLAN 虚接口的 IP 地址和状态 | `show ip interface vlan 30` |
| `show interface eth-0-25` | 查看某个物理端口的详细状态 | `show interface eth-0-25` |
| `vlan database` | 进入 VLAN 数据库模式，用于创建 VLAN | `vlan 30` |
| `interface vlan <ID>` | 进入 VLAN 三层接口配置 | `interface vlan 10` |
| `ip address <IP> <掩码>` | 给接口配置 IP 地址 | `ip address 198.51.100.1 255.255.255.0` |
| `no ip address` | 删除接口上的 IP 地址 | `no ip address` |
| `no shutdown` | 启用一个接口（打开管理状态） | `no shutdown` |
| `shutdown` | 关闭一个接口（管理性关闭） | `shutdown` |
| `interface eth-0-25` | 进入物理端口配置模式 | `interface eth-0-25` |
| `switchport mode access` | 将端口设置为 access 模式 | `switchport mode access` |
| `switchport access vlan <ID>` | 将 access 端口划入指定 VLAN | `switchport access vlan 30` |
| `no switchport access vlan` | 清除端口的 VLAN 绑定 | `no switchport access vlan` |
| `ip route <目标网段> <掩码> <下一跳>` | 添加静态路由 | `ip route 172.16.10.0 255.255.255.0 203.0.113.1` |
| `no ip route <目标网段> <掩码> <下一跳>` | 删除静态路由 | `no ip route 0.0.0.0 0.0.0.0 192.0.2.254` |
| `write memory` | 保存当前配置到启动配置 | `write memory` |
| `end` | 退出到特权模式 | `end` |

### 服务器侧（Ubuntu / Linux）

| 命令 | 用途 | 示例 |
|------|------|------|
| `ip route show` | 查看本机路由表 | `ip route show` |
| `ip route get <目标IP>` | 查询去往某 IP 的实际路由决策 | `ip route get 172.16.10.10` |
| `traceroute -n <目标IP>` | 跟踪数据包路径（不解析域名） | `traceroute -n 172.16.10.1` |
| `ping <目标IP>` | 连通性测试 | `ping 172.16.10.1` |
| `ip neigh show` | 查看 ARP 表 | `ip neigh show` |
| `sudo ip neigh flush all` | 清空所有 ARP 缓存 | 小心使用 |
| `sudo netplan try` | 测试 netplan 配置（超时自动回滚） | - |
| `sudo netplan apply` | 应用 netplan 配置 | - |
| `ip link show` | 查看网卡状态 | `ip link show ens3f0` |
| `sudo ip link set <接口> down/up` | 禁用 / 启用某网卡 | `sudo ip link set ens3f1 down` |

---

以上就是本次网络割接、互联、排错的完整记录。整个过程虽然小磕小绊，但最终还是顺利打通了专网通信，并厘清了双网卡共存的最佳实践。留此备案，供后续类似项目参考。
