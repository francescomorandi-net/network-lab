
# Lab16 - AAA, RADIUS and IEEE 802.1X Authenticationreadme

## Objective 
Implementation of a centralized AAA authentication system using a RADIUS server to secure administrative SSH access to network devices, and implementation of IEEE 802.1X authentication on switch access ports to ensure that only successfully authenticated devices are granted network access.

### Design Note

This lab introduces a centralized authentication system based on AAA and RADIUS, integrated into the existing network infrastructure to secure both administrative access to network devices and endpoint connections to switch access ports.

Administrative SSH authentication is handled by a centralized RADIUS server, avoiding exclusive reliance on local credentials configured on individual network devices.

IEEE 802.1X authentication is implemented on switch access ports. In this architecture, endpoints act as *supplicants*, switches act as *authenticators*, and the RADIUS server acts as the *authentication server*. Switches allow normal network traffic only after successful authentication.

To demonstrate access control functionality, PC3 was intentionally configured with incorrect credentials. The device fails IEEE 802.1X authentication and cannot communicate through the controlled port, as demonstrated by unsuccessful ping tests.

During configuration, multiple IP addresses associated with network device interfaces were registered as RADIUS clients on the server. This approach was adopted due to Cisco Packet Tracer limitations, which do not allow explicit selection of the source IP address used for RADIUS communication.

#### Prerequisites 
Lab15 - Network Management and Infrastructure Services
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
- Verify SSH access from endpoints to each network device using RADIUS authentication
- Verify end-to-end connectivity using ping from all hosts, including PC3 with intentionally incorrect IEEE 802.1X credentials,
   to confirm that unauthorized network access is denied

  
## Key Takeaways
This lab highlights the importance of centralized authentication in managing enterprise network security, allowing access control through a single RADIUS server.

The integration of AAA/RADIUS with SSH and IEEE 802.1X enabled the implementation of two distinct levels of access control: securing administrative access to network devices and authenticating endpoints on switch access ports.

The verification tests demonstrated the correct operation of both mechanisms, showing how IEEE 802.1X authentication prevents devices without valid credentials from gaining normal network access.
