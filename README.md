# Small Enterprise Branch Network: VLANs, Inter-VLAN Routing, DHCP & NAT Overload

Multi-department Cisco Packet Tracer lab simulating a segmented small enterprise branch network across HR, IT, and Sales using VLANs, Router-on-a-Stick inter-VLAN routing, Cisco IOS DHCP pools, and PAT (NAT overload) for outbound internet access.

![Network Topology](topology.png)

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `Router` (Cisco 2911) | `GigabitEthernet0/0.10` | `192.168.10.1` | `255.255.255.0` | HR gateway (`VLAN 10`, `dot1Q 10`, `nat inside`) |
| `Router` (Cisco 2911) | `GigabitEthernet0/0.20` | `192.168.20.1` | `255.255.255.0` | IT gateway (`VLAN 20`, `dot1Q 20`, `nat inside`) |
| `Router` (Cisco 2911) | `GigabitEthernet0/0.30` | `192.168.30.1` | `255.255.255.0` | Sales gateway (`VLAN 30`, `dot1Q 30`, `nat inside`) |
| `Router` (Cisco 2911) | `GigabitEthernet0/1` | `203.0.113.1` | `255.255.255.252` | ISP / WAN uplink (`nat outside`) |
| `Switch` (Cisco 2960-24TT) | `FastEthernet0/1` | — | — | Static access port (`VLAN 10` — HR) |
| `Switch` (Cisco 2960-24TT) | `FastEthernet0/2` | — | — | Static access port (`VLAN 20` — IT) |
| `Switch` (Cisco 2960-24TT) | `FastEthernet0/3` | — | — | Static access port (`VLAN 30` — Sales) |
| `Switch` (Cisco 2960-24TT) | `GigabitEthernet0/1` | — | — | 802.1Q trunk to `Router` `GigabitEthernet0/0` |
| `PC0` (HR) | `FastEthernet0` | `DHCP` (`192.168.10.x`) | `255.255.255.0` | Default gateway `192.168.10.1` |
| `PC1` (IT) | `FastEthernet0` | `DHCP` (`192.168.20.x`) | `255.255.255.0` | Default gateway `192.168.20.1` |
| `PC2` (Sales) | `FastEthernet0` | `DHCP` (`192.168.30.x`) | `255.255.255.0` | Default gateway `192.168.30.1` |
| `External Server` | `FastEthernet0` | `203.0.113.2` | `255.255.255.252` | Simulated ISP / external server |

## Switching, Routing & NAT Summary

* **VLAN Segmentation & Trunking:** Created `VLAN 10` (HR), `VLAN 20` (IT), and `VLAN 30` (Sales) on the Cisco 2960-24TT, assigned `Fa0/1`–`Fa0/3` as static access ports, and configured `Gi0/1` as an 802.1Q trunk.
* **Inter-VLAN Routing (Router-on-a-Stick):** Configured `Gi0/0.10`, `Gi0/0.20`, and `Gi0/0.30` on the Cisco 2911 with `encapsulation dot1Q` matching each VLAN ID.
* **DHCP Services:** Created `HR_POOL`, `IT_POOL`, and `SALES_POOL` with excluded gateway addresses to assign IPv4 addresses, subnet masks, and default gateways dynamically.
* **PAT (NAT Overload):** Marked `Gi0/0` sub-interfaces as `ip nat inside` and `Gi0/1` as `ip nat outside`, translating internal `192.168.x.x` subnets via a standard ACL onto `203.0.113.1`.

## Files Included

* `enterprise-branch-network.pkt` — Saved Cisco Packet Tracer lab
* `topology.png` — Network topology diagram
* `configs/router-config.txt` — Branch router running configuration
* `configs/switch-config.txt` — Access switch running configuration

## Verification Commands

```text
show vlan brief
show interfaces trunk
show ip dhcp binding
show ip interface brief
show ip nat translations
```
