# Networking & SOC Fundamentals Notes

Chronological study notes and hands-on lab takeaways as I build foundational networking, hardware, and blue-team/SOC skills toward a **Tier 1 SOC Analyst** goal.

## Learning Order

### 1. Networking Foundations & The OSI Model
- **Network Basics & Addressing:** How devices connect locally and across networks, how **MAC addresses** identify local interfaces, how **IP addresses** identify logical endpoints, and how `ping` tests basic reachability.
- **The OSI Model & Encapsulation:** How engineers break down network communication across Layers 1–7, and how data is wrapped as it moves down the stack (**Segment**, **Packet**, **Frame**, **Bits**).
- **Switches vs. Routers:** Switches forward frames locally using MAC addresses; routers connect different networks and route packets using IP addresses.
- **IPv4 Basics:** Private IP ranges vs. public IPs, loopback (`127.0.0.1`), and **APIPA** (`169.254.x.x`).

### 2. Local Area Networks (LANs) — TryHackMe: *Intro to LAN*
- **LANs & Topologies:** Private local networks and layouts including **Ring**, **Bus**, and **Star** (and how each handles faults or heavy traffic).
- **Subnetting & Gateways:** Dividing networks into subnets with a **subnet mask** (such as `255.255.255.0` / `/24`), distinguishing network and host addresses, and using a **default gateway** to reach outside networks.
- **ARP (Address Resolution Protocol):** Resolving an IP address to a MAC address on a local network via **ARP Request** (broadcast), **ARP Reply** (unicast), and caching in the **ARP cache** (plus why forged replies matter in **ARP spoofing**).
- **DHCP (Dynamic Host Configuration Protocol):** Automated IP and network configuration via **DORA** (**Discover**, **Offer**, **Request**, **Ack**) and leased addresses.

### 3. Next Sections (In Progress)
- Additional Network+ and TryHackMe topics will be appended below in chronological order as completed.
