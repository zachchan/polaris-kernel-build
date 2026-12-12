# polaris-kernel-build

小米 MIX 2S（polaris，骁龙 845）自定义内核：LineageOS 4.9 + Docker / 真 Linux 全功能配置，GitHub Actions 在线编译。

## 手机

- 小米 MIX 2S，代号 polaris，骁龙 845
- LineageOS 22.2（Android 15），内核 Linux 4.9.337-perf（clang 19）
- 注意：不是 Max 2，是 MIX 2S。polaris 内核是 4.9，高通 sdm845 平台的上限，升系统也换不了新内核。

## 这个仓库是干什么的

GitHub Actions 在线编译 polaris 内核，不占用本地机器资源。workflow 文件本身就是可复用的编译环境：以后要再编，点一下运行就行。

流程：

1. 拉 LineageOS `android_kernel_xiaomi_sdm845`（分支 `lineage-22.2`，4.9 内核）。
2. 以 `sdm845-perf_defconfig` 为底（手机原内核就是 `-perf` 版），合入 `kernel-config/mix2s-kernel-fulllinux.config` 的 47 项补丁。
3. 用 Ubuntu 22.04 自带的 Clang 14 + LLD 14 交叉编译 aarch64 内核（注：Android 预编译 clang-r536225 的仓库名不对、整库太大，改用 apt 的 clang-14，4.9 内核编得过）。
4. 产出 `Image.gz-dtb` + 最终 `.config`，上传为 Actions artifact。

## 补丁内容（47 项，`kernel-config/mix2s-kernel-fulllinux.config`）

- 命名空间 6 项：PID_NS、IPC_NS、UTS_NS、USER_NS、CGROUP_NS 等——容器和 systemd-nspawn 的地基。
- systemd 必备 8 项：DEVTMPFS、FHANDLE、SYSVIPC、POSIX_MQUEUE、CHECKPOINT_RESTORE、FANOTIFY、AUDITSYSCALL、CGROUP_V2。
- cgroup 全套 9 项：CGROUP_DEVICE、CGROUP_PIDS、BLK_CGROUP、CFS_BANDWIDTH 等。
- 容器网络 9 项：VETH、MACVLAN、IPVLAN、VXLAN、VLAN 等。
- 高级网络 21 项：IP_VS、IPv6 NAT、nftables、SCTP。
- 文件系统 7 项：BTRFS、XFS、NFS、NTFS、SQUASHFS、ISO9660、EXT4 POSIX ACL。
- eBPF/追踪 2 项：BPF_JIT、KPROBES。
- 硬件/其他 4 项：MAC80211、HIDRAW、USB_OTG、VT。

不开的：EXFAT（主线 5.7+ 才有）、NTFS3（5.15+）、BPF_EVENTS（较新）、AppArmor（Android 用 SELinux）、ZFS（树外）。详见 `kernel-config/audit.md`。

## 构建

在 GitHub 上点 Actions → Build polaris kernel → Run workflow。构建约 10–30 分钟。完成后在 Artifacts 里下载 `polaris-kernel-<run号>`（含 `Image.gz-dtb` 和 `final-config.txt`）。

## 刷机（在手机上，不在这里做）

1. 备份原版 boot.img（LineageOS 官网 polaris 包里有，或从手机上备份）。
2. 用原版 boot.img 的 ramdisk + 新 Image.gz-dtb 合成新 boot.img，再打 Magisk 补丁拿 root。
3. fastboot 刷入，重启验证。起不来就 fastboot 刷回原版 boot.img（回滚）。
4. 验证内核配置和 Docker。

## 归档

完整流程文档在 CNB 记忆库（`bin_404/muse-memory-1009095119`）和 GitLab 同步备份。
