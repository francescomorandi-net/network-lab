
# Lab15 - Network Management and Infrastructure Service

## Objective 
Implementation of a centralized network management and monitoring system using the SNMP protocol, integrating infrastructure services such as NTP for time synchronization and Syslog for log collection. 
Implementation of the DNS service for name resolution.

### Design Note
The architecture centralizes NTP, Syslog, and SNMP services on a single server, while DNS is implemented on a dedicated server. This approach keeps the topology simple while separating name resolution from network management functions. In larger production environments, greater service distribution and redundancy should be considered.

NTP – Time Synchronization: A hierarchical structure was implemented to demonstrate both direct and cascading synchronization. R1, R2, R3, and SWDIST synchronize directly with the central NTP server, while SW1 and SW2 use SWDIST, and SW4 uses R3 as their time source. Authentication using shared trusted keys was also configured where supported.

Syslog – Centralized Log Collection: All network devices send log messages to the central server, maintaining the default severity level (Informational, level 6, and more severe messages). The service timestamps log datetime msec command was also enabled to include NTP-synchronized dates and timestamps in log messages.

SNMP – Network Monitoring and Remote Management: Network devices use a Read-Only community for centralized monitoring. Only SWDIST has an additional Read-Write community, used to verify SNMP SET operations by remotely changing the device hostname through the MIB Browser. SNMPv1 was used for testing due to limitations observed in Cisco Packet Tracer's simulation of SNMPv3.

DNS – Name Resolution: The dedicated DNS server contains records mapping internal network device names to their respective IP addresses, enabling centralized name resolution.

#### Prerequisites 
Lab09 - OSPF Multi-Area Routing and Path Selection
## Topology
![Lab 14 Topology](Lab15_Network_Management_and_Infrastructure_Services.png)

## Technologies
- Cisco Devices
- Cisco IOS
- IPv4
- HSRP
- OSPF
- Static Route
- Static NAT
- Dynamic NAT
- NAT Overload/PAT
- Named Standard ACLs for NAT Classification
  
## Verification
- show running-config
- show startup-config
- show ip access-list
- show ip interface
- show ip nat translations
- show ip nat statistics
- show ip route
- show standby brief
- Tracert
- Generate traffic across NAT boundary to verify translation (ping)

![Lab 14 failover](Lab14_failover.svg)

  
## Key Takeaways
This lab highlighted the fundamental role of HSRP and other First-Hop Redundancy Protocols (FHRPs) in maintaining network connectivity when a default gateway becomes unavailable.

It also demonstrated how network redundancy depends not only on individual protocols, but on their effective coordination. By combining HSRP, interface tracking, OSPF, and static routing, it was possible to define specific failover behaviors for different network failure scenarios.

A key takeaway was the ability to influence traffic paths through careful configuration of routing preferences, HSRP priorities, and tracking mechanisms, allowing the network to respond to failures according to the intended design.

Testing single and multiple device failures was essential to validate the solution, identify potential weaknesses, and verify that alternative paths were actually used as expected.

A more advanced implementation using IP SLA, combined with object tracking, could further improve failure detection by monitoring actual network reachability rather than relying primarily on interface status and routing information, enabling more precise failover decisions.
