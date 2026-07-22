# SecureConnect v2 - pfSense Firewall, DMZ & Network Segmentation Lab

## 1. Project Overview

**SecureConnect v2** is a virtual network security lab built with **VirtualBox**, **pfSense CE**, and **Lubuntu virtual machines**.

The goal of this project is to simulate a small enterprise network protected by a real firewall.  
The network is segmented into several security zones:

- **WAN**: Internet access through VirtualBox NAT
- **LAN**: internal enterprise network
- **DMZ**: isolated zone hosting a web server
- **GUEST**: isolated guest network

This lab is the second version of the SecureConnect project.  
The first version was built in Cisco Packet Tracer with VLANs, ACLs, DHCP, DNS, SSH and port-security.  
This second version moves to a more realistic firewall-based architecture using **pfSense**.

---

## 2. Project Objectives

The main objectives of this lab are:

- Install and configure **pfSense CE 2.8.1** in VirtualBox
- Create a firewall with multiple network interfaces
- Build a segmented enterprise network with LAN, DMZ and GUEST zones
- Configure static IP addressing on pfSense interfaces
- Configure DHCP for client networks
- Deploy a web server inside the DMZ
- Create firewall rules between security zones
- Test network isolation and allowed communications
- Document the full architecture and validation tests
- Prepare the project for a future **High Availability** extension

---

## 3. Technologies Used

| Technology | Role |
|---|---|
| VirtualBox | Virtualization platform |
| pfSense CE 2.8.1 | Firewall and routing system |
| Lubuntu 26.04 | Client and server virtual machines |
| Python HTTP Server | Simple web server in the DMZ |
| Firefox | Access to pfSense web interface and DMZ web server |
| ICMP / ping | Connectivity and firewall rule testing |

---

## 4. Network Architecture

```text
                         Internet / WAN
                              |
                              |
                         pfSense-FW1
                    10.0.2.15 / em0
                              |
        ------------------------------------------------
        |                      |                       |
       LAN                    DMZ                    GUEST
  192.168.10.0/24       192.168.20.0/24        192.168.30.0/24
        |                      |                       |
   Client-LAN            Server-DMZ             Client-GUEST
 192.168.10.100         192.168.20.10           192.168.30.x
```

The firewall separates the enterprise network into three main internal zones:

```text
LAN   = trusted internal users
DMZ   = isolated server zone
GUEST = isolated guest users
```

---

## 5. VirtualBox Network Design

The pfSense firewall uses four virtual network adapters.

| pfSense Adapter | VirtualBox Mode | Internal Network Name | pfSense Interface | Role |
|---|---|---|---|---|
| Adapter 1 | NAT | - | WAN / em0 | Internet access |
| Adapter 2 | Internal Network | LAN_SCv2 | LAN / em1 | Internal enterprise network |
| Adapter 3 | Internal Network | DMZ_SCv2 | DMZ / em2 | DMZ server network |
| Adapter 4 | Internal Network | GUEST_SCv2 | GUEST / em3 | Guest network |

Client and server VMs are connected to the correct internal network depending on their role.

---

## 6. Virtual Machines

| VM Name | Role | Network | IP Address |
|---|---|---|---|
| pfSense-FW1 | Firewall | WAN / LAN / DMZ / GUEST | Multiple interfaces |
| Client-LAN | Internal client | LAN_SCv2 | 192.168.10.100 |
| Server-DMZ | Web server | DMZ_SCv2 | 192.168.20.10 |
| Client-GUEST | Guest client | GUEST_SCv2 | 192.168.30.x |

> The same Lubuntu VM can be temporarily moved between LAN and GUEST networks for testing.

---

## 7. Addressing Plan

| Zone | Interface | Network | Gateway / pfSense IP | Role |
|---|---|---|---|---|
| WAN | em0 | VirtualBox NAT | 10.0.2.15/24 | Internet access |
| LAN | em1 | 192.168.10.0/24 | 192.168.10.1 | Enterprise network |
| DMZ | em2 | 192.168.20.0/24 | 192.168.20.1 | Web server zone |
| GUEST | em3 | 192.168.30.0/24 | 192.168.30.1 | Guest network |

---

## 8. pfSense Installation Summary

pfSense was installed as a VirtualBox virtual machine.

Recommended VM settings used in this lab:

```text
VM Name: pfSense-FW1
OS Type: BSD / FreeBSD 64-bit
RAM: 2048 MB
CPU: 1
Disk: 16 GB
File System: ZFS
Version: pfSense CE 2.8.1
```

During installation:

```text
WAN interface: em0
LAN interface: em1
OPT1 interface: em2
OPT2 interface: em3
```

After installation, `OPT1` and `OPT2` were renamed:

```text
OPT1 -> DMZ
OPT2 -> GUEST
```

---

## 9. pfSense Interfaces

Final pfSense interfaces:

```text
WAN   -> em0 -> 10.0.2.15/24
LAN   -> em1 -> 192.168.10.1/24
DMZ   -> em2 -> 192.168.20.1/24
GUEST -> em3 -> 192.168.30.1/24
```

