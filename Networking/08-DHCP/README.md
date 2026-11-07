
# DHCP Enterprise Lab — Cisco Packet Tracer

## 1. Project Overview

This project implements an enterprise network using Cisco Packet Tracer.

The main objective is to configure and test a centralized DHCP server that dynamically assigns IPv4 addresses to multiple VLANs through a DHCP Relay Agent.

### Technologies and Concepts

- Cisco Packet Tracer
- DHCP (Dynamic Host Configuration Protocol)
- DHCP Relay Agent
- VLANs (Virtual Local Area Networks)
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- VLSM (Variable Length Subnet Masking)
- Inter-VLAN Routing
- DORA Process (Discover, Offer, Request, Acknowledge)


---

## 2. Network Topology

The network consists of a Cisco 2911 router, two Cisco 2960 switches, one centralized DHCP server, three PCs, one printer, one laptop, and one wireless access point.

The network is segmented into four VLANs. Inter-VLAN routing is implemented using Router-on-a-Stick, while DHCP Relay forwards client requests to the centralized DHCP server.

![DHCP Enterprise Network Topology](evidence/01-network-topology.png)

## 3. IP Addressing and VLSM Design

The network uses the private IPv4 block `192.168.50.0/24`.

VLSM (Variable Length Subnet Masking) was used to divide the address space into four subnets according to the host requirements of each VLAN.

### 3.1 Subnet Allocation

| VLAN | Department | Network | Prefix | Subnet Mask | Broadcast |
|---|---|---|---|---|---|
| 10 | Administration | 192.168.50.64 | /27 | 255.255.255.224 | 192.168.50.95 |
| 20 | Users | 192.168.50.0 | /26 | 255.255.255.192 | 192.168.50.63 |
| 30 | Printers | 192.168.50.128 | /28 | 255.255.255.240 | 192.168.50.143 |
| 40 | Wi-Fi | 192.168.50.96 | /27 | 255.255.255.224 | 192.168.50.127 |

### 3.2 Default Gateways

| VLAN | Default Gateway |
|---|---|
| 10 | 192.168.50.65 |
| 20 | 192.168.50.1 |
| 30 | 192.168.50.129 |
| 40 | 192.168.50.97 |

### 3.3 DHCP Server

The centralized DHCP server uses the following static configuration:

| Parameter | Value |
|---|---|
| IPv4 Address | 192.168.50.66 |
| Subnet Mask | 255.255.255.224 |
| Default Gateway | 192.168.50.65 |
| DNS Server | 8.8.8.8 |
| Connected VLAN | VLAN 10 |


---

## 4. VLAN Configuration

Four VLANs were created to logically segment the enterprise network.

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | ADMINISTRACION | Administration devices and DHCP server |
| 20 | USUARIOS | User workstations |
| 30 | IMPRESORAS | Network printer |
| 40 | WIFI | Wireless access network |

### 4.1 VLAN Creation

The following Cisco IOS commands were used to create the VLANs:

```cisco
enable
configure terminal

vlan 10
 name ADMINISTRACION
exit

vlan 20
 name USUARIOS
exit

vlan 30
 name IMPRESORAS
exit

vlan 40
 name WIFI
exit

end
```

### 4.2 Access Ports

Access ports were configured to assign end devices to their corresponding VLANs.

Example configuration:

```cisco
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
```

Each access port was assigned according to the device's VLAN membership.

### 4.3 Trunk Configuration

Trunk links were configured between the network devices to transport traffic from multiple VLANs.

IEEE 802.1Q encapsulation was used.

The allowed VLANs are:

- VLAN 10
- VLAN 20
- VLAN 30
- VLAN 40


---

## 5. Inter-VLAN Routing — Router-on-a-Stick

Inter-VLAN routing was implemented using a Cisco 2911 router.

The physical interface GigabitEthernet0/0 connects to Switch0 through an IEEE 802.1Q trunk link.

Four logical subinterfaces were created, one for each VLAN.

