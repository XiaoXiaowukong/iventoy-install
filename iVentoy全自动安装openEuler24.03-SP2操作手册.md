# iVentoy 全自动安装 openEuler 24.03-LTS-SP2 操作手册

> 适用版本：**iVentoy v1.0.49（Windows x64）**
> 目标系统：openEuler 24.03-LTS-SP2 x86_64 dvd
> 中心机系统：Windows 10 64 位（x86_64）

## 目录

1. 基础中心机的准备
2. ISO 镜像与自动安装脚本准备（待补充）
3. iVentoy 后台配置（待补充）
4. 待装机器启动项设置（待补充）
5. 启动服务与安装验证（待补充）
6. 常见问题与坑点（待补充）
7. 附录：ks.cfg 参考（待补充）

---

## 一、基础中心机的准备

中心机（也称服务机、PXE 服务器）是整套方案的核心，负责 DHCP 分配、启动文件下发和 ISO 数据分发。这一章把中心机从"一台干净的 Windows 电脑"变成"随时可提供 PXE 服务的机器"。

### 1.1 系统要求

| 项目 | 要求 | 说明 |
|---|---|---|
| 操作系统 | Windows 10 / 11 64 位（x86_64） | iVentoy 无 macOS / Linux 原生版，官方仅提供 Windows 与 Linux 版；本手册统一使用 Windows |
| CPU 架构 | x86_64 | 32 位系统无法运行 |
| 内存 | ≥ 2 GB，建议 4 GB 以上 | 同时装机台数越多占用越高 |
| 磁盘空间 | 预留 ≥ 10 GB | 存放 ISO 镜像与运行缓存，单个 DVD 镜像约 4 GB |
| 网卡 | 有线以太网卡（百兆/千兆均可） | **PXE 必须走有线**，无线网卡无法提供 PXE 服务 |
| 权限 | 管理员权限 | iVentoy 需绑定 67/69/26000 等端口，必须提权运行 |

> 中心机必须使用**静态 IP**（本手册统一为 `192.168.88.10`），不要用自动获取。IP 会写入 DHCP 地址池和后续 ks 下载地址，中途变化会导致整条链路失效。

### 1.2 网络方案：独立二层网络

本方案不依赖任何路由器，属于**纯二层直连网络**：

- 中心机与所有待装机器**接在同一台交换机上**（二层交换机即可，无需 VLAN、无需路由）
- 该网段内**没有其他 DHCP 服务器**——没有路由器、没有其他 PXE 服务，DHCP 完全由 iVentoy 自己提供（Internal 模式）
- 网段与外部网络**物理隔离**，待装机器装机期间不访问互联网，因此也不需要网关
- 中心机若另有无线网卡用于上网，保持原样即可，iVentoy 只绑定有线网卡

这样布置的好处：不存在 DHCP 抢答与 IP 冲突，也不需要改动任何现有路由器配置，装机拓扑最简单、最可控。

**中心机静态 IP 规划（建议值）**

| 项目 | 建议值 | 说明 |
|---|---|---|
| IP 地址 | `192.168.88.10` | 必须为静态，不能自动获取 |
| 子网掩码 | `255.255.255.0` | 即 `/24` |
| 默认网关 | 留空 | 二层隔离网络无网关 |
| DNS | 留空 | 装机期间无需域名解析 |
| DHCP 地址池 | `192.168.88.200 ~ 192.168.88.220` | 由 iVentoy 分配给待装机器，详见第三章 |

> IP 一旦确定就不要改动：后续 kickstart 中 `inst.ks=http://192.168.88.10:26000/iso/ks.cfg` 会直接写死这个地址，改 IP 会导致自动安装脚本拉取失败。
> 若已存在的网段占用冲突，只需整体替换 `192.168.88.x` 为其他私有网段（如 `10.10.10.x`），保持"中心机 IP 与地址池同网段"即可。

**配置静态 IP（Windows 10）**

1. `Win + R` 输入 `ncpa.cpl` 回车，打开网络连接
2. 右键用于连接交换机的**有线网卡** → 属性 → 选中"Internet 协议版本 4 (TCP/IPv4)" → 属性
3. 选择"使用下面的 IP 地址"，按下表填写后逐层点"确定"关闭所有窗口：

```
IP 地址：192.168.88.10
子网掩码：255.255.255.0
默认网关：（留空）
首选 DNS：（留空）
```

4. 验证：`Win + R` 输入 `cmd`，执行 `ipconfig`，确认该网卡 IPv4 为 `192.168.88.10`

