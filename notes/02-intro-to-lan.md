# Intro to LAN — Networking & Lab Notes

Plain-English study notes and lab takeaways covering Local Area Networks (LANs), network topologies, subnetting basics, ARP, and DHCP as I build toward a **Tier 1 SOC Analyst** role.

## 1. Local Area Networks (LANs) & Devices
- **LAN (Local Area Network):** A private network inside a single physical location (such as a home, office, or school) where connected devices communicate locally and share resources.
- **Switch vs. Router:**
  - **Switch:** Connects devices within the same LAN and forwards frames locally using **MAC addresses**.
  - **Router:** Connects different networks together (such as a local LAN to the internet) and routes packets using **IP addresses**.

## 2. LAN Topologies (TryHackMe: *Intro to LAN*)
- **Ring Topology:** Devices connect in a closed loop; breaking a link or stopping circulation around the loop disrupts communication around the ring.
- **Bus Topology:** Devices share a single backbone cable; heavy traffic can create congestion/collisions, and backbone issues affect the shared line.
- **Star Topology:** Devices connect individually to a central device (such as a switch); a single host cable issue affects only that device, whereas a failure at the central switch impacts connected devices.

## 3. Subnetting, Masks & Gateways
- **Subnetting:** Dividing a larger IP network into smaller **subnets** for cleaner organization, security separation, and less broadcast chatter.
- **Subnet Mask (e.g., `255.255.255.0` / `/24`):** Separates an IPv4 address into the **network portion** and the **host portion**.
- **Network, Host & Gateway Addresses:**
  - **Network address:** Identifies the subnet itself rather than a single device.
  - **Host addresses:** Usable IP addresses assigned to individual devices on that subnet.
  - **Default gateway:** The router address a device uses to send traffic outside its local subnet (such as to the internet).

## 4. ARP (Address Resolution Protocol)
- **Purpose:** Maps a known **IP address** to a **MAC address** on a local network so Layer 2 frames can reach the right physical interface.
- **How It Works:**
  1. **ARP Request (Broadcast):** Asks the local network which device owns a target IP address.
  2. **ARP Reply (Unicast):** The matching device responds directly with its MAC address.
  3. **ARP Cache:** Devices temporarily store IP-to-MAC mappings so they do not repeat the lookup on every packet.
- **SOC / Security Relevance:** Because standard ARP trusts responses without authentication, forged ARP replies can enable **ARP spoofing/poisoning** on a local network.

## 5. DHCP (Dynamic Host Configuration Protocol)
- **Purpose:** Automatically assigns IP addresses, subnet masks, default gateways, and network settings from a pool on a lease basis, reducing manual configuration errors and IP conflicts.
- **DORA Process:**
  1. **Discover:** Client broadcasts to find an available DHCP server.
  2. **Offer:** DHCP server offers an IP address and network configuration.
  3. **Request:** Client requests/accepts the offered IP configuration.
  4. **Ack (Acknowledge):** DHCP server confirms and finalizes the lease.
- **APIPA (`169.254.x.x`):** Assigned automatically when a device cannot reach a DHCP server—signaling a DHCP/connectivity issue and typically leaving it without a valid default gateway for internet access.

## Key Takeaways for IT Support & Tier 1 SOC
- Knowing whether an IP is local or external—and how **ARP** and **DHCP** behave—helps diagnose connection drops and investigate suspicious local network activity.
