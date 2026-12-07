# Network Architecture

## 1. Project Overview

This project builds a segmented virtual network with pfSense CE. There are three security zones: LAN, DMZ and Management.

Firewall rules decide how these zones talk to each other. I ran the security tests with Kali Linux, Ubuntu Server, Nmap and network connectivity tools.

## 2. Virtual Environment

The project uses these systems:

- Oracle VirtualBox 7.2.20
- pfSense CE 2.9.1
- Kali Linux
- Ubuntu Server 24.04.5 LTS
- Windows 11 host

All network devices are virtual. You don't need any physical network hardware.

## 3. Network Architecture

The pfSense firewall connects the three internal networks and the external WAN network.

| Interface | VirtualBox Network | IP Address | Purpose |
|---|---|---|---|
| WAN | NAT | 10.0.2.15/24 | External connectivity |
| LAN | NS_LAN | 192.168.10.1/24 | Internal client network |
| DMZ | NS_DMZ | 192.168.20.1/24 | Server network |
| Management (OPT2) | Host-only | 192.168.43.2/24 | Firewall administration |

### LAN Network

- Network: 192.168.10.0/24
- pfSense address: 192.168.10.1
- Kali Linux address: 192.168.10.100
- VirtualBox network: NS_LAN

### DMZ Network

- Network: 192.168.20.0/24
- pfSense address: 192.168.20.1
- Ubuntu Server address: 192.168.20.10
- VirtualBox network: NS_DMZ

### Management Network

- Network: 192.168.43.0/24
- Windows host address: 192.168.43.1
- pfSense address: 192.168.43.2
- VirtualBox network: Host-only

## 4. Virtual Machines

### pfSense Firewall

pfSense CE 2.9.1 is the central firewall. It manages traffic between the zones and logs firewall activity.

### Kali Linux

Kali Linux sits on the LAN. I use it for network scanning and security testing.

- IP address: 192.168.10.100 (DHCP)
- Network: NS_LAN

### Ubuntu DMZ Server

Ubuntu Server 24.04.5 LTS is connected to the DMZ network.

- IP address: 192.168.20.10/24
- Default gateway: 192.168.20.1
- Network interface: enp0s3

I removed the server's extra NAT adapter after installation. Its traffic now goes through pfSense.

OpenSSH Server is installed for the SSH connectivity tests.

## 5. Firewall Configuration

I configured and tested these firewall rules:

### LAN Rules

- Block LAN access to SSH on the Ubuntu server (TCP port 22).
- Block LAN access to the pfSense Management HTTPS interface (TCP port 443).

### DMZ Rules

- Block traffic from the DMZ network to the LAN network.
- Allow the Ubuntu server to send ICMP requests to the pfSense firewall.
- Allow ICMP connectivity tests from the Ubuntu server.
- Allow DNS queries from the Ubuntu server.

### Management Rules

- Allow the Windows host (192.168.43.1) to open the pfSense web interface over HTTPS.

I tested the rules and checked the matching firewall logs.

## 6. Connectivity and Security Tests

| Test | Result |
|---|---|
| Ubuntu to pfSense DMZ interface | Successful |
| Ubuntu to internet using ICMP | Successful |
| Ubuntu DNS resolution | Successful |
| LAN to DMZ SSH before blocking | Open |
| LAN to DMZ SSH after blocking | Filtered |
| LAN to Management HTTPS after blocking | Filtered |
| Windows host to pfSense HTTPS | Allowed |
| DMZ to LAN ICMP after blocking | Blocked |
| DMZ to LAN SSH after blocking | Blocked |
| Firewall log verification | Successful |

I used Nmap to scan services and ports, and Netcat for the SSH connectivity tests.

## 7. Project Status

The virtual network is up and the security tests are done.

The project includes:

- Virtual network architecture
- pfSense firewall configuration
- LAN, DMZ and Management separation
- Firewall rule implementation
- Network scanning and connectivity tests
- Firewall log analysis
- Screenshots and technical documentation

You'll find the detailed test results in `Results/Firewall-Testing-Results.md`.