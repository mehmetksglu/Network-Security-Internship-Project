# Network Security Test Commands

## 1. Overview

These are the commands I used to test network connectivity, service availability and firewall rules in the virtual network security project.

## 2. Testing Environment

- Kali Linux: LAN network (192.168.10.100)
- Ubuntu Server: DMZ network (192.168.20.10)
- pfSense LAN: 192.168.10.1
- pfSense DMZ: 192.168.20.1
- pfSense Management: 192.168.43.2

## 3. Kali Linux Commands

### Check Network Configuration

```bash
ip -br addr
```

Shows the network interfaces and their IP addresses.

### Test pfSense LAN Connectivity

```bash
ping -c 4 192.168.10.1
```

Checks that Kali Linux can reach the pfSense LAN interface.

### Test Ubuntu DMZ Connectivity

```bash
ping -c 4 192.168.20.10
```

Checks that Kali Linux can reach the Ubuntu DMZ server.

### Scan Ubuntu Services

```bash
nmap -sV 192.168.20.10
```

Finds open ports and identifies the services on them.

### Test SSH Port

```bash
nmap -sV -p 22 192.168.20.10
```

Tells you whether SSH port 22 is open, filtered or closed.

### Test Management HTTPS Access

```bash
nmap -sV -p 443 192.168.43.2
```

Checks whether the LAN can reach the pfSense management HTTPS port.

## 4. Ubuntu Server Commands

### Check Network Configuration

```bash
ip -br addr
```

Shows Ubuntu's network interfaces and IP addresses.

### Test pfSense DMZ Connectivity

```bash
ping -c 4 192.168.20.1
```

Checks that Ubuntu can reach the pfSense DMZ interface.

### Test Internet Connectivity

```bash
ping -c 4 1.1.1.1
```

Checks whether the Ubuntu server can send ICMP requests to an external IP address.

### Test DNS Resolution

```bash
ping -c 4 google.com
```

Checks whether DNS resolution works.

### Test Connectivity to Kali Linux

```bash
ping -c 4 192.168.10.100
```

Tests ICMP traffic from the DMZ to the LAN.

### Test SSH Access to Kali Linux

```bash
nc -zv -w 5 192.168.10.100 22
```

Checks whether Ubuntu can reach TCP port 22 on Kali Linux.

## 5. Kali Linux SSH Service

To start the SSH service on Kali Linux:

```bash
sudo systemctl start ssh
```

To check its status:

```bash
sudo systemctl status ssh
```

To make sure SSH is listening on port 22:

```bash
sudo ss -tlnp | grep ':22'
```

## 6. Expected Test Results

| Test | Expected result |
|---|---|
| Kali to pfSense LAN | Successful |
| Kali to Ubuntu DMZ | Successful |
| LAN to DMZ SSH with block rule | Filtered |
| LAN to Management HTTPS with block rule | Filtered |
| Windows host to Management HTTPS | Allowed |
| Ubuntu to pfSense DMZ | Successful |
| Ubuntu ICMP connectivity test to external IP | Successful |
| Ubuntu to Kali after blocking rule | Blocked |
| Ubuntu to Kali SSH after blocking rule | Timed out |

## 7. Notes

You'll only get these results if the pfSense firewall rules are enabled and applied.

Nmap reports a port as filtered when firewall filtering stops it from working out whether the port is open.

If the netcat SSH test times out, the connection attempt didn't finish within the time limit.