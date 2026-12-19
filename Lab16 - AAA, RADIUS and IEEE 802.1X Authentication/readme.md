
# Lab16 - AAA, RADIUS and IEEE 802.1X Authenticationreadme

## Objective 
Implementation of a centralized AAA authentication system using a RADIUS server to secure administrative SSH access to network devices, and implementation of IEEE 802.1X authentication on switch access ports to ensure that only successfully authenticated devices are granted network access.

### Design Note
The architecture centralizes NTP, Syslog, and SNMP services on a single server, while DNS is implemented on a dedicated server. This approach keeps the topology simple while separating name resolution from network management functions. In larger production environments, greater service distribution and redundancy should be considered.

NTP – Time Synchronization: A hierarchical structure was implemented to demonstrate both direct and cascading synchronization. R1, R2, R3, and SWDIST synchronize directly with the central NTP server, while SW1 and SW2 use SWDIST, and SW4 uses R3 as their time source. Authentication using shared trusted keys was also configured where supported.

Syslog – Centralized Log Collection: All network devices send log messages to the central server, maintaining the default severity level (Informational, level 6, and more severe messages). The service timestamps log datetime msec command was also enabled to include each device's local date and time in log messages, with device clocks synchronized across the network using NTP.

SNMP – Network Monitoring and Remote Management: Network devices use a Read-Only community for centralized monitoring. Only SWDIST has an additional Read-Write community, used to verify SNMP SET operations by remotely changing the device hostname through the MIB Browser. SNMPv1 was used for testing due to limitations observed in Cisco Packet Tracer's simulation of SNMPv3.

DNS – Name Resolution: The dedicated DNS server contains records mapping internal network device names to their respective IP addresses, enabling centralized name resolution.

#### Prerequisites 
Lab09 - OSPF Multi-Area Routing and Path Selection
## Topology
![Lab 16 Topology](Lab16_AAA,_RADIUS_and_IEEE_802.1X_Authentication.png)

## Technologies
- Cisco Devices
- Cisco IOS
- IPv4
- OSPFv2
- AAA
- RADIUS
- Dot1X
- SSH

## Verification
- show running-config
- show startup-config
- show ntp Status
- show ntp associations
- show clock detail
- show logging
- Syslog Server: Verification of centralized log collection and timestamps.
- SNMP MIB Browser: Verification of GET operations and remote device management throught SNMP SET.
- Ping tests to internal devices using hostnames to verify DNS resolution.
  
## Key Takeaways
### Key Takeaways

This lab demonstrated how NTP, Syslog, SNMP, and DNS support centralized network management and monitoring.

It also highlighted the importance of NTP synchronization and timestamps for clearer, more organized, and chronologically consistent Syslog messages.

Finally, it demonstrated the difference between SNMP Read-Only monitoring and Read-Write operations, as well as the limitations of Packet Tracer in simulating advanced SNMP features.
