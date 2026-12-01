\# Network Security Test Commands



\## 1. Overview



This document contains the commands used to test network connectivity, service availability, and firewall rules in the virtual network security project.



\## 2. Testing Environment



\- Kali Linux: LAN network (192.168.10.100)

\- Ubuntu Server: DMZ network (192.168.20.10)

\- pfSense LAN: 192.168.10.1

\- pfSense DMZ: 192.168.20.1

\- pfSense Management: 192.168.43.2



\## 3. Kali Linux Commands



\### Check Network Configuration



```bash

ip -br addr

```



Displays the network interfaces and assigned IP addresses.



\### Test pfSense LAN Connectivity



```bash

ping -c 4 192.168.10.1

```



Checks connectivity between Kali Linux and the pfSense LAN interface.



\### Test Ubuntu DMZ Connectivity



```bash

ping -c 4 192.168.20.10

```



Checks connectivity between Kali Linux and the Ubuntu DMZ server.



\### Scan Ubuntu Services



```bash

nmap -sV 192.168.20.10

```



Detects open ports and identifies available services.



\### Test SSH Port



```bash

nmap -sV -p 22 192.168.20.10

```



Checks whether SSH port 22 is open, filtered, or closed.



\### Test Management HTTPS Access



```bash

nmap -sV -p 443 192.168.43.2

```



Checks whether the pfSense management HTTPS port is accessible from the LAN.



\## 4. Ubuntu Server Commands



\### Check Network Configuration



```bash

ip -br addr

```



Displays the Ubuntu network interfaces and IP addresses.



\### Test pfSense DMZ Connectivity



```bash

ping -c 4 192.168.20.1

```



Checks connectivity between Ubuntu and the pfSense DMZ interface.



\### Test Internet Connectivity



```bash

ping -c 4 1.1.1.1

```



Checks external IP connectivity.



\### Test DNS Resolution



```bash

ping -c 4 google.com

```



Checks whether DNS resolution works.



\### Test Connectivity to Kali Linux



```bash

ping -c 4 192.168.10.100

```



Tests ICMP communication from the DMZ to the LAN.



\### Test SSH Access to Kali Linux



```bash

nc -zv -w 5 192.168.10.100 22

```



Checks whether TCP port 22 on Kali Linux is reachable from Ubuntu.



\## 5. Kali Linux SSH Service



To start the SSH service on Kali Linux:



```bash

sudo systemctl start ssh

```



To check its status:



```bash

sudo systemctl status ssh

```



To verify that SSH is listening on port 22:



```bash

sudo ss -tlnp | grep ':22'

```



\## 6. Expected Test Results



| Test | Expected result |

|---|---|

| Kali to pfSense LAN | Successful |

| Kali to Ubuntu DMZ | Successful |

| LAN to DMZ SSH with block rule | Filtered |

| LAN to Management HTTPS with block rule | Filtered |

| Windows host to Management HTTPS | Allowed |

| Ubuntu to pfSense DMZ | Successful |

| Ubuntu to Internet | Successful |

| Ubuntu to Kali after blocking rule | Blocked |

| Ubuntu to Kali SSH after blocking rule | Timed out |



\## 7. Notes



The test results depend on the pfSense firewall rules being enabled and applied.



Nmap reports a filtered port when firewall filtering prevents it from determining whether the port is open.



A timeout from the netcat SSH test indicates that the connection attempt did not complete within the specified time.

