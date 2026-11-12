# openEuler 24.03-LTS-SP2 软件包组清单

> 来源：全部经 192.168.220.67 服务器 `dnf group info` / `rpm -qf` 查证
> 更新：2026-11-10

---

## 一、全部 Group 及包含的包

### 1. 环境组（选其一，界面显示）

| 组名 | group id | 隐式依赖（Mandatory Groups） |
|---|---|---|
| 最小安装 | minimal-environment | 核心（core） |
| 服务器 | server-product-environment | 核心、标准、容器管理、Hardware Support、无图形终端系统管理工具、Server product core |
| 虚拟化主机 | virtualization-host-environment | 核心、标准、虚拟化 Hypervisor 等 |

### 2. 隐藏基础组（界面不显示）

#### 核心（core）
- Mandatory：audit、basesystem、bash、coreutils、cronie、curl、dnf、e2fsprogs、filesystem、firewalld、glibc、grubby、hostname、initscripts、iproute、iprutils、iputils、irqbalance、kbd、kernel、kexec-tools、less、man-db、ncurses、openEuler-latest-release、openEuler-release、openssh、openssh-clients、openssh-server、parted、passwd、policycoreutils、procps-ng、rng-tools、rootfiles、rpm、selinux-policy-targeted、setup、shadow、sssd、sudo、systemd、tuned、util-linux、**vim-minimal**、wget、xfsprogs、yum
- Default：NetworkManager、NetworkManager-config-server、authselect、dnf-plugins-core、dracut-config-rescue、iptables-nft、kernel-tools、linux-firmware、lshw、lsscsi、rsyslog、security-tool、sg3_utils、sysfsutils、systemd-cryptsetup

#### 基本（base）
- Mandatory：acl、at、attr、bc、cpio、crontabs、cyrus-sasl、dbus、ed、file、iptstate、irqbalance、kpatch、logrotate、lsof、net-tools、openEuler-latest-release、openEuler-release、pciutils、psacct、quota、sudo、symlinks、systemd-udev、**tar**、**tree**、util-linux-user
- Default：**bash-completion**、bpftool、bzip2、**chrony**、cockpit、cryptsetup、dos2unix、dosfstools、ethtool、gnupg2、libstoragemgmt、libteam、lvm2、mailcap、man-pages、mdadm、mlocate、mtr、nano、realmd、rng-tools、**rsync**、smartmontools、sssd、strace、time、unzip、usbutils、virt-what、which、words、xfsdump、zip
- Optional：cifs-utils、cockpit-doc、ima-evm-utils、**nfs-utils**、traceroute、zsh

#### 标准（standard）
- Mandatory：acl、at、attr、bc、cpio、crontabs、cyrus-sasl、dbus、ed、file、iptstate、irqbalance、kpatch、logrotate、lsof、net-tools、openEuler-latest-release、openEuler-release、pciutils、psacct、quota、rsyslog、rsyslog-relp、sudo、symlinks、systemd-udev、**tar**、**tree**、util-linux-user
- Default：**bash-completion**、bpftool、bzip2、**chrony**、cockpit、cryptsetup、dos2unix、dosfstools、ethtool、gnupg2、libstoragemgmt、libteam、lvm2、mailcap、man-pages、mdadm、mlocate、mtr、nano、**nmap**、pinfo、plymouth、realmd、rng-tools、**rsync**、smartmontools、sssd、strace、tcpdump、time、unzip、usbutils、**vim-enhanced**、virt-what、wget、which、words、xfsdump、zip
- Optional：cifs-utils、cockpit-doc、ima-evm-utils、**nfs-utils**、traceroute、zsh

> **nmap 在 standard 组的 Default 里**，装 nmap 就自带 /usr/bin/nc 命令。

#### 网络文件系统客户端（nfs-client）
- 包含：nfs-utils

### 3. 普通组（界面显示，可多选）

#### 容器管理（container-management）
- Mandatory：containernetworking-plugins

