# 01 — Home Lab Setup & Network Fundamentals

## Objective
Build a virtualized cybersecurity home lab on a Windows 11 host using Oracle VirtualBox, verify network connectivity and routing, and document the environment architecture.

## Lab Environment Specifications
| Component | Configuration |
| :--- | :--- |
| **Host OS** | Windows 11 ([Edition: Home]) |
| **Hypervisor** | Oracle VirtualBox ([Version: 7.2.22]) |
| **Guest VM 1** | Kali Linux ([Release: 2026.3 Rolling]) |
| **Allocated vCPUs** | [2] Cores (100% Execution Cap) |
| **Allocated RAM** | [4096] MB |
| **Virtual Storage** | [40–50] GB (VDI, Dynamically Allocated) |
| **Network Mode** | Adapter 1: NAT (`10.0.2.15/24`) |

> **Scope Note:** The initial build establishes the Windows 11 host and Kali Linux attacker/analysis guest. Additional target VMs (Ubuntu Server and Windows target) are planned for subsequent lab modules.

## Repository Structure
```text
01-home-lab-setup/
├── README.md
├── home-lab-diagram.png
├── network-fundamentals-notes.md
└── screenshots/
    ├── 01-vbox-manager-running.png
    ├── 02-vbox-system-motherboard.png
    ├── 03-vbox-system-processor.png
    ├── 04-vbox-network-adapter1.png
    ├── 05-kali-desktop-terminal.png
    ├── 06-kali-os-kernel.png
    ├── 07-kali-ip-routes.png
    └── 08-kali-ping-dns.png