> 若显示的是 `169.254.x.x`，说明静态 IP **没有生效**（通常是窗口未确认保存，或配置到了错误的网卡），需重新配置。

### 1.3 关闭 Windows 防火墙

防火墙会拦截 DHCP（UDP 67/68）、TFTP（UDP 69）和 HTTP 文件服务（TCP 26000），表现为"待装机器拿不到 IP"或"启动文件下载失败"。装机期间建议**直接关闭防火墙**，装完再恢复。

**方法一：命令行（推荐）**

以管理员身份打开命令提示符，执行：

```
netsh advfirewall set allprofiles state off
```

确认状态：

```
netsh advfirewall show allprofiles state
```

三个配置文件（域 / 专用 / 公用）都应为 `关闭`。

**方法二：图形界面**

`控制面板 → 系统和安全 → Windows Defender 防火墙 → 启用或关闭 Windows Defender 防火墙`，
将"专用网络"和"公用网络"两个设置都选为"关闭"。

**装完后恢复防火墙**（执行对应反向命令）：

```
netsh advfirewall set allprofiles state on
```

> 若因安全要求不能整机关闭防火墙，则至少放行以下端口：

| 端口 | 协议 | 用途 |
|---|---|---|
| 67 | UDP | DHCP 服务端 |
| 68 | UDP | DHCP 客户端 |
| 69 | UDP | TFTP 启动文件传输 |
| 26000 | TCP | iVentoy Web 管理界面与 ISO/脚本 HTTP 下载 |

### 1.4 下载 iVentoy v1.0.49

1. 打开官网下载页：<https://www.iventoy.com/cn/download.html>
2. 在 Windows 分组中选择 **x64** 版本下载，文件名形如 `iventoy-1.0.49-windows-x64.zip`
   （文件名以官网页面实际显示为准，只需确认版本号为 **1.0.49**）
3. 校验下载包的完整性（可选但建议）。以管理员身份打开命令提示符，执行：

```
certutil -hashfile iventoy-1.0.49-windows-x64.zip SHA256
```

将输出的哈希值与官网下载页公布的 SHA256 比对一致即可。官网历史版本页偶尔存在文件名显示错误，**以版本号、发布日期和大小为准**。

> 不要使用来源不明的第三方网盘镜像，避免被植入修改版。

### 1.5 安装与首次启动

iVentoy 是**解压即用**的绿色软件，没有安装程序，不需要写注册表。

1. **解压**：用 Windows 自带解压或 7-Zip 将 zip 解压到本地磁盘，
   路径**不能包含中文、空格和特殊字符**，推荐：

```
D:\iventoy
```

2. **确认目录结构**：解压后应能看到以下内容

```
D:\iventoy\
├── iventoy.exe      ← 主程序
├── iso\             ← 系统镜像与自动脚本存放目录
├── data\            ← 配置文件（config.dat 等）
└── log\             ← 运行日志，排错时查看
```

3. **以管理员身份运行**：右键 `iventoy.exe` → "以管理员身份运行"。
   若系统弹出 UAC 提示，选择"是"。
   > 直接双击可能因权限不足导致端口绑定失败，服务无法启动。

4. **进入管理界面**：程序启动后会自动打开浏览器，访问地址：

```
http://127.0.0.1:26000
```

若未自动打开，手动在浏览器输入上述地址。局域网内其他电脑访问则用 `http://中心机IP:26000`。

5. **确认运行状态**：界面右上角/服务状态区显示当前 iVentoy 版本应为 `1.0.49`。
   首次启动时服务默认处于"停止"状态，属正常，后续在配置完成后才点"启动服务"。

> **免费版说明**：iVentoy 免费版对**同时装机的台数**有限制，超出数量需要专业版授权。
> 批量装机前先确认数量是否在免费额度内，避免中途有机器排队失败。

### 1.6 本章检查清单

- [ ] 中心机为 Windows 10/11 64 位，管理员权限可用
- [ ] 中心机与待装机器均接在**同一台交换机**上（二层网络）
- [ ] 有线网卡已配置静态 IP `192.168.88.10 / 255.255.255.0`，`ipconfig` 验证生效
- [ ] 网段内无其他 DHCP 服务器（无路由器 DHCP、无其他 PXE 服务）
- [ ] Windows 防火墙三大配置文件均已关闭（或已放行 67/68/69/26000）
- [ ] 已下载 iVentoy **v1.0.49** Windows x64 版并完成 SHA256 校验
- [ ] 解压路径无中文、无空格（如 `D:\iventoy`）
- [ ] 已在管理员身份下运行 `iventoy.exe`，浏览器可打开 `http://127.0.0.1:26000`
- [ ] 管理界面显示的版本号为 `1.0.49`

