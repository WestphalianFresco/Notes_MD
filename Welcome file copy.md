
# Cloud Networking and Fundamentals

## 1. OSI Model

### Physical Layer
- Handles physical signal transmission
- Examples include bad cables, fiber issues, and loopback tests

### Data Link Layer
- Handles MAC addresses
- Includes Ethernet adapters and physical addressing

### Network Layer
- Handles routing
- Includes IP addresses and subnet masks

### Transport Layer
- Handles end-to-end delivery
- Includes TCP and UDP

### Session Layer
- Manages communication sessions
- Can restart interrupted sessions

### Presentation Layer
- Handles encoding, encryption, and decryption

### Application Layer
- Includes protocols such as HTTP, FTP, DNS, and POP3

## 2. Network Devices

### Router
- Layer 3 network device
- Operates at the Network Layer

### Switch
- Layer 2 network device
- Operates at the Data Link Layer using MAC addresses

### Firewall
- Commonly operates at Layer 3
- Filters and controls network traffic

### IDS and IPS
- Detect and prevent malicious activity
- Help identify vulnerabilities and suspicious behavior

### Load Balancer
- Sits between the internet and servers
- Can perform TCP offloading
- Can perform SSL offloading

### Proxy
- Sits between users and the internet
- Can provide caching and filtering

### NAS vs. SAN
- **NAS (Network Attached Storage):** File-level access
- **SAN (Storage Area Network):** Block-level access

### Access Point
- Commonly operates at Layer 2
- Provides wireless network connectivity

## 3. Network Functions

### CDN
- Content Delivery Network
- Distributes content closer to users for faster access

### VPN
- Virtual Private Network
- May use a concentrator or head-end device

### QoS
- Quality of Service
- Includes traffic shaping and packet shaping

### TTL
- Time to Live
- Limits the number of hops a packet can take
- Helps prevent routing loops
- Common default values include 64 and 128

### DNS
- Domain Name System
- Resolves domain names to IP addresses

## 4. OSI Data Units

| Layer | Name | Unit |
|---|---|---|
| Layer 7 | Application | Data |
| Layer 6 | Presentation | Data |
| Layer 5 | Session | Data |
| Layer 4 | Transport | Segment (TCP) / Datagram (UDP) |
| Layer 3 | Network | Packet |
| Layer 2 | Data Link | Frame |
| Layer 1 | Physical | Bits |

## 5. Cloud Design

### Virtual Networks
- **VPC:** An isolated virtual network that controls IP addressing, routing, and security
- **VPC Gateway:** Connects a VPC externally, such as through an Internet Gateway or VPN Gateway
- **NAT:** Allows private resources to access the internet without exposing their private IP addresses
- **VPC Endpoint:** Provides a private connection to cloud services without using the public internet
- **NSG (Network Security Group):** A firewall-like control that applies inbound and outbound rules to instances or network interfaces

### Cloud Service Models
- **SaaS:** Software as a Service, such as Gmail
- **PaaS:** Platform as a Service, such as Salesforce
- **IaaS:** Infrastructure as a Service, such as virtual machines, storage, and networking

## 6. Networking Basics

### Packet Structure
- Ethernet frame components:
  - Header
  - Payload
  - Trailer
- Encapsulation example:
  - Ethernet → IP → TCP → Application data

### Transport Layer Protocols
- **TCP:** Connection-oriented and reliable; uses acknowledgments and retransmission
- **UDP:** Connectionless and faster, but does not guarantee delivery

### Sockets and Ports
- A socket is defined by IP address, protocol, and port
- Port ranges:
  - **0-1023:** Well-known ports
  - **1024-49151:** Registered ports
  - **49152-65535:** Ephemeral ports
- The same port number can exist in both TCP and UDP

## 7. Common Ports

- **FTP:** TCP 20, 21
- **SSH / SFTP:** TCP 22
- **Telnet:** TCP 23
- **SMTP:** TCP 25, 587
- **IMAP / POP3:** Mail retrieval protocols
- **DNS:** UDP/TCP 53
- **DHCP:** UDP 67, 68
- **TFTP:** UDP 69
- **NTP:** UDP 123
- **SNMP:** UDP 161
- **LDAP:** TCP 389
- **LDAPS:** TCP 636
- **SMB:** TCP 445
- **Syslog:** UDP 514
- **SQL Server:** TCP 1433
- **RDP:** TCP 3389
- **SIP:** 5060, 5061

## 8. Other Protocols

### ICMP
- Used for diagnostics such as ping
- Does not use ports

### GRE
- Used for tunneling
- Provides encapsulation only, not encryption

### VPN
- Creates a secure tunnel
- Common types:
  - Site-to-Site
  - Remote Access

### IPsec
- Provides Layer 3 security through encryption, integrity, and authentication
- Modes:
  - **Transport mode:** Protects only the payload
  - **Tunnel mode:** Protects the entire packet

### IKE
- Internet Key Exchange
- Negotiates keys and establishes IPsec sessions

