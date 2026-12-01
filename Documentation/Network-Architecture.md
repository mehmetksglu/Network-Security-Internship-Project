\# Network Architecture



\## 1. Project Overview



This project implements a segmented virtual network using pfSense CE. The network is divided into three security zones: LAN, DMZ, and Management.



Firewall rules control communication between these zones. Security tests were performed using Kali Linux, Ubuntu Server, Nmap, and network connectivity tools.



\## 2. Virtual Environment



The project uses the following systems:



\- Oracle VirtualBox 7.2.20

\- pfSense CE 2.9.1

\- Kali Linux

\- Ubuntu Server 24.04.5 LTS

\- Windows 11 host



All network devices run in a virtual environment. No physical network hardware is required.



\## 3. Network Architecture



The pfSense firewall connects the three internal networks and the external WAN network.



| Interface | VirtualBox Network | IP Address | Purpose |

|---|---|---|---|

| WAN | NAT | 10.0.2.15/24 | External connectivity |

| LAN | NS\_LAN | 192.168.10.1/24 | Internal client network |

| DMZ | NS\_DMZ | 192.168.20.1/24 | Server network |

| Management (OPT2) | Host-only | 192.168.43.2/24 | Firewall administration |



\### LAN Network



\- Network: 192.168.10.0/24

\- pfSense address: 192.168.10.1

\- Kali Linux address: 192.168.10.100

\- VirtualBox network: NS\_LAN



\### DMZ Network



\- Network: 192.168.20.0/24

\- pfSense address: 192.168.20.1

\- Ubuntu Server address: 192.168.20.10

\- VirtualBox network: NS\_DMZ



\### Management Network



\- Network: 192.168.43.0/24

\- Windows host address: 192.168.43.1

\- pfSense address: 192.168.43.2

\- VirtualBox network: Host-only



\## 4. Virtual Machines



\### pfSense Firewall



pfSense CE 2.9.1 acts as the central firewall. It manages traffic between the network zones and provides firewall logging.



\### Kali Linux



Kali Linux is connected to the LAN network and is used for network scanning and security testing.



\- IP address: 192.168.10.100

\- Network: NS\_LAN



\### Ubuntu DMZ Server



Ubuntu Server 24.04.5 LTS is connected to the DMZ network.



\- IP address: 192.168.20.10/24

\- Default gateway: 192.168.20.1

\- Network interface: enp0s3



The server's NAT adapter was removed after installation. Its network traffic is handled through pfSense.



OpenSSH Server is installed and used for SSH connectivity tests.



\## 5. Firewall Configuration



The following firewall rules were configured and tested:



\### LAN Rules



\- Block LAN access to the Ubuntu server's SSH service (TCP port 22).

\- Block LAN access to the pfSense Management HTTPS interface (TCP port 443).



\### DMZ Rules



\- Block communication from the DMZ network to the LAN network.

\- Allow the Ubuntu server to send ICMP requests to the pfSense firewall.

\- Allow ICMP connectivity tests from the Ubuntu server.

\- Allow DNS queries from the Ubuntu server.



\### Management Rules



\- Allow the Windows host (192.168.43.1) to access the pfSense web interface over HTTPS.



The firewall rules were tested, and the corresponding firewall logs were checked.



\## 6. Connectivity and Security Tests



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



Nmap was used to scan services and ports. Netcat was used for SSH connectivity tests.



\## 7. Project Status



The virtual network has been implemented and the initial security tests have been completed.



The project includes:



\- Virtual network architecture

\- pfSense firewall configuration

\- LAN, DMZ, and Management separation

\- Firewall rule implementation

\- Network scanning and connectivity tests

\- Firewall log analysis

\- Screenshots and technical documentation



Detailed test results are available in `Results/Firewall-Testing-Results.md`.