### 5.1 Router Subinterfaces

| Interface | VLAN | IPv4 Address | Subnet Mask |
|---|---|---|---|
| Gi0/0.10 | 10 | 192.168.50.65 | 255.255.255.224 |
| Gi0/0.20 | 20 | 192.168.50.1 | 255.255.255.192 |
| Gi0/0.30 | 30 | 192.168.50.129 | 255.255.255.240 |
| Gi0/0.40 | 40 | 192.168.50.97 | 255.255.255.224 |

### 5.2 Router Configuration

```cisco
interface GigabitEthernet0/0
 no ip address
 no shutdown

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.50.65 255.255.255.224

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.50.1 255.255.255.192

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.50.129 255.255.255.240

interface GigabitEthernet0/0.40
 encapsulation dot1Q 40
 ip address 192.168.50.97 255.255.255.224
```

### 5.3 Verification Evidence

The following screenshot confirms that all four router subinterfaces are operational.

![Router Subinterfaces](evidence/06-router-subinterfaces.png)


---

## 6. Centralized DHCP Server Configuration

A centralized DHCP server was configured to dynamically assign IPv4 network settings to devices across four VLANs.

The DHCP server is connected to VLAN 10 and uses a static IPv4 configuration.

### DHCP Client Verification — VLAN 10

PC0 successfully received its network configuration from the
centralized DHCP server.

![DHCP Client VLAN 10](evidence/12-dhcp-client-vlan10.png)

### 6.1 DHCP Server Settings

| Parameter | Value |
|---|---|
| IPv4 Address | 192.168.50.66 |
| Subnet Mask | 255.255.255.224 |
| Default Gateway | 192.168.50.65 |
| DNS Server | 8.8.8.8 |

### 6.2 DHCP Pools

Four DHCP pools were configured to provide network settings to the corresponding VLANs.

| Pool Name | VLAN | Default Gateway | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|---:|
| serverPool | 10 | 192.168.50.65 | 192.168.50.67 | 255.255.255.224 | 28 |
| OSIS | 20 | 192.168.50.1 | 192.168.50.2 | 255.255.255.192 | 61 |
| IMPRESORAS | 30 | 192.168.50.129 | 192.168.50.130 | 255.255.255.240 | 13 |
| WI-FI | 40 | 192.168.50.97 | 192.168.50.98 | 255.255.255.224 | 29 |

### 6.3 DHCP Configuration Evidence

The following screenshot shows the four DHCP pools configured on the centralized server.

![DHCP Pools Configuration](evidence/07-dhcp-pools.png)


---

## 7. DHCP Relay Agent Configuration

The DHCP server is located in VLAN 10, while clients in VLANs 20, 30, and 40 belong to different IP subnets.

A DHCP Relay Agent was configured on the router to forward DHCP broadcast requests to the centralized server.

The Cisco IOS command used was:

```cisco
ip helper-address 192.168.50.66
```

### 7.1 Relay Configuration by VLAN

| Router Interface | VLAN | DHCP Server |
|---|---|---|
| Gi0/0.20 | 20 | 192.168.50.66 |
| Gi0/0.30 | 30 | 192.168.50.66 |
| Gi0/0.40 | 40 | 192.168.50.66 |

VLAN 10 does not require DHCP Relay because the DHCP server and its clients are in the same subnet.

### 7.2 DHCP Relay Evidence

The following screenshot confirms the DHCP Relay configuration on the router.

![DHCP Relay Configuration](evidence/08-dhcp-relay-configuration.png)

### DHCP Configuration Note

The default `serverPool` was configured to provide DHCP services
for VLAN 10 (Administration). The custom `ADMINISTRACION` pool
was removed during troubleshooting.

PC0 successfully obtained the following configuration:
- IP Address: 192.168.50.67
- Subnet Mask: 255.255.255.224
- Default Gateway: 192.168.50.65
- DNS Server: 8.8.8.8

Connectivity to the default gateway and DHCP server was verified
successfully using ICMP ping.