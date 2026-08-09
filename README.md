# DHCP Attack & Defense Lab

A hands-on network security lab built with **GNS3** and **Kali Linux** to simulate DHCP-based attacks in a controlled environment and apply network security controls to reduce their impact.

## Lab Overview

This lab demonstrates two common DHCP attacks:

- DHCP Spoofing
- DHCP Starvation

The attacks were performed in a simulated GNS3 network using Kali Linux, followed by the implementation of defensive controls on the network infrastructure.

The goal is to understand how DHCP attacks work, observe their impact, and apply practical security measures to protect the network.

## Lab Environment

The lab was built using:

- GNS3
- Kali Linux
- VirtualBox
- Cisco Router
- Cisco Switch
- VPCS

The simulated environment contains a router, switch, multiple PCs, and a Kali Linux machine used for security testing.

## Network Topology

```text
                    Cisco Router
                         |
                         |
                    Cisco Switch
                  /      |      \
                PC1     PC2     PC3
                         |
                    Kali Linux
                     Attacker
DHCP Configuration

The router was configured as the DHCP server.

The DHCP configuration provides clients with:

IP Address
Subnet Mask
Default Gateway
DNS Server

The lab uses VLAN 30 with the following network:

Network:        192.168.1.0/24
Gateway:        192.168.1.1
DNS Server:     8.8.8.8
Attack 1 — DHCP Spoofing

DHCP spoofing was simulated using Ettercap from Kali Linux.

The attacker acts as a rogue DHCP server and attempts to respond to DHCP requests faster than the legitimate DHCP server.

Attack Flow
Client
   |
   | DHCPDISCOVER
   |
   +--------------------+
   |                    |
   v                    v
Legitimate DHCP      Rogue DHCP
Server               (Kali)
   |                    |
   | DHCP OFFER         | DHCP OFFER
   |                    |
   +---------+----------+
             |
          Client

During the simulation, the rogue DHCP server was able to respond faster than the legitimate router in the DHCP offer process.

This demonstrates how a rogue DHCP server can potentially provide unauthorized network configuration information.

Attack 2 — DHCP Starvation

DHCP starvation was simulated using Yersinia.

The attack generates a large number of DHCP requests using different MAC addresses, causing the DHCP server to allocate addresses to fake clients.

The objective is to consume the available DHCP address pool and prevent legitimate clients from obtaining an IP address.

Observed Impact

The router's DHCP bindings showed a large number of allocated addresses even though the lab contained only a small number of legitimate clients.

After the DHCP pool was exhausted, legitimate clients were unable to obtain a new IP address.

Defensive Controls

After testing the attacks, several security controls were implemented.

Port Security

Port security was configured to limit the number of MAC addresses allowed on access ports.

Example:

switchport port-security maximum 1
switchport port-security mac-address sticky
DHCP Snooping

DHCP Snooping was configured to control which interfaces are trusted to provide DHCP responses.

Example:

ip dhcp snooping trust

DHCP rate limiting was also applied to access interfaces:

ip dhcp snooping limit rate 5
VLAN Segmentation

Unused interfaces were assigned to a separate VLAN and administratively shut down.

Example:

switchport access vlan 50
shutdown
Unused Interface Shutdown

Unused switch interfaces were disabled to reduce the possibility of unauthorized devices connecting to the network.

Project Files
GNS3-Lab/
│
├── switch-project.gns3
├── PC1-startup.vpc
├── PC3-startup.vpc
├── PC4-startup.vpc
└── README.md

Note: Device images and virtual machine disks are not included in this repository. You will need to provide your own compatible Cisco IOS image and Kali Linux VM.

Tools Used
Tool	Purpose
GNS3	Network simulation
Kali Linux	Security testing
Ettercap	DHCP spoofing simulation
Yersinia	DHCP starvation simulation
VirtualBox	Kali Linux virtualization
Cisco IOS	Router and switch configuration
Learning Objectives

This lab helped demonstrate:

How DHCP works
How DHCP spoofing works
How DHCP starvation works
How rogue DHCP servers can affect clients
How DHCP pool exhaustion can cause denial of service
How Port Security can protect access ports
How DHCP Snooping can help prevent rogue DHCP servers
How VLAN segmentation can improve network security
How to build and test security controls in a controlled environment
Disclaimer

This project was created for educational and authorized security testing purposes in a controlled lab environment.

Do not perform these attacks against networks or systems without explicit authorization.

Author

Gerges AbdElmalak

Cybersecurity | SOC Analyst | Threat Hunting | Network Security
