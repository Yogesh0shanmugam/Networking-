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

Configure Management IP & SSH on Switch

! Assign an IP address for remote management
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.10.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.10.1

! Enable SSH for secure remote login
SW1(config)# ip domain-name ccna.local
SW1(config)# crypto key generate rsa modulus 1024
SW1(config)# ip ssh version 2
SW1(config)# username admin privilege 15 secret Cisco123
SW1(config)# enable secret Admin123

SW1(config)# line vty 0 4
SW1(config-line)# transport input ssh
SW1(config-line)# login local
SW1(config-line)# end
SW1# write memory

crypto key generate rsa: Generates encryption keys required for SSH.

transport input ssh: Blocks insecure Telnet and allows only encrypted SSH connections.

login local: Forces SSH users to authenticate using the local username and password created on the switch.






