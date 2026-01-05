# NAT-DHCP-POOL
<img width="1037" height="950" alt="image" src="https://github.com/user-attachments/assets/a516bd6a-ebcf-46ec-9459-77fcc19dd78c" />

第一部分：题目大纲与需求分析 (Assignment Outline)
整体架构：
R1 (边界路由) 和 R2 (内部核心路由)。负责员工上网、无线网络。
R3。负责托管对外发布的 Web 服务器。
网络要求 (Network Requirements):
ISP 连接: 使用 Cable 接入，R1 和 R3 的外网接口通过 DHCP 获取 IP。
内部 IP 规划:
R1: 负责无线网络 (172.16.0.0/16)，作为 DHCP Server。
R2: 负责两个有线 LAN (172.18.0.0 和 172.20.0.0)，作为 DHCP Server。
互联: R1 和 R2 之间使用 10.0.0.0/24 网段连接。
路由 (Routing):
R2 写默认路由指向 R1。
R1 写静态路由指向 R2 下面的子网。
NAT/PAT (地址转换):
R1: 配置 PAT (Overload)，让内部所有网段 (172.16/18/20) 都能通过一个公网 IP 上网。
R3: 配置 Static NAT，将内部服务器 10.0.0.50 映射到公网 IP 88.86.86.50。

第二部分：详细配置指令与注释
以下是将你的 show run 还原为配置模式下的指令，并按功能模块排序。

1. 路由器 R1 (Barendrecht 边界路由)
角色： 连接 ISP，提供 WiFi 网关，做 NAT 转换，分发 WiFi IP。
R1> enable
R1# configure terminal

! --- 基础配置 ---
hostname R1                         ! 设置主机名为 R1
no ip domain-lookup                 ! (可选) 防止输错命令时进行DNS解析卡顿

! --- 接口配置 (IP与NAT定义) ---
interface GigabitEthernet0/0
 description Connection-to-R2       ! 连接到 R2 的接口
 ip address 10.0.0.1 255.255.255.0  ! 配置网关互联 IP
 ip nat inside                      ! 标记为 NAT 内网接口
 no shutdown                        ! 开启接口
 exit

interface GigabitEthernet0/2
 description Connection-to-WiFi     ! 连接到无线 AP 的接口
 ip address 172.16.0.1 255.255.0.0  ! 配置无线网段网关
 ip nat inside                      ! 标记为 NAT 内网接口
 no shutdown
 exit

interface GigabitEthernet0/1
 description Connection-to-ISP      ! 连接到 ISP (互联网)
 ip address dhcp                    ! 通过 DHCP 自动获取公网 IP
 ip nat outside                     ! 标记为 NAT 外网出口
 no shutdown
 exit

! --- DHCP 服务配置 (给无线设备发IP) ---
ip dhcp pool DRAADLOOS              ! 创建名为 DRAADLOOS 的地址池
 network 172.16.0.0 255.255.0.0     ! 分发的网段范围
 default-router 172.16.0.1          ! 告诉客户端网关是 R1 自己
 dns-server 180.115.0.6             ! 下发 DNS 服务器地址
 exit

! --- 静态路由配置 ---
! 告诉 R1 去往 R2 下面的网段该怎么走 (下一跳是 R2 的接口 10.0.0.2)
ip route 172.18.0.0 255.255.0.0 10.0.0.2 
ip route 172.20.0.0 255.255.0.0 10.0.0.2
! 注意：你原本配置里还有 ip route 172.16... 这一条通常不需要，因为 172.16 是直连在 R1 上的，但写了通常会被直连覆盖。

! --- NAT/PAT 配置 (关键) ---
! 第一步：定义谁可以上网 (ACL)
access-list 1 permit 172.16.0.0 0.0.255.255  ! 允许无线网段
access-list 1 permit 172.18.0.0 0.0.255.255  ! 允许 R2 的 LAN1
access-list 1 permit 172.20.0.0 0.0.255.255  ! 允许 R2 的 LAN2

! 第二步：应用 NAT 规则
! 将符合 ACL 1 的流量，伪装成 Gi0/1 接口的公网 IP 发出去 (Overload 代表复用端口)
ip nat inside source list 1 interface GigabitEthernet0/1 overload
2. 路由器 R2 (Barendrecht 内部核心)
角色： 连接内部有线 PC，分发有线 IP，将流量转发给 R1。


R2> enable
R2# configure terminal

! --- 基础配置 ---
hostname R2                         ! 设置主机名为 R2

! --- 接口配置 ---
interface GigabitEthernet0/0
 description Connection-to-R1       ! 连接到 R1 的上行接口
 ip address 10.0.0.2 255.255.255.0  ! 配置互联 IP
 no shutdown
 exit

interface GigabitEthernet0/1
 description LAN-Network-18         ! 内部 LAN 1
 ip address 172.18.0.1 255.255.0.0  ! 配置网关 IP
 no shutdown
 exit

interface GigabitEthernet0/2
 description LAN-Network-20         ! 内部 LAN 2
 ip address 172.20.0.1 255.255.0.0  ! 配置网关 IP
 no shutdown
 exit

! --- DHCP 服务配置 (给两组有线 PC 发 IP) ---
ip dhcp pool draadloos18            ! 定义 172.18 网段的池 (注意名字拼写是你原来配置里的)
 network 172.18.0.0 255.255.0.0
 default-router 172.18.0.1          ! 网关指向 R2 自己的 Gi0/1
 dns-server 180.115.0.6
 exit

ip dhcp pool draadloss20            ! 定义 172.20 网段的池
 network 172.20.0.0 255.255.0.0
 default-router 172.20.0.1          ! 网关指向 R2 自己的 Gi0/2
 dns-server 180.115.0.6
 exit

! --- 路由配置 ---
! 默认路由：所有不知道怎么去的数据包，统统扔给 R1 (10.0.0.1)
ip route 0.0.0.0 0.0.0.0 10.0.0.1
3. 路由器 R3 (Meppel 服务器端)
角色： 独立站点，托管 Web 服务器，通过静态 NAT 对外提供服务。


R3> enable
R3# configure terminal

! --- 基础配置 ---
hostname R3                         ! 设置主机名为 R3

! --- 接口配置 ---
interface FastEthernet0/0
 description Connection-to-Server   ! 连接内部 Web 服务器
 ip address 10.0.0.10 255.255.255.0 ! R3 的内网 IP (注意服务器 IP 是 10.0.0.50)
 ip nat inside                      ! 标记 NAT 内网
 no shutdown
 exit

interface FastEthernet0/1
 description Connection-to-ISP      ! 连接 ISP
 ip address dhcp                    ! 自动获取公网 IP
 ip nat outside                     ! 标记 NAT 外网
 no shutdown
 exit

! --- 静态 NAT 配置 (核心) ---
! 将内部服务器 10.0.0.50 强制一对一映射为公网 IP 88.86.86.50
! 这样外网用户访问 88.86.86.50 时，流量会被转给服务器
ip nat inside source static 10.0.0.50 88.86.86.50
------------------------------------------------------------------------------------------------------------------------------------------------------
总结
R2 把所有流量汇聚给 R1。
R1 处理所有的 NAT 转换和外网连接。
R3 独自处理服务器的发布。
你现在可以把这些指令按顺序整理到文档里了。如果要在模拟器里验证是否满分，建议你在 R1 上运行这个命令来看看 NAT 转换是否成功： show ip nat translations (如果有 PC 上网，你应该能看到 tcp/udp 的转换条目)。