---

## 二、ISO 镜像与自动安装脚本准备

本章要准备两样东西，它们**都放在同一个目录** `D:\iventoy\iso\` 下：系统镜像 ISO 和无人值守脚本 `open-euler.cfg`。

### 2.1 下载 openEuler 24.03-LTS-SP2 镜像

1. 打开 openEuler 官方下载页：<https://www.openeuler.org/zh/download/>
2. 选择版本 **24.03-LTS-SP2**，架构 **x86_64**，下载 **DVD 版** ISO，文件名形如：

```
openEuler-24.03-LTS-SP2-x86_64-dvd.iso
```

3. 下载完成后校验 SHA256（官网下载页会公布校验值），管理员命令提示符执行：

```
certutil -hashfile openEuler-24.03-LTS-SP2-x86_64-dvd.iso SHA256
```

> 必须用 **dvd** 版，不要用 net/everything 的精简版：dvd 内含完整安装源，kickstart 才能从本地介质安装软件包。

### 2.2 把镜像放入 iso 目录

1. 将下载好的 ISO **原样复制**到：

```
D:\iventoy\iso\
```

2. 文件名**保持原名，不要重命名**。改名为中文、含空格或特殊字符会导致 PXE 菜单识别异常、脚本中的镜像地址对不上。

3. 直接放在 `iso` 根目录下，不要建多级子目录。

4. 复制完成后核对文件大小，DVD 版约 4 GB 左右，大小不符说明复制不完整。

### 2.3 把自动安装脚本 open-euler.cfg 放入同一目录

将 `open-euler.cfg` 复制到同一个 `iso` 目录：

```
D:\iventoy\iso\open-euler.cfg
```

要求：

- 文件名使用英文小写、无空格（`open-euler.cfg` 即可，不要改成中文名）
- **必须是 UTF-8 编码、无 BOM**，行尾用 LF（Unix 格式）。用记事本另存时注意选择 UTF-8；若从 Windows 编辑器产生 CRLF，建议用 VS Code 转换行尾
- 脚本内容为纯文本 kickstart 语法，不要存成 `.docx` / `.rtf`

最终目录结构应是：

```
D:\iventoy\
└── iso\
    ├── openEuler-24.03-LTS-SP2-x86_64-dvd.iso
    └── open-euler.cfg
```

> 这时候还**不需要**在网页端做任何绑定，脚本只是先就位；绑定动作在第三章"iVentoy 后台配置"里完成。

### 2.4 脚本内容要点

`open-euler.cfg` 的关键行及其含义：

| 配置项 | 当前值 | 说明 |
|---|---|---|
| 安装界面 | `graphical` | 图形化安装过程；无图形环境可改 `text` |
| 语言/键盘 | `en_US.UTF-8` / `us` | 避免中文环境下 TTY 乱码 |
| root 账号密码 | 账号 `root` / 密码 `123456` | 脚本中 `rootpw --iscrypted` 后为对应 SHA-512 加密串；改密码需重新生成哈希替换 |
| 安装源 | `url --url=$$VT_IMG_PMD5_HTTP_URL$$` | iVentoy 变量，运行时自动替换成该 ISO 的 HTTP 地址，**不要手改成固定路径** |
| 时区 | `timezone Asia/Shanghai` | ⚠️ 不要追加 `--isutc`，openEuler 的 anaconda 不支持，会直接报错退出 |
| 防火墙 | `firewall --service=ssh` | 仅放行 SSH；如需全关改为 `firewall --disabled` |
| SELinux | `selinux --disabled` | 关闭 SELinux |
| 磁盘处理 | `%pre` 中 `$$VT_LINUX_DISK_MAX_SIZE$$` | iVentoy 变量，自动取机器上容量最大的磁盘，配合 `%include /tmp/partation.ks` 生成分区指令，避免多盘机器装错盘 |
| 分区 | `autopart --type=plain` | 全盘自动分区；要 LVM 改为 `--type=lvm` |
| 软件包 | `@core` | 最小化安装；需要图形界面可加 `@GNOME` |
| 安装后动作 | `reboot` | 装完自动重启 |

**默认登录账号**

| 项目 | 值 |
|---|---|
| 用户名 | `root` |
| 密码 | `123456` |
| 登录方式 | 本机控制台 / SSH（防火墙仅放行 SSH） |

脚本中对应的行已填写为可用的 SHA-512 加密串：

```
rootpw --iscrypted $6$rounds=5000$salt001$4fNFJUvXJmbs70rMpKSrsRYha6t1TgoSGqZYKyjfKTqah8iwPaagNzgBxkd4Z6FEIwX9/M2eJ.yWlpE5pzwwY/
```

**修改密码时重新生成加密串**，在任意装有 openssl 的环境（Git Bash、WSL、Linux 机器）执行：

```
openssl passwd -6 "你的新密码"
```

将输出的整串 `$6$...` 整行替换 `rootpw --iscrypted` 后面的内容即可。注意 `$` 和 `/` 都是哈希的组成部分，必须完整复制、不能截断。

> 生产环境请务必改为强密码；`123456` 仅适用于内网装机调试阶段。

> 其余 kickstart 语法细节与可选调整见附录（第七章）。

### 2.5 本章检查清单

- [ ] 已下载 `openEuler-24.03-LTS-SP2-x86_64-dvd.iso`（dvd 版，x86_64）
- [ ] ISO 已原样复制到 `D:\iventoy\iso\`，文件名未改动
- [ ] ISO 大小正常（约 4 GB），SHA256 与官网一致
- [ ] `open-euler.cfg` 已放入 `D:\iventoy\iso\`，文件名无中文空格
- [ ] 脚本为 UTF-8 无 BOM、LF 行尾
- [ ] `rootpw --iscrypted` 后为有效哈希（默认 root / 123456，或已替换为自己的密码）
- [ ] 脚本中**没有** `--isutc`
- [ ] `url` 行保留 `$$VT_IMG_PMD5_HTTP_URL$$` 变量，未写死地址

## 三、iVentoy 后台配置

打开管理界面 `http://192.168.88.10:26000`（本机可访问 `http://127.0.0.1:26000`），按以下顺序完成配置。

