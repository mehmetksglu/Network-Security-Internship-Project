\# Firewall Testing Results



\## Test Environment



\- Firewall: pfSense CE 2.9.1

\- Testing machine: Kali Linux

\- DMZ server: Ubuntu Server 24.04.5

\- LAN network: 192.168.10.0/24

\- DMZ network: 192.168.20.0/24



\## Test Results



| Test | Source | Destination | Result |

|---|---|---|---|

| LAN connectivity | Kali | pfSense LAN (192.168.10.1) | Successful |

| LAN to DMZ connectivity | Kali | Ubuntu (192.168.20.10) | Successful |

| Initial SSH scan | Kali | Ubuntu port 22 | Open |

| SSH blocking rule enabled | Kali | Ubuntu port 22 | Filtered |

| Firewall log verification | Kali | Ubuntu port 22 | Block rule matched |



\### Analysis



The first Nmap scan showed SSH port 22 open on the Ubuntu server.



Once I enabled the pfSense rule "Block LAN to DMZ SSH", Nmap reported port 22 as filtered. The pfSense firewall logs showed the same thing: the traffic hit the blocking rule.



So pfSense can control what passes between the LAN and the DMZ.



\## Additional Security Tests



\### LAN to Management Network



| Test | Source | Destination | Result |

|---|---|---|---|

| Initial HTTPS scan | Kali | pfSense Management (192.168.43.2:443) | Open |

| LAN to Management blocking rule enabled | Kali | pfSense Management (port 443) | Filtered |

| Windows management access | Windows host | pfSense Management (port 443) | Allowed |

| Firewall log verification | Kali | pfSense Management (port 443) | Block rule matched |



\### DMZ to LAN



| Test | Source | Destination | Result |

|---|---|---|---|

| Initial ping test | Ubuntu DMZ | Kali LAN | Successful |

| Initial SSH test | Ubuntu DMZ | Kali LAN (port 22) | Blocked by default deny |

| Explicit blocking rule enabled | Ubuntu DMZ | Kali LAN | Ping blocked |

| SSH test after rule | Ubuntu DMZ | Kali LAN (port 22) | Timed out |

| Firewall log verification | Ubuntu DMZ | Kali LAN (port 22) | Block DMZ to LAN rule matched |



\### Analysis



The tests confirmed that pfSense controls traffic between the three network zones.



The LAN blocking rules cut off access to SSH on the DMZ server and to the Management HTTPS interface. The Windows host could still get into the Management interface.



The explicit DMZ-to-LAN rule blocked both ICMP and SSH traffic from the Ubuntu server to the Kali machine. Logs confirmed it. The traffic matched the intended blocking rule.

