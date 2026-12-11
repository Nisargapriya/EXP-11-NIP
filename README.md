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

    ! Router0 (Inter-VLAN Routing) Configuration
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

---

## Part 2 – Branch Office Network (Static Routing – 30 Nodes)
* **Design:** Connects Headquarters (`HQ-R1`, `172.16.1.0/24`) to Branch A (`BR1-R2`, `172.16.2.0/24`) and Branch B (`BR2-R3`, `172.16.3.0/24`) over `/30` transit links (`10.10.1.0/30` and `10.10.2.0/30`) using static routes (`ip route`).
* **Verification:** `show ip route static` on `HQ-R1` displays static routes to both branch LANs; `tracert` from Branch A (`172.16.2.2`) to Branch B (`172.16.3.5`) traverses `172.16.2.1 -> 10.10.1.1 -> 10.10.2.2 -> 172.16.3.5`.

    ! HQ-R1, BR1-R2, and BR2-R3 Static Routing Configuration
    enable
    configure terminal
    hostname HQ-R1
    interface gigabitEthernet 0/0
     ip address 172.16.1.1 255.255.255.0
     no shutdown
    interface gigabitEthernet 0/1
     ip address 10.10.1.1 255.255.255.252
     no shutdown
    interface gigabitEthernet 0/2
     ip address 10.10.2.1 255.255.255.252
     no shutdown
    ip route 172.16.2.0 255.255.255.0 10.10.1.2
    ip route 172.16.3.0 255.255.255.0 10.10.2.2
    end
    write memory

---

## Part 3 – Multi-Layer Enterprise Topology (DHCP & Server Farm – 31 Nodes)
* **Design:** Three-tier Core (`CORE-R1`), Distribution (`DIST-R2`, `DIST-R3`), and Access (`ACC-SW1`–`ACC-SW4`) hierarchy serving 17 DHCP-enabled workstations (`192.168.101.0/24` and `192.168.102.0/24`) and a centralized **Server Farm (`192.168.100.0/24`)** hosting DHCP (`.10`), DNS (`.11`), and Web/HTTP (`.12`) servers.
* **Verification:** `show ip dhcp binding` confirms automatic IPv4 lease assignment via `ip helper-address` relays, with verified reachability to `192.168.100.12`.

    ! CORE-R1 Centralized DHCP Pools & DIST-R2 IP Helper Configuration
    enable
    configure terminal
    hostname CORE-R1
    ip dhcp excluded-address 192.168.101.1 192.168.101.10
    ip dhcp excluded-address 192.168.102.1 192.168.102.10
    ip dhcp pool DEPT_A_POOL
     network 192.168.101.0 255.255.255.0
     default-router 192.168.101.1
     dns-server 192.168.100.11
    ip dhcp pool DEPT_B_POOL
     network 192.168.102.0 255.255.255.0
     default-router 192.168.102.1
     dns-server 192.168.100.11
    exit
    ip route 192.168.101.0 255.255.255.0 10.20.1.2
    ip route 192.168.102.0 255.255.255.0 10.20.2.2
    end
    write memory

---

## Result
Three enterprise network topologies (Campus LAN, Branch Office Network, and Multi-Layer Enterprise) with 30+ nodes each were designed, configured, and verified for full end-to-end connectivity in Cisco Packet Tracer.