![pfSense Dashboard Interfaces](captures/01-pfsense-dashboard-interfaces.png)

---

## 10. Initial pfSense Wizard Configuration

The pfSense web interface was accessed from `Client-LAN` using:

```text
https://192.168.10.1
```

Default credentials were changed during the setup wizard.

General configuration:

```text
Hostname: pfsense-fw1
Domain: secureconnect.local
Timezone: Africa/Casablanca
WAN Type: DHCP
LAN IP: 192.168.10.1/24
```

For the VirtualBox lab, WAN protection options were disabled:

```text
Block RFC1918 Private Networks: disabled
Block bogon networks: disabled
```

This was necessary because VirtualBox NAT provides a private WAN address.

---

## 11. Firewall Security Policy

The security policy of the lab is:

```text
LAN   -> DMZ      allowed
LAN   -> Internet allowed

GUEST -> LAN      blocked
GUEST -> DMZ      blocked
GUEST -> Internet allowed

DMZ   -> LAN      blocked
DMZ   -> GUEST    blocked
DMZ   -> Internet allowed
```

This follows a common enterprise segmentation model:

- internal users can access required services
- guests are isolated from internal resources
- servers in the DMZ are isolated from the LAN
- each zone has controlled Internet access

---

## 12. GUEST Firewall Rules

The GUEST network must be isolated from internal networks but allowed to access the Internet.

| Order | Action | Source | Destination | Description |
|---|---|---|---|---|
| 1 | Block | GUEST subnets | LAN subnets | Block GUEST to LAN |
| 2 | Block | GUEST subnets | DMZ subnets | Block GUEST to DMZ |
| 3 | Pass | GUEST subnets | Any | Allow GUEST to Internet |

![pfSense GUEST Rules](captures/02-pfsense-rules-guest.png)

---

## 13. DMZ Firewall Rules

The DMZ can access the Internet but cannot initiate traffic to LAN or GUEST networks.

| Order | Action | Source | Destination | Description |
|---|---|---|---|---|
| 1 | Block | DMZ subnets | LAN subnets | Block DMZ to LAN |
| 2 | Block | DMZ subnets | GUEST subnets | Block DMZ to GUEST |
| 3 | Pass | DMZ subnets | Any | Allow DMZ to Internet |

![pfSense DMZ Rules](captures/03-pfsense-rules-dmz.png)

---

## 14. DMZ Web Server

A simple web server was deployed inside the DMZ.

Server configuration:

```text
Server name: Server-DMZ
Network: DMZ_SCv2
IP address: 192.168.20.10/24
Gateway: 192.168.20.1
```

Temporary IP configuration used in Lubuntu:

```bash
sudo ip addr flush dev enp0s3
sudo ip addr add 192.168.20.10/24 dev enp0s3
sudo ip link set enp0s3 up
sudo ip route add default via 192.168.20.1
```

A simple web page was created:

```bash
mkdir web-dmz
cd web-dmz
echo "<h1>SecureConnect v2 - DMZ Web Server</h1><p>Serveur web dans la DMZ : 192.168.20.10</p>" > index.html
sudo python3 -m http.server 80
```

The web server listens on:

```text
http://192.168.20.10
```

---

## 15. Validation Tests

### 15.1 Client-LAN IP Address

Client-LAN received an address from the LAN network:

```text
192.168.10.100/24
```

![Client LAN IP](captures/04-client-lan-ip-ok.png)

---

### 15.2 LAN to pfSense and Internet

Client-LAN can reach its gateway and the Internet.

Commands:

```bash
ping -c 4 192.168.10.1
ping -c 4 8.8.8.8
```

Expected result:

```text
0% packet loss
```

![LAN Ping pfSense Internet](captures/05-lan-ping-pfsense-internet-ok.png)

---

### 15.3 LAN to DMZ Server

Client-LAN can reach the DMZ server.

Command:

```bash
ping -c 4 192.168.20.10
```

Expected result:

```text
0% packet loss
```

![LAN Ping DMZ Server](captures/06-lan-ping-dmz-server-ok.png)

---

### 15.4 LAN Access to DMZ Web Server

Client-LAN can access the web server hosted in the DMZ:

```text
http://192.168.20.10
```

![LAN Access DMZ Web](captures/07-lan-access-dmz-web-ok.png)

---

### 15.5 GUEST to pfSense GUEST Interface

The guest client can reach its own gateway.

Command:

```bash
ping -c 4 192.168.30.1
```

Expected result:

```text
0% packet loss
```

![Guest Ping Firewall](captures/08-guest-ping-firewall-ok.png)

---

### 15.6 GUEST Isolation

The GUEST network is blocked from reaching LAN and DMZ networks, but Internet access is allowed.

Commands:

```bash
ping -c 4 192.168.10.1
ping -c 4 192.168.20.1
ping -c 4 8.8.8.8
```

Expected result:

```text
GUEST -> LAN: blocked
GUEST -> DMZ: blocked
GUEST -> Internet: allowed
```

