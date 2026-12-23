[中文](README.md) | English

# Troubleshooting Notes: Windows Infinite Reboot (Boot Loop)

## Scope and General Principle

Leftover files from a normal user-mode application usually cause feature malfunctions, not a "spinning dots → automatic restart" boot loop. Infinite reboots are almost always caused by **drivers or components loaded early by the kernel and sitting on a critical startup path**, and in practice they fall into two categories:

| Category | Components involved | Typical triggers |
| --- | --- | --- |
| Network adapter | Winsock NSP/LSP, NDIS filter drivers, virtual network adapter drivers | Deleting the files of Bonjour, VPNs, accelerators, virtual machines, packet capture or security software directly, leaving registry entries behind while the DLL / `.sys` is gone |
| Graphics card | Kernel-mode display driver | Failed driver update, version incompatibility, or leftover uninstall state causing a crash and reboot when the display driver loads or the login screen appears |

Both share the same root pattern: **the registry or service entry still exists, but the driver file it points to is missing**, so loading fails during startup and the system crashes and restarts repeatedly during initialization.

## General Troubleshooting Approach

### 1. Narrow it down by when the reboot occurs

- **Reboots during the spinning-dots startup phase**: suspect the network stack first (network protocol stack / NDIS filter drivers), occasionally a storage controller driver.
- **Reboots at the login screen or after reaching the desktop**: suspect the graphics driver first, then user-mode startup items.

### 2. Get into a recovery environment

- **Safe Mode works**: uninstall/roll back the driver directly, or reset the network stack.
- **Even Safe Mode fails**: open Command Prompt from WinRE / installation media to edit the registry or remove drivers offline.

### 3. Fix by category

#### Network adapter

Start by resetting the network protocol stack:

```bat
netsh winsock reset
netsh int ip reset
```

If that does not help, check for and remove leftover third-party filter drivers. Offline from WinRE (the system drive letter may not be `C:` — substitute the actual letter; get `oemXX.inf` from the query output):

```bat
dism /Image:C:\ /Get-Drivers
dism /Image:C:\ /Remove-Driver /Driver:oemXX.inf
```

You can also enumerate and remove drivers online from Safe Mode:

```bat
pnputil /enum-drivers
pnputil /delete-driver oemXX.inf /uninstall /force
```

If the Winsock registry keys themselves are corrupted and you cannot boot into Windows, see the Bonjour case below for offline cleanup.

#### Graphics card

- Boot into Safe Mode and uninstall or roll back the most recently updated graphics driver.
- Alternatively, use DDU in Safe Mode to remove it completely, then reinstall a stable version.
- If you cannot enter Safe Mode, use `dism /Image:C:\ /Get-Drivers` in WinRE to find the matching `oemXX.inf` and delete the driver offline.

## Case Study: Infinite Reboot After Uninstalling Bonjour

### Symptoms

After uninstalling Bonjour, the PC enters an infinite reboot loop.

### Root Cause

Bonjour registers itself with Winsock as a Namespace Service Provider (NSP). When its files are deleted directly, the Winsock catalog still holds an entry pointing to it. On startup, the system loads the network namespace chain, finds the corresponding DLL missing, and network/service initialization fails — resulting in spinning dots followed by repeated restarts.

### Fix

> Step 1 requires editing the registry offline: boot to Command Prompt via WinRE / installation media and load the offline `SYSTEM` hive. Back up the registry before making changes.

#### 1. Back up and delete the corrupted Winsock registry keys offline

```bat
reg load HKLM\OFF C:\Windows\System32\config\SYSTEM
reg copy "HKLM\OFF\CurrentControlSet\Services\WinSock2" "HKLM\OFF\CurrentControlSet\Services\WinSock2_bak" /s /f
reg copy "HKLM\OFF\CurrentControlSet\Services\WinSock" "HKLM\OFF\CurrentControlSet\Services\WinSock_bak" /s /f
reg delete "HKLM\OFF\CurrentControlSet\Services\WinSock2" /f
reg delete "HKLM\OFF\CurrentControlSet\Services\WinSock" /f
reg unload HKLM\OFF
```

#### 2. Reboot into Windows, restore the backups, and reset Winsock

```bat
reg copy "HKLM\SYSTEM\CurrentControlSet\Services\WinSock2_bak" "HKLM\SYSTEM\CurrentControlSet\Services\WinSock2" /s /f
reg copy "HKLM\SYSTEM\CurrentControlSet\Services\WinSock_bak" "HKLM\SYSTEM\CurrentControlSet\Services\WinSock" /s /f
netsh winsock reset
```

#### 3. Reboot again

Restart the computer for the Winsock reset to take effect.

## Prevention

- When uninstalling programs that install kernel/network components (Bonjour, VPNs, virtual machines, packet capture and security software), use their built-in uninstaller rather than deleting the installation folder manually.
- Create a system restore point before updating a graphics driver; if something goes wrong, roll back first instead of repeatedly forcing a reinstall.
