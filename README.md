# Networking-
# CCNA Beginner Lab: VLANs, Inter-VLAN Routing & SSH Configuration
Hi! I have recently started learning **CCNA networking**, and this is my foundational lab project. In this lab, I configured **VLANs** to segment network traffic, used **Router-on-a-Stick** for inter-VLAN communication, and enabled **SSH** for secure remote device management.
# CCNA Beginner Lab: VLANs, Inter-VLAN Routing & SSH Configuration

Hi! I have recently started learning **CCNA networking**, and this is my foundational lab project. In this lab, I configured **VLANs** to segment network traffic, used **Router-on-a-Stick** for inter-VLAN communication, and enabled **SSH** for secure remote device management.

---

## Topology Overview

* **VLAN 10 (Sales):** `192.168.10.0/24` | Default Gateway: `192.168.10.1`
* **VLAN 20 (IT):** `192.168.20.0/24` | Default Gateway: `192.168.20.1`
* **Switch Management IP (VLAN 10):** `192.168.10.2`

---

## Step 1: Switch Configuration (`SW1`)

### 1. Create VLANs and Assign Ports
```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1

! Create VLAN 10 and VLAN 20
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name IT
SW1(config-vlan)# exit

! Assign PC1 port to VLAN 10
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# exit

! Assign PC2 port to VLAN 20
SW1(config)# interface fastEthernet 0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# exit
