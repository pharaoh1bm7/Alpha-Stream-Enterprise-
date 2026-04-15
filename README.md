# Alpha-Stream-Enterprise-

<img width="1549" height="831" alt="image" src="https://github.com/user-attachments/assets/06303b68-adef-46e8-b5c5-560c6e3e452b" />

# Alpha-Stream Enterprise | High-Availability Mesh Infrastructure

## 🌐 Project Overview
**Alpha-Stream Enterprise** is a sophisticated Layer 3 network architecture designed for maximum uptime and resilience. This project simulates a large-scale enterprise backbone using a **Full-Mesh Dual-Core** topology to ensure zero single points of failure.

## 🚀 Key Technical Features
- **Dynamic Routing:** Fully implemented **OSPF (Open Shortest Path First)** for automated route propagation and fast convergence.
- **High Availability (HA):** Dual-Core (Multilayer Switches) setup providing redundant paths for all downstream Distribution switches.
- **Scalable Design:** Hierarchical model (Core, Distribution, Access) ready to support hundreds of end-devices.
- **VLAN Segmentation:** Detailed VLAN design (VLAN 10, 20, 40, 60, 80) for improved security and broadcast domain management.
- **Inter-VLAN Routing:** Configured SVI (Switch Virtual Interfaces) on Core layers for high-speed internal routing.

## 🛠️ Technology Stack
- **Simulation Tool:** Cisco Packet Tracer / GNS3.
- **Hardware Emulated:** Cisco 3560 Multilayer Switches, 2960 Access Switches.
- **Protocols:** OSPF, EtherChannel (LACP), Dot1Q Trunking, VTP.

## 📊 Topology Logic
The network is built on a **Partial-Mesh** at the distribution level and **Full-Mesh** connectivity between Core and Distribution layers, ensuring that even if a Core switch or a physical link fails, the traffic reroutes instantly through the alternate path.

---
*Configured and Documented by Belal Eladawy*
