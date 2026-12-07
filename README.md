# Network Security Internship Project

## Project Title

**Network Segmentation and Firewall-Based Security Implementation**

## 1. Project Description

I wanted to make a network safer by splitting it into separate zones and putting a firewall in charge of the traffic between them.

So I built a virtual environment with Oracle VirtualBox and pfSense CE. It stands in for a small company network with three security zones: LAN, DMZ and Management. Each one has its own job, and pfSense controls what moves between them through firewall rules.

Once the network was set up, I tested it with Kali Linux, Ubuntu Server, Nmap and other network tools. I needed to know two things: did the rules work as intended, and were unwanted connections really blocked?

## 2. Project Objectives

The main goals were:

- Design and configure a segmented virtual network.
- Install and configure pfSense as the central firewall.
- Create separate LAN, DMZ and Management zones.
- Control communication between the zones.
- Use Nmap to check which network services are available.
- Test both permitted and blocked connections.
- Review firewall logs and analyse the test results.
- Document the network configuration and testing process.

## 3. Network Architecture

The virtual environment has three internal network zones and an external WAN connection.

| Network Zone | Network Address | Description |
|---|---|---|
| LAN | 192.168.10.0/24 | Internal client network |
| DMZ | 192.168.20.0/24 | Server network |
| Management | 192.168.43.0/24 | Firewall management network |

### Virtual Machines and Devices

| Device | Role | IP Address |
|---|---|---|
| pfSense | Firewall | 192.168.10.1 / 192.168.20.1 / 192.168.43.2 |
| Kali Linux | Security testing machine | 192.168.10.100 |
| Ubuntu Server | DMZ server | 192.168.20.10 |
| Windows Host | Management access | 192.168.43.1 |

## 4. Tools and Technologies

I used these tools and systems:

- Oracle VirtualBox
- pfSense CE 2.9.1
- Kali Linux
- Ubuntu Server 24.04.5 LTS
- Nmap
- Netcat
- OpenSSH
- Git and GitHub

## 5. Security Implementation

I set up firewall rules in pfSense to control traffic between the zones. These were the main ones:

- Block SSH connections from the LAN to the Ubuntu server in the DMZ.
- Block access from the LAN to the pfSense Management HTTPS interface.
- Block traffic from the DMZ to the LAN.
- Allow the Windows host to access the pfSense Management interface.
- Allow the DNS traffic and ICMP connectivity tests that the Ubuntu DMZ server needs.

I also checked the pfSense firewall logs to confirm that the test traffic matched the rules I expected.

## 6. Security Testing

Here's how I checked the firewall configuration:

- Tested connectivity between the LAN, DMZ and pfSense.
- Scanned services and ports on the Ubuntu server with Nmap.
- Checked SSH access before and after applying the firewall rules.
- Tested HTTPS access to the pfSense Management interface.
- Checked whether ICMP and SSH traffic from the DMZ to the LAN was blocked.
- Reviewed firewall logs to verify the results.

The rules blocked the connections I'd picked. Management access and the permitted connectivity tests still worked.

You'll find the detailed test results in `Results/Firewall-Testing-Results.md`.

## 7. Project Structure

```text
Network-Security-Internship-Project/
├── Configuration/
│   └── Firewall-Rules.md
├── Documentation/
│   ├── Installation-Guide.md
│   └── Network-Architecture.md
├── Results/
│   └── Firewall-Testing-Results.md
├── Screenshots/
│   ├── 01-pfsense-dashboard.png
│   ├── ...
│   └── 24-management-access-final.png
├── Scripts/
│   └── Test-Commands.md
└── README.md
```

## 8. Requirements

To reproduce the environment, you'll need:

- Oracle VirtualBox
- pfSense CE installation image
- Kali Linux virtual machine
- Ubuntu Server 24.04.5 LTS installation image
- A computer with enough memory and processing power to run several virtual machines

## 9. Installation and Execution

To set up the environment:

1. Install Oracle VirtualBox.
2. Create the pfSense virtual machine and configure its network adapters.
3. Create the LAN, DMZ and Management networks.
4. Install Kali Linux and connect it to the LAN.
5. Install Ubuntu Server and connect it to the DMZ.
6. Configure the pfSense firewall rules described in `Configuration/Firewall-Rules.md`.
7. Run the commands listed in `Scripts/Test-Commands.md`.
8. Compare your test results with the documentation in the `Results` directory.

There are more detailed instructions in:

- `Documentation/Installation-Guide.md`
- `Documentation/Network-Architecture.md`

## 10. Project Status

**Implementation and initial security testing have been completed.**

The virtual network is configured, the firewall rules are applied and the planned security tests are done.

The repository contains the configuration details, test commands, screenshots and test results.

## 11. Author

mehmetksglu