中文 | [English](README.en.md)

# 故障分享：Windows 无限重启（启动循环）

## 适用范围与基本规律

普通用户态应用卸载残留一般只会造成功能异常，不会让系统陷入「开机转圈 → 自动重启」的启动循环。能触发无限重启的，基本只有**在启动早期被内核加载、且位于关键路径上的驱动/组件**，实际中集中在两类：

| 类别 | 涉及组件 | 典型诱因 |
| --- | --- | --- |
| 网卡 | Winsock NSP/LSP、NDIS 筛选驱动、虚拟网卡驱动 | 直接删除 Bonjour、VPN、加速器、虚拟机、抓包/安全软件的文件，注册表项残留而 DLL / `.sys` 已丢失 |
| 显卡 | 内核模式显示驱动 | 驱动更新失败、版本不兼容、卸载残留，导致加载显示驱动或进入登录界面时崩溃重启 |

两类问题的共同点：**注册表或服务条目仍在，但指向的驱动文件已不存在**，系统启动时加载失败，进而在初始化阶段崩溃并反复重启。

## 通用排查思路

### 1. 按重启发生的时机定位

- **开机转圈阶段即重启**：优先怀疑网卡（网络协议栈 / NDIS 筛选驱动），少数为存储控制器驱动。
- **到登录界面或进入桌面后重启**：优先怀疑显卡驱动，其次是用户态自启动项。

### 2. 进入恢复环境

- **能进安全模式**：直接卸载/回滚驱动，或重置网络栈。
- **安全模式也进不去**：通过 WinRE / 安装介质进入命令提示符，离线操作注册表或删除驱动。

### 3. 分类处理

#### 网卡类

先尝试重置网络协议栈：

```bat
netsh winsock reset
netsh int ip reset
```

若无效，检查并移除残留的第三方筛选驱动。WinRE 下离线操作（系统盘符不一定是 `C:`，按实际盘符替换；`oemXX.inf` 取自查询结果）：

```bat
dism /Image:C:\ /Get-Drivers
dism /Image:C:\ /Remove-Driver /Driver:oemXX.inf
```

在安全模式下也可以在线枚举并删除：

```bat
pnputil /enum-drivers
pnputil /delete-driver oemXX.inf /uninstall /force
```

Winsock 注册表项本身损坏、无法进入系统时的离线清理方法见下方 Bonjour 案例。

#### 显卡类

- 进入安全模式，卸载或回滚最近更新的显卡驱动；
- 也可用 DDU 在安全模式下彻底清除后重装稳定版驱动；
- 无法进入安全模式时，同样可在 WinRE 中用 `dism /Image:C:\ /Get-Drivers` 找到对应 `oemXX.inf` 并离线删除。

## 典型案例：卸载 Bonjour 导致电脑无限重启

### 现象

卸载 Bonjour 后，电脑陷入无限重启循环。

### 原因分析

Bonjour 会将自身注册为 Winsock 的「命名空间提供程序（NSP）」。直接删除程序文件后，Winsock 目录中仍保留指向它的条目；系统启动时加载网络命名空间链，发现对应的 DLL 已缺失，导致网络/服务初始化失败，从而出现转圈后反复重启。

### 处理步骤

> 第一步需要离线修改注册表：通过 WinRE / 系统安装介质进入命令提示符，加载离线 `SYSTEM` 配置单元。操作注册表前建议先做好备份。

#### 1. 离线备份并删除损坏的 Winsock 注册表项

```bat
reg load HKLM\OFF C:\Windows\System32\config\SYSTEM
reg copy "HKLM\OFF\CurrentControlSet\Services\WinSock2" "HKLM\OFF\CurrentControlSet\Services\WinSock2_bak" /s /f
reg copy "HKLM\OFF\CurrentControlSet\Services\WinSock" "HKLM\OFF\CurrentControlSet\Services\WinSock_bak" /s /f
reg delete "HKLM\OFF\CurrentControlSet\Services\WinSock2" /f
reg delete "HKLM\OFF\CurrentControlSet\Services\WinSock" /f
reg unload HKLM\OFF
```

#### 2. 重启进入系统，恢复备份并重置 Winsock

```bat
reg copy "HKLM\SYSTEM\CurrentControlSet\Services\WinSock2_bak" "HKLM\SYSTEM\CurrentControlSet\Services\WinSock2" /s /f
reg copy "HKLM\SYSTEM\CurrentControlSet\Services\WinSock_bak" "HKLM\SYSTEM\CurrentControlSet\Services\WinSock" /s /f
netsh winsock reset
```

#### 3. 再次重启

重启计算机，使 Winsock 重置生效。

## 预防建议

- 卸载带内核/网络组件的程序（Bonjour、VPN、虚拟机、抓包与安全软件）时走自带卸载流程，不要直接删除安装目录。
- 更新显卡驱动前创建系统还原点；出现异常优先回滚，避免反复强制安装。
