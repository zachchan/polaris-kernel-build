# MIX 2S (polaris) 内核 Docker 支持审计

- 机型：小米 MIX 2S（polaris，骁龙 845）
- 内核：Linux 4.9.337-perf（LineageOS 15 / Android 15，clang 19.0.1）
- 配置来源：手机运行中内核 `/proc/config.gz`（5256 行）
- 检测工具：Moby `contrib/check-config.sh`（Docker 官方内核检测脚本）
- 检测时间：2026-12-12 10:48

## 结论

Docker 现在跑不起来。缺 3 个命名空间（PID/IPC/UTS）和 veth 这几个硬缺口，
补上就能跑。overlayfs 存储驱动已经有了，cgroup v1、seccomp、SELinux 也都有，
底子不差。

## 已有（不用动）

- 命名空间：NAMESPACES、NET_NS
- cgroup v1：CGROUPS、CGROUP_CPUACCT、CGROUP_FREEZER、CGROUP_SCHED、CPUSETS、MEMCG、CGROUP_BPF
- 网络：BRIDGE、IP_NF_FILTER、IP_NF_MANGLE、IP_NF_TARGET_MASQUERADE、IP6_NF_FILTER、IP6_NF_MANGLE、NETFILTER_XT_MATCH_CONNTRACK、NETFILTER_XT_MARK、IP_NF_RAW、IP_NF_NAT、NF_NAT、IP6_NF_RAW、IP_NF_TARGET_REDIRECT
- 安全：SECCOMP、SECCOMP_FILTER、SECURITY_SELINUX、KEYS
- 存储：OVERLAY_FS（overlay2 直接能用）、EXT4_FS、EXT4_FS_SECURITY
- 其他：FAIR_GROUP_SCHED、DUMMY、NF_NAT_FTP/TFTP、CRYPTO/XFRM/ESP 全套（加密 overlay 用）

## 必须补（Generally Necessary，缺了 Docker 起不来）

```
CONFIG_PID_NS=y
CONFIG_IPC_NS=y
CONFIG_UTS_NS=y
CONFIG_CGROUP_DEVICE=y
CONFIG_VETH=y
CONFIG_BRIDGE_NETFILTER=y
CONFIG_POSIX_MQUEUE=y
CONFIG_NETFILTER_XT_MATCH_ADDRTYPE=y
CONFIG_NETFILTER_XT_MATCH_IPVS=y
CONFIG_IP6_NF_TARGET_MASQUERADE=y
CONFIG_IP6_NF_NAT=y
```

其中 PID_NS / IPC_NS / UTS_NS / VETH 是硬缺口，没有这四个容器隔离和网络都建不起来。

## 建议全开（Optional，全开之后是完整版 Docker）

```
CONFIG_USER_NS=y
CONFIG_CGROUP_PIDS=y
CONFIG_BLK_CGROUP=y
CONFIG_BLK_DEV_THROTTLING=y
CONFIG_CGROUP_PERF=y
CONFIG_CGROUP_HUGETLB=y
CONFIG_NET_CLS_CGROUP=y
CONFIG_CGROUP_NET_PRIO=y
CONFIG_CFS_BANDWIDTH=y
CONFIG_EXT4_FS_POSIX_ACL=y
CONFIG_VXLAN=y
CONFIG_BRIDGE_VLAN_FILTERING=y
CONFIG_IPVLAN=y
CONFIG_MACVLAN=y
CONFIG_IP_SCTP=y
CONFIG_IP_VS=y
CONFIG_IP_VS_NFCT=y
CONFIG_IP_VS_PROTO_TCP=y
CONFIG_IP_VS_PROTO_UDP=y
CONFIG_IP_VS_RR=y
CONFIG_NF_TABLES=y
CONFIG_NF_TABLES_NETDEV=y
CONFIG_NFT_CT=y
CONFIG_NFT_FIB=y
CONFIG_NFT_FIB_IPV4=y
CONFIG_NFT_FIB_IPV6=y
CONFIG_NFT_FWD_NETDEV=y
CONFIG_NFT_MASQ=y
CONFIG_NFT_NAT=y
CONFIG_NFT_NUMGEN=y
CONFIG_NFT_REDIR=y
CONFIG_NFT_REJECT=y
```

## 不开（对我们没用）

- CONFIG_SECURITY_APPARMOR：Android 用 SELinux，不用 AppArmor。
- CONFIG_BTRFS_FS / BTRFS_FS_POSIX_ACL：btrfs 存储驱动，overlayfs 已够用，不用再带一个文件系统。
- ZFS：不是内核配置项，是树外模块，不进内核。

## 运行时还要开（不是内核配置，是 sysctl，Docker 启动时设）

```
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
net.ipv6.conf.default.forwarding=1
```

现在这三个全是关的，Docker 起容器网络要转发，必须开。可以在开机脚本里写。

## 关于 cgroup v2

