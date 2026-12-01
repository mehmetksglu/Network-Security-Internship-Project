\# Network Security Internship Project



\## Project Title



\*\*Network Segmentation and Firewall-Based Security Implementation\*\*



\## 1. Project Description



This project focuses on improving network security through network segmentation and firewall configuration.



A virtual network environment was designed and implemented using Oracle VirtualBox and pfSense CE to simulate a small company network.



The network is divided into three security zones: LAN, DMZ, and Management. Communication between these zones is controlled by firewall rules.



Security tests were performed using Kali Linux, Ubuntu Server, Nmap, and network connectivity tools to verify the firewall configuration and evaluate the effectiveness of the applied security rules.



\## 2. Project Objectives



\- Design and implement a segmented virtual network architecture.

\- Configure pfSense as the central firewall.

\- Separate the network into LAN, DMZ, and Management zones.

\- Control communication between network segments.

\- Identify available services using Nmap.

\- Test allowed and blocked network connections.

\- Analyze firewall logs and security test results.

\- Document the configuration and testing procedures.



\## 3. Network Architecture



The virtual environment consists of three internal network zones and an external WAN connection.



| Network Zone | Network Address | Description |

|---|---|---|

| LAN | 192.168.10.0/24 | Internal client network |

| DMZ | 192.168.20.0/24 | Server network |

| Management | 192.168.43.0/24 | Firewall management network |



\### Virtual Machines and Devices



| Device | Role | IP Address |

|---|---|---|

| pfSense | Firewall | 192.168.10.1 / 192.168.20.1 / 192.168.43.2 |

| Kali Linux | Security testing machine | 192.168.10.100 |

| Ubuntu Server | DMZ server | 192.168.20.10 |

| Windows Host | Management access | 192.168.43.1 |



\## 4. Tools and Technologies



\- Oracle VirtualBox

\- pfSense CE 2.9.1

\- Kali Linux

\- Ubuntu Server 24.04.5 LTS

\- Nmap

\- Netcat

\- OpenSSH

\- Git and GitHub



\## 5. Security Implementation



The following firewall rules were configured and tested:



\- Block LAN access to the DMZ server's SSH service.

\- Block LAN access to the Management HTTPS interface.

\- Block communication from the DMZ network to the LAN network.

\- Allow the Windows host to access the pfSense management interface.

\- Allow required DNS and connectivity tests from the Ubuntu DMZ server.



Firewall logs were examined to verify that traffic matched the intended rules.



\## 6. Security Testing



The following tests were performed:



\- Network connectivity tests between LAN, DMZ, and pfSense.

\- Nmap service and port scanning of the Ubuntu server.

\- SSH access testing with firewall rules enabled and disabled.

\- HTTPS access testing to the pfSense management interface.

\- DMZ-to-LAN ICMP and SSH blocking tests.

\- Firewall log analysis.



The results confirmed that the configured firewall rules successfully blocked the selected unauthorized connections while preserving the required management and connectivity access.



Detailed results are available in `Results/Firewall-Testing-Results.md`.



## 7. Project Structure

```text
Network-Security-Internship-Project/
│
├── Configuration/
│   ├── firewall-rules/
│   └── Firewall-Rules.md
│
├── Documentation/
│   ├── Installation-Guide.md
│   └── Network-Architecture.md
│
├── Results/
│   └── Firewall-Testing-Results.md
│
├── Screenshots/
│   ├── 01-pfsense-dashboard.png
│   └── ...
│
├── Scripts/
│   └── Test-Commands.md
│
└── README.md
```


\## 8. Requirements



\- Oracle VirtualBox

\- pfSense CE installation image

\- Kali Linux virtual machine

\- Ubuntu Server 24.04.5 installation image

\- A computer capable of running multiple virtual machines



## 9. Installation and Execution

Follow these steps to install and run the project:

1. Install Oracle VirtualBox.
2. Create the pfSense virtual machine and configure its network adapters.
3. Create the LAN, DMZ, and Management networks.
4. Install and configure Kali Linux in the LAN network.
5. Install and configure Ubuntu Server in the DMZ network.
6. Configure the pfSense firewall rules according to `Configuration/Firewall-Rules.md`.
7. Follow the commands in `Scripts/Test-Commands.md` to perform connectivity and security tests.
8. Compare the results with the documentation in the `Results` directory.

For detailed installation and configuration instructions, refer to:

- `Documentation/Installation-Guide.md`
- `Documentation/Network-Architecture.md`



\## 10. Project Status



\*\*Implementation and initial security testing completed.\*\*



The virtual network was configured, firewall rules were implemented, and security tests were performed.



The configuration, test commands, screenshots, and results are documented in this repository.



\## 11. Author



mehmetksglu