### 3.1 参数配置：网卡与 DHCP 地址池

进入左侧 **参数配置**，先确定服务绑定的网卡和 DHCP 范围：

| 配置项 | 填写值 |
|---|---|
| 服务端口 | `26000` |
| 绑定网卡 | 有线网卡，IP 为 `192.168.88.10` |
| DHCP 模式 | **Internal（内部 DHCP）** |
| 起始 IP | `192.168.88.200` |
| 结束 IP | `192.168.88.220` |
| 子网掩码 | `255.255.255.0` |
| 网关 | 留空 |

填写后点保存。

### 3.2 启动信息：核对服务器 IP 不在地址池内

进入左侧 **启动信息**（服务启动后此处显示本次运行的网卡、IP、DHCP 地址池等实况），逐项核对：

- **服务器自身 IP** 应为 `192.168.88.10`
- **DHCP 起始 IP / 结束 IP** 应为 `192.168.88.200 ~ 192.168.88.220`
- 确认 **`192.168.88.10` 不落在起始 IP 与结束 IP 之间**

> 为什么必须核对：地址池是给**待装机器**分配 IP 用的。如果服务器自己的 IP 落在池内，iVentoy 可能把同一个地址分给待装机器，造成 IP 冲突，表现为装机过程中断、镜像下载失败或机器反复掉线。
> 只要"服务器 IP 与地址池无重叠"即安全，本方案 192.168.88.10 与 .200~.220 天然不重叠；若日后调整了服务器 IP，务必回来复查这一项。

### 3.3 参数配置：清空启动密码、设置默认超时

仍在该页面的通用参数区：

| 配置项 | 设置 | 说明 |
|---|---|---|
| 系统启动密码 | **清空（留空）** | 该密码是待装机器进入 iVentoy 菜单前的验证密码。留空即无密码，开机直达镜像选择；若保留密码，每台机器装机都要人工输入，破坏无人值守 |
| 默认超时 | 改为 **`5`（秒）** | 客户端停在启动/菜单界面的等待时间。默认值偏长，改为 5 秒可明显缩短每台机器的装机等待 |

两处修改后点保存生效。

> 若清空密码后，待装机器上仍然弹出输入密码的提示，说明配置未成功保存或存在旧配置残留：重新清空 → 保存 → 停止服务再启动，然后重新测试。

### 3.4 镜像管理：绑定默认启动文件与自动安装脚本

1. 进入左侧 **镜像管理**，列表中应能看到已放入 `iso` 目录的
   `openEuler-24.03-LTS-SP2-x86_64-dvd.iso`（未出现则回第二章确认文件位置，或在页面点"刷新"重新扫描）
