Small Enterprise Branch Network: VLANs, Inter-VLAN Routing, DHCP & NAT Overload


📌 Project Overview

This repository contains a Cisco Packet Tracer lab simulating a segmented small enterprise branch network. The architecture isolates traffic across three internal departments (HR, IT, and Sales) using VLANs, enables cross-departmental communication via Router-on-a-Stick, automates IP addressing with DHCP, and provides outbound internet connectivity using NAT Overload (PAT).

🛠️ Technologies & Skills Demonstrated

• Layer 2 Switching: VLAN creation, Access port assignment, and 802.1Q Trunking.
• Inter-VLAN Routing: Sub-interface configuration and 802.1Q encapsulation (Router-on-a-Stick).
• Network Services: Cisco IOS DHCP server pools and excluded address management.
• WAN & Address Translation: Port Address Translation (PAT / NAT Overload) using Standard Access Control Lists (ACLs).
• Network Verification: End-to-end ICMP connectivity testing and NAT translation table inspection.

📊 IP Addressing & VLAN Plan


| Department | VLAN ID | Subnet | Router Sub-Interface (Gateway) | Switch Port |
| :--- | :--- | :--- | :--- | :--- |
| **HR** | VLAN 10 | `192.168.10.0/24` | `Gi0/0.10` (`192.168.10.1`) | `Fa0/1` |
| **IT** | VLAN 20 | `192.168.20.0/24` | `Gi0/0.20` (`192.168.20.1`) | `Fa0/2` |
| **Sales** | VLAN 30 | `192.168.30.0/24` | `Gi0/0.30` (`192.168.30.1`) | `Fa0/3` |
| **ISP / WAN** | N/A | `203.0.113.0/30` | `Gi0/1` (`203.0.113.1`) | External Server (`203.0.113.2`) |




🏗️ Topology & Hardware Specifications

• 1x Branch Gateway Router: Cisco 2911
• 1x Core Access Switch: Cisco 2960-24TT
• 3x Departmental Endpoints: PC-PT (Representing HR, IT, and Sales)
• 1x External ISP Server: Server-PT (Simulating external internet access)

Physical Cabling

• PC0 (HR) Fa0 ➔ Switch Fa0/1 (Copper Straight-Through)
• PC1 (IT) Fa0 ➔ Switch Fa0/2 (Copper Straight-Through)
• PC2 (Sales) Fa0 ➔ Switch Fa0/3 (Copper Straight-Through)
• Switch Gi0/1 ➔ Router Gi0/0 (Copper Straight-Through)
• Router Gi0/1 ➔ External Server Fa0 (Copper Straight-Through)

⚙️ Key Configuration Highlights

1. Switch Segmentation: Configured VLANs 10, 20, and 30 on the Cisco 2960. Assigned ports Fa0/1–Fa0/3 as static access ports and configured Gi0/1 as an 802.1Q trunk.
2. Inter-VLAN Routing: Enabled Gi0/0 on the Cisco 2911 and configured sub-interfaces (Gi0/0.10, Gi0/0.20, Gi0/0.30) with encapsulation dot1Q matching each VLAN ID.
3. Dynamic Host Configuration: Created HR_POOL, IT_POOL, and SALES_POOL on the branch router to dynamically distribute IPv4 addresses, subnet masks, and default gateways.
4. NAT Overload (PAT): Configured Gi0/0 sub-interfaces as ip nat inside and Gi0/1 as ip nat outside. Matched internal 192.168.x.x subnets via a standard ACL and overloaded them onto the Gi0/1 public WAN IP (203.0.113.1).

✅ Verification & Testing

All connectivity milestones were verified prior to exporting configurations:
• DHCP Lease Verification: Confirmed all three departmental PCs successfully pulled valid IP addresses from their respective subnets.
• Inter-VLAN Ping: Verified successful ICMP replies between PC0 (192.168.10.x), PC1 (192.168.20.x), and PC2 (192.168.30.x).
• WAN / NAT Translation: Verified outbound pings from all internal PCs to the External Server (203.0.113.2) and confirmed active inside-to-outside port translations via show ip nat translations.

📂 Repository Structure

Show Code
Download diagram SVG
