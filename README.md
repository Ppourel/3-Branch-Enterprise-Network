Three-Branch Enterprise Network

Project Overview

This project is a simulated **Three-Branch Enterprise Network** designed and implemented using **Cisco Packet Tracer**. The goal was to build a structured and secure network connecting three different branches while separating departments and managing communication between multiple networks.

The network includes separate VLANs for departments such as **HR, IT, and Sales**, along with a dedicated **Server network** and **Guest Wireless network**. VLANs were used to segment the network and reduce unnecessary broadcast traffic. Inter-VLAN communication was configured using **Router-on-a-Stick** and 802.1Q trunking.

The three branch routers were connected to allow communication between different locations using routing. A centralized **DHCP Server** was implemented to automatically assign IP addresses to devices across different VLANs, using **DHCP Relay (`ip helper-address`)** where required.

Several security features were also implemented. **Access Control Lists (ACLs)** were used to control communication between networks and restrict unauthorized access. **SSH** was configured for secure remote management of routers. A separate **Guest Wi-Fi network** secured with WPA2 was added for wireless devices such as laptops, smartphones, and tablets.

To improve switch-level security, **Port Security** with sticky MAC address learning and violation shutdown was configured to prevent unauthorized devices from accessing the network.

The complete network was tested using ping, routing table verification, VLAN and trunk verification, DHCP testing, SSH connectivity, ACL validation, and Port Security checks.

## Technologies Used

- Cisco Packet Tracer
- VLAN & Trunking
- Inter-VLAN Routing
- Router-on-a-Stick
- Multi-Router Routing
- DHCP & DHCP Relay
- Access Control Lists (ACL)
- SSH
- Wireless Networking
- WPA2 Security
- Switch Port Security
- Network Troubleshooting