#### 开发工具（development）
- Mandatory：autoconf、automake、binutils、bison、flex、gcc、gcc-c++、gdb、gettext、glibc-devel、libtool、make、openEuler-rpm-config、patch、pkgconf、rpm、rpm-build
- Default：asciidoc、byacc、ctags、diffstat、elfutils、gcc-gfortran、git、intltool、ltrace、patchutils、perl-Fedora-VSP、perl-generators、pesign、source-highlight、subversion、systemtap、valgrind、valgrind-devel
- Optional：babel、chrpath、cmake、expect、gcc-objc、gcc-objc++、mercurial、mod_dav_svn、rpmdevtools、rpmlint、systemtap-sdt-devel、systemtap-server

#### 无图形终端系统管理工具（headless-management）
- Mandatory：PackageKit、cockpit、openssh-server
- Default：sscg

#### 传统 UNIX 兼容性（legacy-unix）
- Optional：mksh

#### 网络服务器（network-server）
- Optional：dhcp-server、dnsmasq、freeradius、krb5-server、libreswan、radvd、rsyslog、rsyslog-mysql、rsyslog-pgsql、rsyslog-relp、tang、tftp-server

#### 科学记数法支持（scientific）
- Optional：fftw、fftw-devel、fftw-static、gsl-devel、lapack、python3-numpy、python3-scipy、units

#### 安全性工具（security-tools）
- Default：scap-security-guide
- Optional：aide、hmaccalc、openscap、openscap-engine-sce、openscap-utils、scap-security-guide-doc、tpm-quote-tools、tpm-tools、trousers

#### 系统工具（system-tools）
- Default：**chrony**、cifs-utils、libreswan、**nmap**、openldap-clients、samba-client、setserial、tigervnc、tmux、xdelta、zsh
- Optional：PackageKit-command-not-found、aide、amanda-client、arpwatch、chrpath、convmv、createrepo_c、environment-modules、freerdp、fuse、gpm、gssdp、gupnp、iotop、lzop、mc、mtx、net-snmp-utils、oddjob、oddjob-mkhomedir、rear、sysstat、x3270-x11

---

## 二、目标包与安装方案

### 需要覆盖的 10 项

tar、gzip、rsync、libseccomp、chrony、vim、**nc 命令**、bash-completion、nfs-utils、tree

### 每个目标在哪个组

| 目标 | 实际 rpm 包 | 所在组及级别 | 所在组的安装环境 |
|---|---|---|---|
| vim | vim-minimal | core（Mandatory） | 所有环境组的最底层，必装，不可取消 |
| vim | vim-enhanced | standard（Default） | 服务器 / 虚拟化主机环境组隐式带入 |
| tar | tar | base / standard（Mandatory） | 隐藏组，界面看不到，只能 kickstart 显式装 |
| gzip | gzip | 独立包（core 必带） | 不属于任何组，但 dracut 依赖它 → 最小安装自带 |
| rsync | rsync | base / standard（Default） | 隐藏组，界面看不到，只能 kickstart 显式装 |
| libseccomp | libseccomp | 独立包（core 必带） | 不属于任何组，但 systemd 依赖 libseccomp.so.2 → 最小安装自带 |
| chrony | chrony | base / standard / system-tools（均 Default） | 前两者隐藏；system-tools 是界面可勾的附加组 |
| **nc 命令** | **nmap** | **standard（Default）、system-tools（Default）** | standard 由服务器环境组隐式带；system-tools 界面可勾 |
| bash-completion | bash-completion | base / standard（Default） | 隐藏组，界面看不到，只能 kickstart 显式装 |
| nfs-utils | nfs-utils | base / standard（**Optional**）、nfs-client | 隐藏组里是"可选不装"；nfs-client 是服务器环境组的可选附加组 |
| tree | tree | base / standard（Mandatory） | 隐藏组，界面看不到，只能 kickstart 显式装 |

### 涉及的各组，分别是什么样的安装环境

