# Core-Switches-VLAN
# Multilayer Core Switching, VLANs & EtherChannel Lab

## 📌 Overview
This project presents a campus/enterprise network topology simulated in **Cisco Packet Tracer**. The lab demonstrates a hierarchical network design using **Multilayer Core Switches**, **Layer 2 Access Switches**, **VLAN segmentation**, **Inter-VLAN Routing**, and link aggregation via **EtherChannel** to increase bandwidth and provide link redundancy.

---

## 🖼️ Network Topology
![image](image.png)

---

## 🛠️ What Was Implemented
* **Network Hardware & Cabling:**
  * **Core Switches (Cisco 3560-24PS):** Two Layer 3 multilayer switches acting as the network core and handling Inter-VLAN routing and core connectivity.
  * **Access Switches (Cisco 2960-24TT):** Four Layer 2 switches connecting end-user devices and managing local VLAN access.
  * **End Devices (PCs):** Standard client workstations distributed across different VLANs to test network connectivity.
  * **Cabling:** Used **Copper Cross-Over cables** for switch-to-switch connections (core-to-core, core-to-access, and access-to-access) and **Copper Straight-Through cables** to connect switches to end-user PCs.
* **VLAN Segmentation & Inter-VLAN Routing:** Segmented the network into multiple logical **VLANs** to isolate broadcast domains, using **802.1Q trunking** across switch uplinks and **Switched Virtual Interfaces (SVIs)** on the 3560 multilayer switches to route traffic between VLANs.
* **EtherChannel (Link Aggregation):** Bundled multiple physical links between the Layer 2 switches into a single logical channel (**EtherChannel**) to increase available bandwidth for data transfer and provide fault tolerance.

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to view the detailed CLI configurations for all core and access switches, you can check the separate configuration file here: 👉 [config](./config.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.
