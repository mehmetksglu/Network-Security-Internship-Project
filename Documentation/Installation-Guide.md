# Installation Guide

## 1. Introduction

This guide shows you how to install and configure the virtual environment from the Network Security Internship Project.

pfSense works as the firewall here. It splits a small virtual network into LAN, DMZ and Management zones.

Everything runs in Oracle VirtualBox. No physical network devices needed.

## 2. System Requirements

You'll need this software:

- Oracle VirtualBox 7.2 or later
- pfSense CE 2.9.1
- Kali Linux
- Ubuntu Server 24.04.5 LTS
- Windows 11 host

You also need a computer with enough memory and storage to run several virtual machines. How much you give each VM depends on your host.

## 3. Create VirtualBox Networks

Open VirtualBox and create these internal networks:

| Network Name | Type | Purpose |
|---|---|---|
| NS_LAN | Internal Network | LAN |
| NS_DMZ | Internal Network | DMZ |

Also create a Host-only network for Management. In this project, the host-only network uses:

- Windows host: 192.168.43.1
- pfSense Management: 192.168.43.2

The pfSense WAN adapter uses VirtualBox NAT.

In VirtualBox Network Manager, set the Host-only network's subnet to 192.168.43.0/24. The Windows host gets 192.168.43.1 and pfSense gets 192.168.43.2. DHCP is off for this network.

## 4. Create the pfSense Virtual Machine

1. Create a new virtual machine in VirtualBox.
2. Attach the pfSense CE installation image.
3. Give it suitable memory and CPU resources.
4. Add four network adapters:
   - Adapter 1: NAT (WAN)
   - Adapter 2: Internal Network - NS_LAN
   - Adapter 3: Internal Network - NS_DMZ
   - Adapter 4: Host-only Adapter (Management)
5. Install pfSense CE.
6. Assign the interfaces to match the network architecture.
7. Set the interface addresses:

| Interface | IP Address |
|---|---|
| WAN | DHCP from VirtualBox NAT |
| LAN | 192.168.10.1/24 |
| DMZ | 192.168.20.1/24 |
| Management | 192.168.43.2/24 |

## 5. Virtual Machine Hardware Settings

These are the hardware settings I used:

| Virtual Machine | RAM | CPU Cores |
|---|---:|---:|
| pfSense-Firewall | 2048 MB (2 GB) | 2 |
| Kali-Internship | 3072 MB (3 GB) | 2 |
| Ubuntu-DMZ-Server | 2048 MB (2 GB) | 2 |

**Total allocated resources:**

- Memory: 7 GB
- CPU cores: 6

The host computer runs Windows 11 with 16 GB of RAM.

This is just the setup I tested. It isn't a strict minimum, so you may need to adjust the resources for your own machine.

## 6. Create the Kali Linux Virtual Machine

1. Create or import a Kali Linux virtual machine.
2. Connect its network adapter to the internal network NS_LAN.
3. Start Kali Linux.
4. Set the network adapter to get an IP address automatically through DHCP.
5. Check that Kali receives these network settings:

| Setting | Value |
|---|---|
| IP address | 192.168.10.100/24 |
| Default gateway | 192.168.10.1 |
| Network | 192.168.10.0/24 |

Note: 192.168.10.100 is the address from my test environment. Yours may be different, depending on the DHCP configuration.

Check the network configuration:

```bash
ip -br addr
ip route
```

Test the connection to pfSense:

```bash
ping -c 4 192.168.10.1
```

## 7. Create the Ubuntu Server Virtual Machine

1. Create a new virtual machine.
2. Attach the Ubuntu Server 24.04.5 installation image.
3. Install Ubuntu Server.
4. Connect its main network adapter to NS_DMZ.
5. Set a static IP address:

| Setting | Value |
|---|---|
| IP address | 192.168.20.10/24 |
| Gateway | 192.168.20.1 |
| DNS | 192.168.20.1 |

6. Remove or disable the extra NAT adapter after installation.
7. Install OpenSSH Server if it isn't there already.

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

Check the network configuration:

```bash
ip -br addr
```

Test the connection to pfSense:

```bash
ping -c 4 192.168.20.1
```

## 8. Configure pfSense Firewall Rules

Open the pfSense web interface from the Windows host:

```text
https://192.168.43.2
```

Set up the firewall rules described in:

`Configuration/Firewall-Rules.md`

The rules should control traffic between LAN, DMZ and Management.

Keep the firewall enabled during testing.

## 9. Perform Security Tests

Use the commands in:

`Scripts/Test-Commands.md`

The tests include:

- Network connectivity checks.
- Nmap service and port scans.
- LAN-to-DMZ SSH blocking.
- LAN-to-Management HTTPS blocking.
- DMZ-to-LAN traffic blocking.
- Firewall log verification.

## 10. Expected Results

Once the firewall rules are applied:

- LAN clients shouldn't be able to reach SSH on the Ubuntu server.
- LAN clients shouldn't be able to reach the pfSense Management HTTPS interface.
- The Windows host should still be able to open the pfSense web interface.
- The DMZ server shouldn't be able to communicate with LAN devices.
- Firewall logs should record the blocked traffic.

Compare your results with:

`Results/Firewall-Testing-Results.md`

## 11. Additional Documentation

For more information, see:

- `Documentation/Network-Architecture.md` - network design and IP addresses.
- `Configuration/Firewall-Rules.md` - firewall rules.
- `Scripts/Test-Commands.md` - testing commands.
- `Results/Firewall-Testing-Results.md` - test results.