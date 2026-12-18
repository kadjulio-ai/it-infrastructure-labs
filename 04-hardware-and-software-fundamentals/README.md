# Lab 04 — Hardware and Software Fundamentals

## Overview

This lab explores fundamental hardware and software concepts through practical system inspection and troubleshooting activities using Windows 11.

The exercises focused on identifying hardware components, understanding operating system configuration, inspecting device drivers, monitoring system performance, and verifying Windows system integrity.

## Lab Environment

- **Computer:** Dell Vostro 3400
- **Operating System:** Windows 11 Pro (64-bit)
- **Processor:** Intel Core i5-1135G7 (11th Generation)
- **Memory:** 16 GB RAM (2 × 8 GB DDR4, 3200 MHz)
- **Storage:** 512 GB SK hynix BC511 NVMe SSD
- **Virtualization:** Oracle VirtualBox

## 1. Hardware Inventory

PowerShell and Windows system management tools were used to collect hardware information.

### CPU

- Intel Core i5-1135G7
- 4 physical cores
- 8 logical processors
- Base frequency: 2.40 GHz

![CPU information](screenshots/cpu-info.png)

### Memory

- Total installed memory: 16 GB
- Configuration: 2 × 8 GB
- Reported speed: 3200 MHz

### Storage

- Device: SK hynix BC511 NVMe SSD
- Capacity: approximately 512 GB
- Media type: SSD
- Health status: Healthy
- Partition style: GPT

The physical SSD contains five partitions, including the Windows system partition, recovery partition, and the C: and D: volumes.

The C: and D: drives are separate volumes on the same physical SSD, not separate physical disks.

## 2. Operating System and Storage Fundamentals

Windows system information and PowerShell commands were used to inspect the operating system and storage configuration.

The exercises covered:

- Windows version and architecture.
- Physical disk identification.
- GPT partition scheme.
- NTFS file systems.
- Partition and volume identification.

These activities helped distinguish physical storage devices from logical partitions and volumes.

## 3. BIOS, UEFI and Boot Process

The system firmware configuration was inspected using System Information and PowerShell.

Results:

- BIOS mode: UEFI
- Secure Boot: Enabled
- Disk partition style: GPT
- Windows Boot Manager executable: `\EFI\Microsoft\Boot\bootmgfw.efi`

The `bcdedit` command was used to inspect Windows Boot Manager configuration.

This exercise demonstrated how UEFI firmware, the EFI System Partition, Windows Boot Manager, and the operating system startup process are related.

## 4. Device Drivers

Device drivers were inspected through Device Manager and PowerShell.

The following hardware components and drivers were identified:

- Intel Iris Xe Graphics
- Intel Wireless-AC 9462
- Realtek PCIe GbE Family Controller
- Realtek Audio components

No warning icons or error indicators were observed in Device Manager during the inspection.

The `Win32_PnPSignedDriver` class was used to retrieve driver names, providers, and version information.

## 5. Windows Event Viewer and Log Analysis

Windows System logs were inspected using PowerShell and the `Get-WinEvent` command.

An installation error involving the Microsoft.YourPhone application package was identified:

- Event ID: 20
- Provider: Microsoft-Windows-WindowsUpdateClient
- Error code: `0x80073D02`

The event was examined to understand how Windows records update-related errors.

The exercise demonstrated that an isolated error event does not necessarily indicate a persistent operating system or hardware problem.

## 6. Performance Monitoring

Windows Task Manager and Resource Monitor were used to inspect system resource consumption.

### Task Manager

The following values were observed during a normal usage session:

| Resource | Observed usage |
|---|---:|
| CPU | 18% |
| Memory | 53% (8.3 GB of 15.7 GB) |
| Disk | 0% |
| GPU | 3% |

### Resource Monitor

The following areas were inspected:

- CPU utilization and processes.
- Process IDs (PIDs) and threads.
- Physical memory allocation.
- Disk read and write activity.

Processes such as `Chrome.exe`, `Explorer.exe`, `MsMpEng.exe`, and `dwm.exe` were identified during memory inspection.

Disk activity was also observed for processes such as `SnippingTool.exe` and `MsMpEng.exe`.

This exercise demonstrated how to identify resource-intensive processes and investigate potential performance bottlenecks.

## 7. Windows System Integrity Verification

Two built-in Windows diagnostic tools were used to inspect system integrity.

### System File Checker (SFC)

Command:

```powershell
sfc /scannow
```

Result:

Windows Resource Protection found corrupted files and successfully repaired them.

The CBS log was subsequently inspected to identify the repaired component.

The log indicated that the following file was repaired:

`C:\Windows\System32\WindowsPowerShell\v1.0\Modules\Appx\pt-BR\Appx.psd1`

### DISM

Command:

```powershell
DISM /Online /Cleanup-Image /ScanHealth
```

Result:

No component store corruption was detected.

This exercise demonstrated the difference between checking protected Windows system files with SFC and inspecting the Windows component store with DISM.

## 8. Key Learnings

Throughout this lab, I practiced:

- Identifying computer hardware and system specifications.
- Inspecting CPU, RAM, storage devices, and partitions.
- Understanding UEFI, GPT, and Secure Boot.
- Identifying and inspecting Windows device drivers.
- Reading Windows system event logs.
- Monitoring CPU, memory, and disk utilization.
- Identifying processes using PIDs.
- Using SFC and DISM to investigate Windows system integrity.

## Conclusion

This lab provided practical experience with Windows hardware and software fundamentals, system monitoring, and basic troubleshooting.

The exercises reinforced the importance of collecting diagnostic information, interpreting system behavior, and using built-in Windows tools before making configuration changes or attempting repairs.