检测脚本报 cgroupv2 的 cpu/cpuset/io/memory/pids 控制器全缺。
4.9 内核的 cgroup v2 支持有限，Docker 在 4.9 上走 cgroup v1（已有的那套是全的），
所以 v2 缺失不影响 Docker 跑。不用追 v2。

## 下一步

1. 拿 LineageOS 的 polaris 内核源码（android_kernel_xiaomi_sdm845），
   在 defconfig 里把上面“必须补”和“建议全开”这两组打开。
2. 编译内核（clang 19，aarch64），打出新 boot.img。
3. 打 Magisk 补丁拿 root（现在手机没 root，su 不可用）。
4. fastboot 刷入，带回滚（原版 boot.img 已备份/可从官网拉）。
5. 装 Docker，验证 `docker run hello-world`，再布 Mihomo。

---

# “真 Linux 手机”全量审计（2026-12-12 10:48，ac 让扩到 Docker 之外）

目标：除了 Docker，把手机变成一台真正的 Linux 手机，尽可能多开 Linux 功能
（systemd、cgroup、容器、文件系统、网络、eBPF）。

## 已经有的好底子（不用动）

- WireGuard 内核模块已开（Tailscale 可走内核版，更快）；TUN 已开（VPN 能用）。
- FUSE 已开（sshfs 等用户态文件系统能用）；F2FS、VFAT、CIFS 已开。
- BPF、BPF_SYSCALL、CGROUP_BPF、SOCK_CGROUP_DATA、FTRACE 已开；HAVE_EBPF_JIT 已开。
- MODULES、MODULE_UNLOAD、IKCONFIG、IKCONFIG_PROC 已开；AUDIT、KEYS、SECCOMP 已开。
- INPUT_UINPUT 已开（虚拟输入设备，自动化注入能用）。
- USB_GADGET、DRM、SND、CFG80211、BT、PPP 已开。

## 全量补丁：47 项（见 ~/workspace/mix2s-kernel-fulllinux.config）

分 6 组，全部是 4.9 内核里存在、现在没开的：

- **命名空间 6 项**：PID_NS、IPC_NS、UTS_NS、NET_NS（已开，列出确认）、USER_NS、CGROUP_NS
  ——容器和 systemd-nspawn 的地基，缺了容器跑不起来。
- **systemd 必备 8 项**：DEVTMPFS、FHANDLE、SYSVIPC、POSIX_MQUEUE、CHECKPOINT_RESTORE、
  FANOTIFY、AUDITSYSCALL、CGROUP_V2
  ——没有 DEVTMPFS 和 FHANDLE，systemd 挂 /dev 和追踪服务都受限；CGROUP_V2 是新版 systemd 默认。
- **cgroup 全套 9 项**：CGROUP_DEVICE、CGROUP_PIDS、BLK_CGROUP、CFS_BANDWIDTH、CGROUP_PERF、
  CGROUP_HUGETLB、NET_CLS_CGROUP、CGROUP_NET_PRIO、BLK_DEV_THROTTLING
  ——资源限制、IO 限流、CPU 带宽全开，容器才能做资源隔离。
- **容器网络 9 项**：VETH、MACVLAN、IPVLAN、BRIDGE_NETFILTER、VXLAN、VLAN_8021Q、
  BRIDGE_VLAN_FILTERING、DEVPTS_MULTIPLE_INSTANCES、TAP
- **高级网络 21 项**：IP_VS 全套（5 项）、IP6_NF_NAT、IP6_NF_TARGET_MASQUERADE、
  NETFILTER_XT_MATCH_ADDRTYPE、NETFILTER_XT_MATCH_IPVS、NF_TABLES 全套（11 项）、IP_SCTP
- **文件系统 7 项**：EXT4_FS_POSIX_ACL、BTRFS_FS、XFS_FS、NFS_FS、NTFS_FS、SQUASHFS、ISO9660_FS
  ——btrfs/xfs/nfs/ntfs/squashfs/iso 都能挂了，U 盘/网络盘/镜像都能读。
- **eBPF/追踪 2 项**：BPF_JIT、KPROBES——动态追踪和 eBPF 加速。
- **硬件/其他 4 项**：MAC80211、HIDRAW、USB_OTG、VT。

## 不开（4.9 没有或对我们没用）

- CONFIG_EXFAT_FS：exFAT 主线是 5.7 才进的，4.9 没有。
- CONFIG_NTFS3_FS：NTFS3 是 5.15 才有的，4.9 没有（老 NTFS_FS 已开，读够用）。
- CONFIG_BPF_EVENTS：较新的 BPF 选项，4.9 没有。
- CONFIG_SECURITY_APPARMOR：Android 用 SELinux，不用 AppArmor。
- ZFS：不是内核配置项，树外模块。

## 提醒

- 开这么多功能内核会变大一点、启动稍慢一点，但骁龙 845 + 6GB 内存扛得住。
- 有些功能（比如 btrfs、nftables）开出来只是“能用”，平时不用也不占资源。
- 编译时以 LineageOS polaris 的 defconfig 为底，上面 47 项合并进去即可；
  编译器用 Android clang 19（和原内核同一套），aarch64。