| 组 | 类型 | 界面可见 | 装不装 | 定位 |
|---|---|---|---|---|
| core（核心） | 隐藏组 | ❌ | 必装（任何环境组都带） | 系统最小可运行底座：kernel、bash、ssh、dnf 等 |
| base（基本） | 隐藏组 | ❌ | 默认不装，需 kickstart 写 `@base` | 常用本地工具：tar、tree、rsync、chrony 等 |
| standard（标准） | 隐藏组 | ⚠️ 选"最小安装"时作为可选附加组出现 | 选"服务器"/"虚拟化主机"时隐式必带；最小安装需手动勾 | base 的超集，多出 nmap、vim-enhanced、tcpdump 等 |
| system-tools（系统工具） | 普通附加组 | ✅ 可勾 | 默认不勾 | 运维工具集合：nmap、tmux、tigervnc、sysstat 等 |
| nfs-client（网络文件系统客户端） | 服务器环境组的可选附加组 | ✅ 可勾 | 默认不勾，勾了必装 nfs-utils | 纯 NFS/SMB 客户端工具 |

> 关键区别：**core、base 界面完全看不到**（base 只能 kickstart 写 `@base`）；**standard 在"服务器"环境下隐式必带，在"最小安装"环境下是可选附加组，界面可勾**；system-tools、nfs-client 是普通附加组，可勾但默认不勾。
>
> 服务器实查：`minimal-environment` 的定义是 `Mandatory Groups: Core` + `Optional Groups: Standard`——即"标准"是"最小安装"的可选附加组。
>
> 重要更正：openEuler 24.03 上 nc 命令由 **nmap 包** 提供（/usr/bin/nc 属于 nmap），不是 nmap-ncat。选 standard 组或 system-tools 组就能自动带上 nmap → 自动有 nc 命令。

### 最小安装下 tar / gzip 怎么办

| 包 | 最小安装自带？ | 原因 | 处理方式 |
|---|---|---|---|
| **tar** | ❌ 不带 | core 组不含 tar，core 里的组件也不依赖 tar | 勾"标准"附加组，或 kickstart 里单独写 `tar` |
| **gzip** | ✅ 会带入 | `dracut` 依赖 gzip，而 dracut 属于 core 基础组件 | 无需处理，装完 `rpm -q gzip` 确认即可 |
| **libseccomp** | ✅ 会带入 | 服务器实查：`systemd` 的依赖里有 `libseccomp.so.2()(64bit)`，systemd 属 core 必装 | 无需处理，装完 `rpm -q libseccomp` 确认即可 |

所以"最小安装要不要选标准"的答案是：

- **只想要 tar**：不用勾"标准"，kickstart 里加一行 `tar` 最省（gzip 会自动带入）
- **还要 rsync、chrony、bash-completion、nfs-utils 这些**：勾"标准"更省事，但会多带 nmap、vim-enhanced、tcpdump 等
- 勾"标准"后仍需单独加 `nfs-utils`（standard 里是 Optional，见上文）

### 界面操作：最小安装 + 勾"标准"（允许夹带）

**操作步骤：**
1. 进入"软件选择"页
2. "基本环境"选 **最小安装**
3. 右侧"该环境的附加软件"勾 **标准**
4. 点"完成"

**结果（core + standard）：**

| 目标 | 状态 |
|---|---|
| tar | ✅ standard 的 Mandatory |
| tree | ✅ standard 的 Mandatory |
| gzip | ✅ dracut 依赖自动带入 |
| libseccomp | ✅ systemd 依赖 libseccomp.so.2，core 必带 |
| rsync、chrony、bash-completion | ✅ standard 的 Default |
| vim 完整版 | ✅ vim-enhanced（Default） |
| nc 命令 | ✅ nmap（Default） |
| nfs-utils | ❌ standard 里是 Optional；"网络文件系统客户端"组只在"服务器"环境下出现，最小安装下界面上勾不到 → 装完 `dnf install -y nfs-utils` |

> 会额外带入 nmap、tcpdump、cockpit 等，属于可接受的夹带。

**为什么不能只勾 tar：** Anaconda 软件选择页只有环境组（单选）和附加组（多选），没有勾选单个软件包的入口。

**若要精确到只装 tar + gzip，只能走 kickstart：**

```
%packages
@^minimal-environment
tar
gzip
%end
```

> gzip 通常会被 dracut 依赖带入，但显式写上更保险。
>
> 装完验证：`rpm -q tar gzip`，两个都返回版本号即达标。