2. **点击镜像名称**，进入该镜像的详细配置页
3. 勾选/开启 **设置为默认启动文件**
   效果：待装机器进入 PXE 菜单后**自动**选择该镜像，无需人工选 ISO
4. 在 **自动安装脚本** 区域点 **添加自动安装脚本**，选择 `iso` 目录中的 `open-euler.cfg`
   添加成功后，脚本条目右侧会生成一个**编号**（如 `1`）
5. 在 **默认自动启动编号** 中填写上一步生成的**编号**（如 `1`）
   效果：待装机器选中该镜像后，自动套用这个脚本，不再弹出脚本选择界面
6. 将 **脚本选择超时时间** 设为 **`3`（秒）**
7. 保存配置

> 三项联动关系：**默认启动文件**决定"自动选哪个镜像"，**默认自动启动编号**决定"自动用哪个脚本"，**脚本超时 3 秒**决定"多久没人工干预就自动继续"。三者配齐，才是真正的全自动——待装机器开机后一路无人值守，直接进入 openEuler 安装。

### 3.5 本章检查清单

- [ ] 参数配置：绑定网卡为 `192.168.88.10`，DHCP 模式为 Internal
- [ ] 参数配置：地址池 `192.168.88.200 ~ 192.168.88.220`，掩码 `255.255.255.0`，网关留空
- [ ] 启动信息：服务器 IP `192.168.88.10` **不在**起始/结束 IP 之间
- [ ] 参数配置：系统启动密码已清空
- [ ] 参数配置：默认超时 = `5`
- [ ] 镜像管理：ISO 已被识别并出现在列表
- [ ] 镜像详情：已设置为默认启动文件
- [ ] 镜像详情：已添加 `open-euler.cfg`，并记录其编号
- [ ] 镜像详情：默认自动启动编号已填写该编号
- [ ] 镜像详情：脚本选择超时时间 = `3`
- [ ] 全部配置已点保存（未保存等于没配）

## 四、待装机器启动项设置

> 本机 BIOS 为 American Megatrends **Aptio Setup Utility**（AMI BIOS）。其他品牌 BIOS 的菜单路径可能略有差异，但选项名称基本一致。

**开始前确认：**
- 待装机器网线已接到交换机（与中心机同一台）
- 中心机 iVentoy 已启动，状态显示"运行中"

### 4.1 开启网络栈与 IPv4 PXE

路径：`Advanced` → `Network Stack Configuration`

| 选项 | 设置值 | 说明 |
|---|---|---|
| Network Stack | **Enabled** | 网络栈总开关，关闭则完全没有 PXE 选项 |
| Ipv4 PXE Support | **Enabled** | 关键项，不开就没有 IPv4 PXE 启动项 |
| Ipv4 HTTP Support | Disabled | 走 PXE 不需要 HTTP Boot |
| Ipv6 PXE Support | Disabled | 无 IPv6 环境，关闭 |
| Ipv6 HTTP Support | Disabled | 同上 |
| IPSEC Certificate | Enabled | 保持默认 |
| PXE boot wait time | 5 | PXE 等待秒数，5 秒足够 |
| Media detect count | 3 | 保持默认 |

### 4.2 CSM 与 Option ROM 设置

路径：`Advanced` → `CSM Configuration`

| 选项 | 设置值 | 说明 |
|---|---|---|
| CSM Support | **Enabled** | 兼容模块开关，保持启用 |
| CSM16 Module Version | N/A | 只读项，提示 reset required 属正常 |
| GateA20 Active | Upon Request | 保持默认 |
| INT19 Trap Response | Immediate | 保持默认 |
| HDD Connection Order | Adjust | 保持默认 |
| Option ROM execution → Lan BootROM | **UEFI** | 关键项，必须是 UEFI，否则网卡不暴露 UEFI PXE 启动项 |
| Option ROM execution → Storage | UEFI | 保持 UEFI |
| Option ROM execution → Video | UEFI | 保持 UEFI |
| Option ROM execution → Other PCI devices | UEFI | 保持 UEFI |

> 关键只有两项：`Network Stack` 与 `Ipv4 PXE Support` 必须 Enabled，`Lan BootROM` 必须 UEFI。其余保持默认即可。

### 4.3 第一启动项改为网络

