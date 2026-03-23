# Cloud Networking & Fundamentals



## OSI 每一层的 Unit（数据单位）

层

名称

Unit

Layer 7

Application

Data

Layer 6

Presentation

Data

Layer 5

Session

Data

Layer 4

Transport

Segment（TCP）/ Datagram（UDP）

Layer 3

Network

Packet

Layer 2

Data Link

Frame

Layer 1

Physical

Bits

## 1. Cloud Design

### Virtual Networks
- **VPC**: Isolated virtual network; controls IP, routing, security  
- **VPC Gateway**: Connects VPC externally (Internet Gateway, VPN Gateway)  
- **NAT**: Private → internet access without exposing IP (outbound only)  
- **VPC Endpoint**: Private connection to cloud services (no internet)  
- **NSG (Network Security Group)**: Firewall on NIC/instance (inbound/outbound rules)

### Cloud Service Models
- **SaaS**: Software (e.g., Gmail)  
- **PaaS**: Platform (e.g., Salesforce)  
- **IaaS**: Infrastructure (VMs, storage, network)

---

## 2. Networking Basics

### Packet Structure
- Ethernet: Header | Payload | Trailer  
- Encapsulation: Ethernet → IP → TCP → Application (HTTP)

### Transport Layer
- **TCP**: Connection-oriented, reliable (ACK, retransmission)  
- **UDP**: Connectionless, unreliable (no recovery, no flow control)

### Sockets & Ports
- Socket = IP + Protocol + Port  
- Port ranges:
  - 0–1023 (Well-known)
  - 1024–49151 (Registered)
  - 49152–65535 (Ephemeral)  
- Same port number can exist in both TCP and UDP

---

## 3. Common Ports
- FTP TCP 20/21, SSH/SFTP TCP 22, Telnet TCP 23  
- SMTP TCP 25/587, IMAP/POP3 (mail retrieval)  
- DNS UDP/TCP 53, DHCP UDP 67/68  
- TFTP UDP 69, NTP UDP 123, SNMP UDP 161  
- LDAP TCP 389 / LDAPS TCP 636  
- SMB TCP 445, Syslog UDP 514  
- SQL TCP 1433, RDP TCP 3389  
- SIP 5060/5061

---

## 4. Other Protocols
- **ICMP**: Diagnostics (ping), no ports  
- **GRE**: Tunneling, encapsulation only (no encryption)  
- **VPN**: Secure tunnel (Site-to-Site, Remote Access)  
- **IPsec**: Layer 3 security (encryption, integrity, authentication)
  - Transport: payload only
  - Tunnel: entire packet  
- **IKE**: Negotiates keys, builds IPsec connection  
- **ESP**: Encryption + integrity  
  - Structure: IP | ESP Header | Encrypted Data | ESP Trailer

---

## 5. Communication Types
- **Unicast**: 1 → 1  
- **Multicast**: 1 → group  
- **Anycast**: 1 → nearest  
- **Broadcast**: 1 → all (local network)  
- **ARP**: IP → MAC (broadcast request + reply)

---

## 6. Wireless Standards
- 802.11 constantly evolving
### Wi-Fi Standards Chart
| Standard | Wi-Fi Generation Name | Frequency Band(s) | Theoretical Max Link Rate |
|---|---|---|---|
| **802.11a** | Pre-Wi-Fi generation naming | 5 GHz | 54 Mbps |
| **802.11b** | Pre-Wi-Fi generation naming | 2.4 GHz | 11 Mbps |
| **802.11g** | Pre-Wi-Fi generation naming | 2.4 GHz | 54 Mbps |
| **802.11n** | Wi-Fi 4 | 2.4 GHz, 5 GHz | 600 Mbps |
| **802.11ac** | Wi-Fi 5 | 5 GHz | 6.9 Gbps |
| **802.11ax** | Wi-Fi 6 / Wi-Fi 6E* | 2.4 GHz, 5 GHz, 6 GHz* | 9.6 Gbps |
| **802.11be** | Wi-Fi 7 | 2.4 GHz, 5 GHz, 6 GHz | ~46 Gbps |


- **4G**, wireless, GSM & CDMA, 150M/s - 300M/s
- **5G** 100-900M/s, 2020
- **Satellite Networking** 100M/s down, 5M/s up, 250ms up/down latency


## 7. Ethernet Standards

### 802.3 Committee
- 100BASE-T
- 100BASE-SX
- **BASE** stands for **baseband**

### Fiber Communication
- LED → light ray → receiver
- Light travels through:
  - Core
  - Cladding
  - Coating (outermost layer)

#### Types of Fiber
- **Multimode fiber**
  - Shorter distance
  - Light bounces inside the cable
- **Single-mode fiber**
  - Longer distance
  - Light travels more directly

---

## Cabling

### Twisted Pair
- Transmit + / -
- Receive + / -
- Different twist rates
- Cable categories:
  - Cat 5
  - Cat 6
  - Cat 7

### Coaxial Cable
- Example: **RG-6**
- Layers:
  - Plastic outer layer
  - Metal shielding
  - Dielectric insulator
  - Wire conductor

### Twinaxial Cable
- Used for **10 Gbps**
- Low cost
- Low latency

---

## Plenum Space
- Related to **HVAC systems**
- **Dead air space** system (no plenum)
- **Active plenum** (air circulation)

### Plenum-rated Cable
- Safer in case of fire

---

## Transceivers
- Different types
- Support different media:
  - Fiber
  - Copper

### Types
- **SFP**
- **SFP+**
- **QSFP**
  - Similar to SFP but slightly larger
  - Saves space
  - Supports multiple channels
  - Example: 4 Gb/s

---

## Fiber Connectors
- **SC** = Subscriber Connector
- **LC** = Local Connector
- **ST** = Straight Tip
  - Uses a locking mechanism
- **MPO** = Multi-fiber Push-On

---

## Copper Connectors
- **RJ11**
  - 6P2C
  - Telephone connector
- **RJ45**
  - 8P8C
  - Ethernet connector
- **F-connector**
  - Used with coaxial cable for television
- **BNC connector**
  - Bayonet connector

---

## Network Topologies
- **Star**
  - Hub-and-spoke design
- **Mesh**
  - If one link fails, traffic can reroute
  - Common in WANs
- **Hybrid**
  - Combination of topologies, such as part star and part mesh
- **Spine-and-leaf architecture**
  - Spine connects to leaf
  - Leaf connects to servers
  - Spine does not connect directly to servers
  - Common in top-of-rack switching

### WAN Connections
- Point-to-point
- T1 / T3 point-to-point links

---

## Network Architectures

### 3-Tier Architecture
- **Core layer**
  - Central point of the network
- **Distribution layer**
- **Access layer**

### Collapsed Core
- 2-tier design
- Core and distribution layers are combined

### Traffic Flow
- **East-West traffic**
  - Server-to-server traffic within the network
- **North-South traffic**
  - Traffic entering and leaving the network

---

## Binary

### Fundamentals
- ez


### IPV4
ip:
subnet mask:
	- 