![Guest Block LAN DMZ Internet OK](captures/09-guest-block-lan-dmz-internet-ok.png)

---

### 15.7 GUEST Blocked from DMZ Web Server

The guest client cannot reach the DMZ web server.

Command:

```bash
ping -c 4 192.168.20.10
```

Expected result:

```text
100% packet loss
```

![Guest Block DMZ Server](captures/10-guest-block-dmz-server-ok.png)

---

### 15.8 DMZ Isolation

The DMZ server cannot initiate traffic to LAN or GUEST networks, but it can access the Internet.

Commands:

```bash
ping -c 4 192.168.10.1
ping -c 4 192.168.30.1
ping -c 4 8.8.8.8
```

Expected result:

```text
DMZ -> LAN: blocked
DMZ -> GUEST: blocked
DMZ -> Internet: allowed
```

![DMZ Block LAN Guest Internet OK](captures/11-dmz-block-lan-guest-internet-ok.png)

---

## 16. Test Results Summary

| Test | Result |
|---|---|
| Client-LAN receives LAN IP | Passed |
| Client-LAN reaches pfSense LAN gateway | Passed |
| Client-LAN reaches Internet | Passed |
| Client-LAN reaches DMZ server | Passed |
| Client-LAN accesses DMZ web page | Passed |
| Client-GUEST reaches its own gateway | Passed |
| Client-GUEST blocked from LAN | Passed |
| Client-GUEST blocked from DMZ | Passed |
| Client-GUEST reaches Internet | Passed |
| Server-DMZ blocked from LAN | Passed |
| Server-DMZ blocked from GUEST | Passed |
| Server-DMZ reaches Internet | Passed |

---

## 17. Configuration Backup

A backup of the pfSense configuration was created using:

```text
Diagnostics -> Backup & Restore -> Download configuration as XML
```

The backup file was renamed locally as:

```text
pfsense-fw1-config-backup.xml
```

> This file should not be published in a public GitHub repository because it may contain sensitive configuration data.

---

## 18. Screenshots Naming

The screenshots used in this README are stored in the `captures/` directory.

| Screenshot | File name |
|---|---|
| pfSense dashboard interfaces | `01-pfsense-dashboard-interfaces.png` |
| GUEST firewall rules | `02-pfsense-rules-guest.png` |
| DMZ firewall rules | `03-pfsense-rules-dmz.png` |
| Client-LAN IP address | `04-client-lan-ip-ok.png` |
| LAN ping pfSense and Internet | `05-lan-ping-pfsense-internet-ok.png` |
| LAN ping DMZ server | `06-lan-ping-dmz-server-ok.png` |
| LAN access DMZ web server | `07-lan-access-dmz-web-ok.png` |
| GUEST ping firewall | `08-guest-ping-firewall-ok.png` |
| GUEST blocked from LAN/DMZ, Internet allowed | `09-guest-block-lan-dmz-internet-ok.png` |
| GUEST blocked from DMZ web server | `10-guest-block-dmz-server-ok.png` |
| DMZ blocked from LAN/GUEST, Internet allowed | `11-dmz-block-lan-guest-internet-ok.png` |

---

## 19. Skills Practiced

This project helped practice:

- VirtualBox network modes
- pfSense installation
- Firewall interface assignment
- Static IP addressing
- DHCP configuration
- Network segmentation
- DMZ design
- Firewall rules design
- Traffic filtering between zones
- Connectivity testing with ping
- Web server deployment in a DMZ
- Technical documentation with GitHub

---

## 20. Security Concepts Demonstrated

This lab demonstrates several important security concepts:

- **Network segmentation**: separating LAN, DMZ and GUEST zones
- **Least privilege**: allowing only necessary traffic
- **DMZ isolation**: protecting the LAN if the DMZ server is compromised
- **Guest isolation**: preventing guest users from reaching internal resources
- **Firewall rule ordering**: block rules placed before general allow rules
- **Controlled inter-zone communication**: each zone has a defined security role

---

## 21. Future Improvements: High Availability

The next version of this lab can introduce High Availability with two pfSense firewalls.

Possible future architecture:

```text
                      Internet / WAN
                           |
                    Virtual IP / CARP
                           |
              -----------------------------
              |                           |
        pfSense-FW1                 pfSense-FW2
          Primary                     Backup
              |                           |
              -------- LAN / DMZ / GUEST --
```

Future improvements:

- Add a second pfSense firewall
- Configure CARP virtual IPs
- Configure pfSync between firewalls
- Configure XMLRPC configuration synchronization
- Test failover between FW1 and FW2
- Add NAT port forwarding from WAN to DMZ
- Add monitoring and firewall logs
- Add IDS/IPS with Suricata or Snort

---

## 22. Conclusion

SecureConnect v2 demonstrates how to build a segmented enterprise network using **pfSense**.

The lab validates firewall rules between LAN, DMZ and GUEST zones.  
It also shows how a DMZ can host a web server while remaining isolated from internal networks.

This project provides a strong foundation for a future High Availability firewall architecture.