1. 按 `→` 切到 **Boot** 页
2. 找到 `Boot Option #1`（或 Boot Option Priorities 的第一项）
3. 回车，选择网络启动项，名称形如 `UEFI: PXE IP4 Realtek PCIe GbE Family Controller`（网卡型号因机器而异）
4. 若列表里没有 PXE 项：回到 4.1 检查 `Ipv4 PXE Support` 是否 Enabled，改完保存后重启再进 BIOS 查看
5. 按 `F10` → 确认 `Save configuration and reset?` 选 **Yes**

> 部分主板把 PXE 项放在 `Save & Exit` 页的 `Boot Override` 里，可一次性从网络启动，但不改默认顺序。批量装机建议改 `Boot Option #1`，避免每台都要手按。

### 4.4 预期现象

保存重启后，屏幕应出现：

```
Checking Media Presence......
>>Start PXE over IPv4 on MAC: xx:xx:xx:xx:xx:xx
```

随后进入 iVentoy 的启动菜单，自动加载 `open-euler.cfg` 对应的 ISO。

若无 `Start PXE over IPv4` 字样，说明 BIOS 层未放行网络启动，回 4.1 / 4.2 检查。

### 4.5 本章检查清单

- [ ] Advanced → Network Stack = `Enabled`
- [ ] Advanced → Network Stack → Ipv4 PXE Support = `Enabled`
- [ ] Advanced → CSM Configuration → Lan BootROM = `UEFI`
- [ ] Boot → Boot Option #1 = 网络/PXE 项
- [ ] 已 `F10` 保存并重启
- [ ] 开机能看到 `Start PXE over IPv4` 提示

> 装完系统后记得把 `Boot Option #1` 改回硬盘（`UEFI: <硬盘型号>`），否则每次开机都会先尝试 PXE。

## 五、启动服务与安装验证

### 5.1 自动化链路总览

配齐前四章后，整条链路无人值守：

```
待装机器开机
   ↓  BIOS 从网络启动
iVentoy 分配 IP（192.168.88.200~220）+ TFTP 下发引导文件
   ↓
iVentoy 启动菜单（默认超时 5 秒，不操作自动进入）
   ↓
自动选中默认启动文件（openEuler ISO）
   ↓
脚本选择超时 3 秒，自动套用 open-euler.cfg
   ↓
Anaconda 读取 ks：自动分区 → 自动装包 → 自动 %post
   ↓
安装完成，自动重启（ks 中 reboot）
   ↓
首次启动执行 firstboot-nic（网卡转 DHCP）、firstboot-resize（根分区扩容）
```

**全程无需键盘操作。** 唯一的人工动作只有两个：中心机点一次绿色开始按钮，待装机器按一次电源键。

### 5.2 中心机：启动 iVentoy 服务

1. 右键 `iventoy.exe` → **以管理员身份运行**
2. 浏览器打开 `http://127.0.0.1:26000`
3. 按 5.2.1 核对配置，无误后点 **绿色开始按钮**
4. 状态栏显示 **运行中** 即可

#### 5.2.1 启动前核对

| 项目 | 正确值 |
|---|---|
| 绑定网卡 | 有线网卡，IP `192.168.88.10` |
| DHCP 模式 | Internal |
| 地址池 | `192.168.88.200 ~ 192.168.88.220` |
| 默认超时 | `5` 秒 |
| 镜像管理 | ISO 已在列表，且设为**默认启动文件** |
| 默认自动启动编号 | 已填写 ks 的编号 |
| 脚本选择超时 | `3` 秒 |

> 漏掉"默认启动文件"或"默认自动启动编号"任意一项，机器仍会停在菜单等人工选择，全自动就断在这里。

### 5.3 待装机器：开机即自动

1. 确认网线接在交换机上，交换机另一端接中心机
2. 按电源键开机，**之后不要碰键盘**
3. 屏幕依次出现：

```
Checking Media Presence......
>>Start PXE over IPv4 on MAC: xx:xx:xx:xx:xx:xx
```

4. 进入 iVentoy 菜单后**静置 5 秒**，自动选中默认镜像
5. 再等 **3 秒**，自动套用 `open-euler.cfg`
6. 进入 Anaconda 自动分区、装包，全程无需干预

### 5.4 过程观察点

| 阶段 | 待装机器屏幕 | iVentoy 界面 | 正常表现 |
|---|---|---|---|
| PXE 取地址 | `Start PXE over IPv4` | Clients 新增一条，IP 为 `192.168.88.2xx` | 几秒内完成 |
| 引导菜单 | iVentoy 镜像列表 | 客户端状态 Booting | 5 秒倒计时 |
| 加载内核/ISO | 滚动加载信息 | 显示传输进度 | 百兆网络约数分钟，正常 |
| Anaconda 安装 | 图形安装界面 + 进度 | 客户端保持在线 | 分区、装包自动进行 |
| 安装完成 | 自动重启 | 客户端离线 | 无需手动点"重启" |

