\# pfSense Firewall Rules Configuration



\## 1. Overview



The virtual network is divided into three security zones:



\- LAN: 192.168.10.0/24

\- DMZ: 192.168.20.0/24

\- Management: 192.168.43.0/24



The pfSense firewall controls traffic between these zones. Firewall rules are used to allow required services and block unauthorized connections.



\## 2. LAN Firewall Rules



\### Rule 1: Block LAN to Management HTTPS



\- Interface: LAN

\- Action: Block

\- Protocol: TCP

\- Source: LAN subnets

\- Destination: 192.168.43.2

\- Destination port: 443 (HTTPS)

\- Description: Block LAN to Management HTTPS



Purpose: Prevents devices in the LAN network from accessing the pfSense management interface over HTTPS.



\### Rule 2: Block LAN to DMZ SSH



\- Interface: LAN

\- Action: Block

\- Protocol: TCP

\- Source: LAN subnets

\- Destination: 192.168.20.10

\- Destination port: 22 (SSH)

\- Description: Block LAN to DMZ SSH



Purpose: Prevents LAN devices from accessing the Ubuntu DMZ server through SSH.



\## 3. DMZ Firewall Rules



\### Rule 1: Block DMZ to LAN



\- Interface: DMZ

\- Action: Block

\- Protocol: Any

\- Source: DMZ subnets

\- Destination: LAN subnets

\- Description: Block DMZ to LAN



Purpose: Prevents devices in the DMZ network from initiating connections to devices in the LAN network.



\### Rule 2: Allow Ubuntu DMZ Server to Ping pfSense



\- Interface: DMZ

\- Action: Pass

\- Protocol: ICMP Echo Request

\- Source: 192.168.20.10

\- Destination: This Firewall

\- Description: Allow Ubuntu DMZ server to ping pfSense



Purpose: Allows the Ubuntu server to test connectivity with the pfSense DMZ interface.



\### Rule 3: Allow Ubuntu DMZ ICMP Connectivity Tests



\- Interface: DMZ

\- Action: Pass

\- Protocol: ICMP Echo Request

\- Source: 192.168.20.10

\- Destination: Any

\- Description: Allow Ubuntu DMZ internet access



Purpose: Allows ICMP-based connectivity tests from the Ubuntu server. This rule does not permit all types of internet traffic.



\### Rule 4: Allow Ubuntu DNS Queries



\- Interface: DMZ

\- Action: Pass

\- Protocol: TCP/UDP

\- Source: 192.168.20.10

\- Destination: Any

\- Destination port: 53 (DNS)

\- Description: Allow Ubuntu DNS queries



Purpose: Allows the Ubuntu server to send DNS queries.



\## 4. Management Firewall Rules



\### Rule 1: Allow Windows Host to Access pfSense GUI



\- Interface: OPT2 (Management)

\- Action: Pass

\- Protocol: TCP

\- Source: 192.168.43.1

\- Destination: This Firewall

\- Destination port: 443 (HTTPS)

\- Description: Allow Windows host to access pfSense GUI



Purpose: Allows the Windows host to securely access the pfSense web management interface.



\## 5. Default Firewall Policy



Traffic that does not match an explicitly permitted rule is handled by the pfSense default deny policy.



This helps prevent unauthorized communication between network zones.

