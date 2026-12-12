# Network Fundamentals & Home Lab Summary

## 1. Overview
This 1-page summary covers the network setup, addressing, routing behavior, and connectivity verification for my Week 1 home lab running **Oracle VM VirtualBox** on a **Windows 11** host with a **Kali Linux** guest VM (`kali-linux-2025.4-virtualbox-amd64`).

## 2. Virtualization & Network Adapter Setup
- **Hypervisor Role:** VirtualBox virtualizes hardware resources (2 CPUs, 2048 MB RAM, 80.09 GB VDI disk) and provides a virtual network interface (`eth0`) to the Kali Linux guest.
- **Adapter Mode (`NAT`):** Adapter 1 uses `Intel PRO/1000 MT Desktop (82540EM)` attached to **NAT** with virtual cable connected and MAC address `08:00:27:63:B0:05` (VirtualBox's `08:00:27` OUI prefix).
- **Security & Isolation Behavior:** NAT places the guest on VirtualBox's internal `10.0.2.0/24` network behind a virtual NAT engine/gateway (`10.0.2.2`). Outbound connections from Kali are translated through the Windows 11 host network connection, while direct inbound access from the external LAN to the VM is blocked by default unless port forwarding is configured.

## 3. Addressing & Routing Table Findings

### Interface Addressing (`ip a`)
- **`lo` (Loopback):** `127.0.0.1/8` (IPv4) and `::1/128` (IPv6), state `UNKNOWN` / loopback — confirms local TCP/IP stack loopback functionality inside the VM.
- **`eth0` (Ethernet):** State `UP`, MTU `1500`, MAC `08:00:27:63:b0:05`, dynamically assigned IPv4 address **`10.0.2.15/24`** (broadcast `10.0.2.255`) via DHCP, along with link-local IPv6 `fe80::7e6a:5be0:c6d7:efd9/64` and dynamic IPv6 `fd17:625c:f037:2:bdf1:d747:7bde:6c3a/64`.

### Routing Table (`ip r`)
- **Default Route:** `default via 10.0.2.2 dev eth0 proto dhcp src 10.0.2.15 metric 100` — sends all traffic outside the local subnet to VirtualBox's virtual gateway at `10.0.2.2`.
- **Subnet Route:** `10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.15 metric 100` — defines direct Layer 2/Layer 3 reachability within the `10.0.2.0/24` virtual subnet.

## 4. Reachability & Diagnostic Results
- **External IPv4 Reachability (`ping -c 4 8.8.8.8`):** Sent 4 ICMP echo requests and received 4 replies (**`0% packet loss`**), with round-trip times ranging from `71.867 ms` to `98.774 ms` (`avg 88.113 ms`). This confirms that outbound packets leave `eth0`, traverse the `10.0.2.2` NAT gateway and Windows 11 host network path to `8.8.8.8`, and return cleanly.
- **Domain Name Resolution Note:** In the capture set, `ping -c 4 8.8.8.8` verified direct IP reachability; running `ping -c 4 kali.org` (or `nslookup kali.org`) alongside it provides explicit proof of DNS hostname-to-IP resolution.

## 5. Future Lab Expansion
When adding Ubuntu and Windows VMs for multi-machine exercises, I can keep NAT for internet access/updates and add a **NAT Network** or **Host-Only** adapter so guest VMs can communicate with each other in a controlled lab segment.