> ks 首行是 `graphical`，安装过程会进入图形界面。若待装机器无独显但主板有板载显示输出，可正常显示；若接的是无显示器的机架服务器，建议把 ks 首行改为 `text`，避免图形界面初始化失败。

### 5.5 安装完成验证

待机器自动重启后，在控制台或 SSH 登录：

```
账号：root
密码：root123
```

> 密码以当前使用的 `open-euler-standard.cfg` 中 `rootpw root123` 为准。若沿用第二章的加密哈希版本，则密码为 `123456`。

#### 5.5.1 目标包校验（一键）

```bash
for p in tar gzip rsync libseccomp chrony vim-enhanced bash-completion nfs-utils tree nmap; do
  rpm -q "$p" >/dev/null 2>&1 && echo "OK   $p" || echo "MISS $p"
done
```

预期 10 行全部为 `OK`。若 `nfs-utils` 为 `MISS`，说明 ks 的 `%packages` 段没写它（它在 standard 组里是 Optional，不会自动装）。

#### 5.5.2 系统状态校验

```bash
getenforce                      # 预期 Disabled
systemctl is-enabled chronyd    # 预期 enabled
systemctl is-enabled sshd       # 预期 enabled
firewall-cmd --list-services    # 预期 ssh
uname -r                        # 预期 5.10.0-xxx.oe2403sp2 内核
```

#### 5.5.3 首次启动脚本校验

```bash
systemctl status firstboot-nic --no-pager -l
systemctl status firstboot-resize --no-pager -l
ls -l /etc/firstboot-nic.ok /etc/firstboot-resize.ok
ip -4 addr show | grep inet
df -h /
```

| 检查点 | 预期 |
|---|---|
| `firstboot-nic.service` | `active (exited)`，网卡已转为 DHCP 连接 |
| `firstboot-resize.service` | `active (exited)`，根分区占满整块磁盘 |
| `ip -4 addr` | 网卡获得 `192.168.88.2xx` 地址（iVentoy 地址池分配） |
| `df -h /` | 根分区容量接近整块磁盘，不是初始的小分区 |

> 装完系统后网卡仍从 iVentoy 的 Internal DHCP 拿地址，所以**验证期间中心机的 iVentoy 要保持运行**；否则待装机器重启后拿不到 IP。

### 5.6 全自动验收清单

- [ ] 中心机 iVentoy 状态为"运行中"
- [ ] 待装机器未按任何键，自动出现 `Start PXE over IPv4`
- [ ] 5 秒倒计时后自动选中默认镜像
- [ ] 3 秒后自动套用 `open-euler.cfg`
- [ ] Anaconda 自动分区、自动装包，全程无人工干预
- [ ] 安装完成自动重启，未停在"请取出安装介质"之类提示
- [ ] `root / root123` 可登录
- [ ] 10 个目标包校验全部 `OK`
- [ ] `firstboot-nic.service` 生效，网卡拿到 DHCP 地址
- [ ] `firstboot-resize.service` 生效，根分区已扩容
- [ ] `getenforce` 返回 `Disabled`
- [ ] 防火墙仅放行 `ssh`
- [ ] 验收后把 BIOS 第一启动项改回硬盘

## 六、常见问题与坑点

### 6.1 【最重要】装完立即拔网线，防止重复安装

**现象**：系统装好、机器自动重启后，又进入 PXE 菜单，然后**重新分区、重新安装一遍**，循环往复，刚装好的系统被一次次清空。

**原因**：三个条件同时成立，重装就是必然的：

| 条件 | 本章之前的状态 |
|---|---|
| BIOS 第一启动项仍是网络 | 第四章改的，装完没改回来 |
| iVentoy 仍在运行 | 中心机一直开着 |
| 默认启动文件 + 默认自动启动编号已配 | 第三章为全自动配好的 |

机器一重启，BIOS 又走 PXE → iVentoy 菜单 5 秒自动选镜像 → 3 秒自动套 ks → `clearpart --all` 全盘重来。

**处理（必须记住）**：

> 待装机器**自动重启的那一刻**——听到主板"滴"的一声，或屏幕刚出现重启/厂商 Logo——**立刻拔掉插在交换机上的网线**。

