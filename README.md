# EXP-11-NIP
# EXP-11-NIP: Enterprise Network Design and Topology Creation (Cisco Packet Tracer)
**Course:** 19CS581 – Network Infrastructure and Protocols

## Aim
To design, configure, and verify three enterprise-level network topologies (minimum 30 nodes each) in **Cisco Packet Tracer**, implementing IEEE 802.1Q VLAN segmentation with Inter-VLAN routing, static IPv4 routing across branch offices, and a three-tier enterprise hierarchy with centralized DHCP and a Server Farm.

---

## Topologies Summary

| Part | Topology Scenario | Routing & Switching Technologies | Node Breakdown (Total) |
| :--- | :--- | :--- | :--- |
| **Part 1** | **Campus LAN** | IEEE 802.1Q VLAN Segmentation & Router-on-a-Stick Inter-VLAN Routing | 3 Routers + 6 Switches + 20 PCs + 1 Server (**30 Nodes**) |
| **Part 2** | **Branch Office Network** | Point-to-Point `/30` WAN Links & Deterministic Static IPv4 Routing (`ip route`) | 3 Routers + 6 Switches + 20 PCs + 1 Server (**30 Nodes**) |
| **Part 3** | **Multi-Layer Enterprise** | 3-Tier Core/Distribution/Access + Centralized DHCP & Server Farm | 3 Routers + 8 Switches + 17 PCs + 3 Servers (**31 Nodes**) |

---

## Part 1 – Campus LAN Topology (Inter-VLAN Routing – 30 Nodes)
* **Design:** Segments traffic into **VLAN 10 (Admin – `192.168.10.0/24`)**, **VLAN 20 (Faculty – `192.168.20.0/24`)**, and **VLAN 30 (Student/Server – `192.168.30.0/24`)**. `Router0` performs Inter-VLAN routing via 802.1Q subinterfaces (`Gig0/0.10`, `Gig0/0.20`, `Gig0/0.30`) trunked to `Switch0`.
* **Verification:** `show ip interface brief` confirms all subinterfaces `up/up`; `ping` and `tracert` from `192.168.10.2` (VLAN 10) to `192.168.30.6` (VLAN 30 Server) succeed with `0%` packet loss.

```ios
! Router0 (Inter-VLAN Routing) & Switch0/Switch1 Configuration
enable
configure terminal
hostname Router0
interface gigabitEthernet 0/0
 no shutdown
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface gigabitEthernet 0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
ip route 10.0.23.0 255.255.255.252 10.0.12.2
end
write memory