### ESP
- Encapsulating Security Payload
- Provides encryption and integrity
- Structure:
  - IP header
  - ESP header
  - Encrypted data
  - ESP trailer

## 9. Communication Types

### Unicast
- One sender to one receiver

### Multicast
- One sender to a group of receivers

### Anycast
- One sender to the nearest available receiver

### Broadcast
- One sender to all devices on the local network

### ARP
- Resolves IP addresses to MAC addresses
- Uses a broadcast request and a unicast reply

## 10. Wireless Standards

### Wi-Fi Overview
- The 802.11 family continues to evolve over time

### Wi-Fi Standards Chart

| Standard | Wi-Fi Generation Name | Frequency Band(s) | Theoretical Maximum Link Rate |
|---|---|---|---|
| 802.11a | Pre-Wi-Fi generation naming | 5 GHz | 54 Mbps |
| 802.11b | Pre-Wi-Fi generation naming | 2.4 GHz | 11 Mbps |
| 802.11g | Pre-Wi-Fi generation naming | 2.4 GHz | 54 Mbps |
| 802.11n | Wi-Fi 4 | 2.4 GHz, 5 GHz | 600 Mbps |
| 802.11ac | Wi-Fi 5 | 5 GHz | 6.9 Gbps |
| 802.11ax | Wi-Fi 6 / Wi-Fi 6E* | 2.4 GHz, 5 GHz, 6 GHz* | 9.6 Gbps |
| 802.11be | Wi-Fi 7 | 2.4 GHz, 5 GHz, 6 GHz | ~46 Gbps |

### Cellular and Satellite Networking
- **4G:** Wireless technology using GSM and CDMA; approximately 150 Mbps to 300 Mbps
- **5G:** Typically around 100 Mbps to 900 Mbps; broadly deployed beginning around 2020
- **Satellite networking:** Around 100 Mbps download, 5 Mbps upload, and approximately 250 ms latency

## 11. Ethernet Standards

### IEEE 802.3
- Includes standards such as:
  - 100BASE-T
  - 100BASE-SX
- **BASE** stands for **baseband**

### Fiber Communication
- LED transmits light to a receiver
- Light travels through:
  - Core
  - Cladding
  - Coating (outermost layer)

### Types of Fiber
- **Multimode fiber**
  - Shorter distance
  - Light reflects within the fiber
- **Single-mode fiber**
  - Longer distance
  - Light travels in a more direct path

## 12. Cabling

### Twisted Pair
- Uses transmit and receive wire pairs
- Different twist rates reduce interference
- Common categories:
  - Cat 5
  - Cat 6
  - Cat 7

### Coaxial Cable
- Example: **RG-6**
- Layers include:
  - Plastic outer layer
  - Metal shielding
  - Dielectric insulator
  - Wire conductor

### Twinaxial Cable
- Commonly used for 10 Gbps connections
- Low cost
- Low latency

## 13. Plenum Space and Cable Ratings

### Plenum Space
- Associated with HVAC air-handling spaces
- May include active air circulation or dead air space

### Plenum-Rated Cable
- Designed to be safer in fire conditions

## 14. Transceivers

### Overview
- Support different media types, including:
  - Fiber
  - Copper

### Common Types
- **SFP**
- **SFP+**
- **QSFP**
  - Larger than SFP
  - Saves port space by supporting multiple channels
  - Often used for higher-speed connections

## 15. Fiber Connectors

- **SC:** Subscriber Connector
- **LC:** Lucent Connector
- **ST:** Straight Tip
  - Uses a locking mechanism
- **MPO:** Multi-fiber Push-On

## 16. Copper Connectors

### RJ11
- 6P2C
- Commonly used for telephone connections

### RJ45
- 8P8C
- Commonly used for Ethernet

### F-Connector
- Used with coaxial cable for television and broadband connections

### BNC Connector
- Bayonet-style connector

## 17. Network Topologies

### Star Topology
- Hub-and-spoke design

### Mesh Topology
- Traffic can reroute if one link fails
- Common in WANs

### Hybrid Topology
- Combination of different topologies, such as star and mesh

### Spine-and-Leaf Architecture
- Spine switches connect to leaf switches
- Leaf switches connect to servers
- Spine switches do not connect directly to servers
- Common in top-of-rack data center designs

### WAN Connections
- Point-to-point
- T1 / T3 point-to-point links

## 18. Network Architectures

### Three-Tier Architecture
- **Core layer:** Central backbone of the network
- **Distribution layer:** Aggregates and controls traffic
- **Access layer:** Connects end devices

### Collapsed Core
- Two-tier design
- Combines the core and distribution layers

### Traffic Flow
- **East-West traffic:** Server-to-server traffic within the network
- **North-South traffic:** Traffic entering and leaving the network

## 19. Binary

### Fundamentals
- Binary uses base 2
- Common digits are 0 and 1

## 20. IPv4

### IP Address
- A logical address used to identify a device on a network

### Subnet Mask
- Defines the network portion and host portion of an IP address
