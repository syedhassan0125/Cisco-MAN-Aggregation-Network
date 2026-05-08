# Cisco MAN Aggregation Project

## 📌 Project Overview
This project is a simulation of a Metropolitan Area Network (MAN) aggregation layer, designed to mimic the high-availability core of an Internet Service Provider (ISP) or large enterprise. 

**Key Achievements:**
* Built a redundant metropolitan network featuring **LACP** (EtherChannel) and **OSPF** dynamic routing.
* Managed **VLAN provisioning** and **Inter-VLAN routing** (via SVIs) for strictly segregated customer networks.
* Automated IP addressing via centralized **DHCP** pools and implemented secure remote management using **SSH** on a dedicated management VLAN.

## 🗺️ Network Topology
![Network Topology](topology.png)
*(Note: Upload your topology.png to the main repo folder for this image to display)*

## 🛠️ Technologies & Protocols Used
* **Infrastructure:** Cisco Catalyst / Nexus Environments (Simulated)
* **Layer 2:** 802.1Q Trunking, VLANs, LACP (EtherChannel), Spanning Tree Protocol (STP)
* **Layer 3:** OSPF (Single Area), Inter-VLAN Routing (SVI), DHCP Server configuration
* **Security & Access:** SSHv2, Dedicated Management VLAN (99)
* **Tools:** Cisco Packet Tracer 

## 🚀 How to Explore This Project
1. Clone this repository to your local machine.
2. Open the `MAN_Aggregation_Lab.pkt` file using **Cisco Packet Tracer**.
3. You can review the raw CLI scripts in the `/Configs` directory for the Core and Distribution switches.