### 装机后一键校验

```bash
echo "===== 10 项校验 ====="
echo "-- rpm 包 --"
for pkg in tar gzip rsync libseccomp chrony vim-enhanced nmap bash-completion nfs-utils tree; do
  rpm -q --qf "%-20{NAME} %{VERSION}-%{RELEASE}\n" "$pkg" 2>/dev/null || echo "$pkg 未安装"
done
echo "-- nc 命令 --"
which nc 2>/dev/null && nc --version 2>&1 | head -1 || echo "nc 命令不可用"
echo "-- chrony 服务 --"
systemctl is-enabled chronyd 2>/dev/null; systemctl is-active chronyd 2>/dev/null
echo "-- nfs-server 服务 --"
systemctl is-enabled nfs-server 2>/dev/null; systemctl is-active nfs-server 2>/dev/null
```

预期输出（服务器实查）：
```
===== 10 项校验 =====
-- rpm 包 --
tar                  1.35-2.oe2403sp2
gzip                 1.12-5.oe2403sp2
rsync                3.2.7-6.oe2403sp2
libseccomp           2.5.4-3.oe2403sp2
chrony               4.3-3.oe2403sp2
vim-enhanced         9.0.2092-18.oe2403sp2
nmap                 7.94-7.oe2403sp2
bash-completion      2.12.0-2.oe2403sp2
nfs-utils            2.6.3-3.oe2403sp2
tree                 2.1.1-1.oe2403sp2
-- nc 命令 --
/usr/bin/nc
ncat: Version 7.94 ( https://nmap.org/ncat )
-- chrony 服务 --
enabled
active
-- nfs-server 服务 --
disabled
inactive
```

---

### 方案 A：界面能操作的最简方案（推荐手动装机）

#### 界面版本（二选一）

**方式 1：勾"网络文件系统客户端"组（推荐，最省事）**
```
[环境组] 单选
  ○ 最小安装
  ● 服务器              ← 隐式带 core + standard + container-management + headless-management
  ○ 虚拟化主机

[可选的附加组]
  ☑ 网络文件系统客户端   ← 勾上，nfs-utils 是这个组的 Mandatory，必装 ✅
  其余附加组全部不勾
```
> 勾这个组会同时带上 lldpad、nfs4-acl-tools、samba-client，都是 NFS/SMB 客户端相关，不算浪费。

**方式 2：不勾附加组，手动搜 nfs-utils 单独加**
```
[环境组] 单选 → 服务器
[可选的附加组] 全部不勾
[独立包] 软件源里搜 nfs-utils 加上，只装这一个包
```

为什么只需处理 nfs-utils：
- **nmap → nc 命令**：standard 组 Default 里有 nmap，服务器环境组隐式带 standard，所以自动带上 ✅
- **nfs-utils**：base/standard 里都是 Optional，默认不装 ❌；但"网络文件系统客户端"组把它设为 Mandatory，勾上必装 ✅

覆盖：10/10 ✅

#### kickstart 写法

```
%packages
@^server-product-environment
nfs-utils
%end
```

> 比之前少了一行 nmap-ncat——nc 已经由 nmap 自动提供了。

---

### 方案 B：精确最小化方案（推荐自动化装机）

#### 界面版本 —— 做不到

base 是隐藏组，界面没入口；nmap 也不在 base 里，只有 standard 有。

#### kickstart 写法

```
%packages
@^minimal-environment
@base
vim-enhanced
nmap
nfs-utils
%end
```

比方案 A 包数量少（不隐式带 container-management、headless-management 等），但界面手动做不了。

---

### 方案对比

| | 方案 A | 方案 B |
|---|---|---|
| kickstart 环境组 | `@^server-product-environment` | `@^minimal-environment` |
| 隐式带的组 | core + standard + container-management + headless-management | core（只有） |
| 需手动加的 | 只 nfs-utils | vim-enhanced + nmap + nfs-utils |
| 覆盖目标 | 10/10 | 10/10 |
| 界面能操作 | ✅ | ❌ |
| 推荐场景 | 手动装机 | 自动化批量装机 |