拔线后网络启动失败，BIOS 自动落到第二启动项（硬盘），系统正常从本地引导。装完确认系统能正常进桌面/登录后，再把网线插回去。

**三种防重装手段对比**：

| 手段 | 操作 | 可靠性 | 适用场景 |
|---|---|---|---|
| **拔网线** | 重启瞬间拔线，进系统后再插回 | 高，最直接 | 单台现场装机，推荐 |
| 改 BIOS 启动项 | 重启前进 BIOS 把 `Boot Option #1` 改回硬盘 | 高，但要抢时间进 BIOS | 有条件进 BIOS 时 |
| 停 iVentoy | 中心机点红色停止按钮 | 中，多台并行时会影响其他机器 | 全部机器都装完时 |

**注意**：拔网线只影响本次引导。系统装好后再插回网线，`firstboot-nic` 会重新走 DHCP 拿地址，不影响使用。

### 6.2 排查速查表

| 现象 | 可能原因 | 处理 |
|---|---|---|
| 看不到 `Start PXE over IPv4` | Network Stack 或 Ipv4 PXE 未启用；Lan BootROM 不是 UEFI | 回第四章 4.1 / 4.2 检查 |
| 卡在 `DHCP...` 拿不到 IP | iVentoy 未启动；选错网卡；防火墙拦截 UDP 67/68 | 确认 iVentoy"运行中"、绑定的是有线网卡、防火墙已关 |
| 进了 iVentoy 菜单但停住不动 | 默认启动文件未设，或默认自动启动编号未填 | 回第三章 3.4 补齐并保存 |
| 菜单自动进了，但没套脚本、变手动安装 | 脚本选择超时未设，或编号填错 | 回第三章设 `3` 秒并核对编号 |
| 装完又自动重装 | BIOS 仍从网络启动 | 见 6.1，立即拔网线，再改 BIOS |
| 校验时 `nfs-utils` 为 `MISS` | 它在 standard 组是 Optional，不会自动装 | ks 的 `%packages` 里加一行 `nfs-utils` |
| ks 里写了 `nc` 但没装上 | `nc` 不是有效包名 | 改成 `nmap`（`/usr/bin/nc` 由 nmap 提供） |
| 安装卡在图形界面黑屏 | `graphical` 模式需要显示输出 | 无显示器机器把 ks 首行改 `text` |
| 装完 SSH 连不上 | sshd 未启动，或 root 未允许登录 | 控制台登录后检查 `%post` 是否完整执行 |
| 网卡没有 IP | `firstboot-nic` 未执行，或 iVentoy 已停 | 检查 `systemctl status firstboot-nic`，确认 iVentoy 运行 |
| 根分区仍是几十 G | `firstboot-resize` 未执行 | 检查 `systemctl status firstboot-resize` 及 `/etc/firstboot-resize.ok` |
| 安装极慢 | 百兆交换机带宽限制 | 正常现象，百兆实测约 11 MB/s，加载 ISO 需数分钟 |

### 6.3 kickstart 已知坑点

| 坑 | 说明 | 正确做法 |
|---|---|---|
| 包名写 `nc` | openEuler 24.03 无此包，`dnf info nc` 报 `No matching Packages` | 写 `nmap` |
| 包名写 `vim` | 实际装的是 vim-enhanced，命令可用 | 可保留，或明确写 `vim-enhanced` |
| `nfs-utils` 不自动装 | 在 core / standard 组里都是 Optional | `%packages` 中显式写 `nfs-utils` |
| `%post` 里 `systemctl` 报错 | Anaconda 的 `%post` 运行在 chroot，无 systemd | 配置写入即可，重启后自动生效；不需要在 `%post` 里 restart |
| `rootpw` 明文密码 | `rootpw root123` 合法，但需注意明文泄露风险 | 内网调试可用，生产环境改加密哈希 |
| `url` 写死 IP | `$$VT_IMG_PMD5_HTTP_URL$$` 是 iVentoy 变量，不要替换成固定 URL | 保持变量原样 |

### 6.4 本章检查清单

- [ ] 已牢记：听到"滴"声或看到重启，**立刻拔网线**
- [ ] 装完系统、确认能正常登录后，再把网线插回
- [ ] 已把 BIOS `Boot Option #1` 改回硬盘
- [ ] ks 的 `%packages` 已含 `nfs-utils`，包名用 `nmap` 而非 `nc`
- [ ] 无显示器的机器已把 ks 首行改为 `text`
- [ ] 遇到问题时先对照 6.2 速查表逐项排除

## 七、附录：ks.cfg 参考（待补充）
