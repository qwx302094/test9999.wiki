[~HUAWEI]display isis interface Ethernet 3/0/0 verbose 

Interface information for ISIS(1)
---------------------------------

Interface Id IPV4.State IPV6.State MTU Type DIS
Eth3/0/0 007 Up Up 1497 L1/L2 --
Circuit MT State : Standard 
Circuit Parameters : p2p
Description : 
SNPA Address : 3800-1003-0000
IP Address : 2.2.2.2
IPV6 Link Local Address : FE80::3900:109F:FE03:0
IPV6 Global Address(es) : 
Csnp Timer Value : L1 10 L2 10
Hello Timer Value : 10
DIS Hello Timer Value : 
Hello Multiplier Value : 3
LSP-Throttle Timer : L12 50 <ms>
Cost : L1 10 L2 10
Ipv6 Cost : L1 10 L2 10
Retransmit Timer Value : L1 5 L2 5
Bandwidth-Value : Low 100000000 High 0
Static Bfd : NO
Dynamic Bfd : NO
Static IPv6 Bfd : NO
Dynamic IPv6 Bfd : NO
Suppress Base : NO
IPv6 Suppress Base : NO
Virtual Cluster ACCESS : NO
Extended-Circuit-Id Value : 0000000006
Circuit State : OSI:UP / IP:UP / MTU:UP / SNPA:UP /
BandWidth:UP / IsEnable:UP / Interface:UP 
Circuit Ipv6 State : OSI:UP / IP:UP / MTU:UP / SNPA:UP /
BandWidth:UP / IsEnable:UP / Interface:UP 
Link quality adjust cost : NO
Link quality : 0x0(GOOD)

- 定位过程：
执行display isis interface XXX verbose命令，如果本端和邻居端的IPV6 Link Local Address一样, 则需要两端修改IPV6 Link Local地址为不一致。

- 从哪个R版本开始存在的故障根因：
V8R1; SNC V1R1; Fenix V1R3

- 根因定位方法被实现的起始版本：
VRPV8R12; SNC V1R1; Fenix V1R3
