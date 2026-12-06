# ⚡ NETWORK SCANNING & RECONNAISSANCE
### OIBSIP Cybersecurity Internship | Task 01

<p align="center">
  <img src="https://img.shields.io/badge/INTERNSHIP-OASIS%20INFOBYTE-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/DOMAIN-CYBERSECURITY-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/TOOL-NMAP-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/PLATFORM-KALI%20LINUX-black?style=for-the-badge">
</p>

## 01. PROJECT OVERVIEW

Network reconnaissance is a fundamental phase of cybersecurity assessment. It involves identifying active devices, examining exposed network ports, detecting running services, and understanding how systems respond to network probes.

This project demonstrates practical network reconnaissance using **Nmap (Network Mapper)** in a controlled VMware virtual environment.

The assessment focuses on host discovery, TCP port scanning, service detection, and network security observations.

---

## 02. OBJECTIVES

- Discover active hosts within a local network.
- Identify open and closed TCP ports.
- Examine filtered ports and firewall behaviour.
- Perform service and version detection.
- Explore operating system fingerprinting.
- Generate scan reports in multiple formats.
- Understand network visibility and attack surface analysis.

---

## 03. LAB ENVIRONMENT

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Guest Operating System | Kali Linux |
| Virtualization Platform | VMware Workstation |
| Network Configuration | Host-only + NAT |
| Network Scanning Tool | Nmap 7.98 |
| Target Network | `192.168.26.0/24` |
| Primary Scan Target | `192.168.26.1` |
| Lab Type | Isolated Virtual Network |

### Network Architecture

```text
             WINDOWS 11 HOST
                    |
             VMware Workstation
                    |
             HOST-ONLY NETWORK
              192.168.26.0/24
                    |
          +---------+----------+
          |         |          |
       .26.1      .26.254    .26.129
          |         |          |
       Windows   VMware     Active
        Host     Network    Endpoint

          Kali Linux performs Nmap scans

```


## 04. TOOLS & TECHNOLOGIES

Technology	Application
Kali Linux	Security testing environment
Nmap	Host discovery and port scanning
VMware Workstation	Virtual network configuration
Windows Defender Firewall	Firewall behaviour analysis
Linux Terminal	Executing scanning commands




## 05. IMPLEMENTATION & METHODOLOGY

## PHASE 01 — Network Configuration

Configured VMware virtual network adapters:
	•	Adapter 1: Host-only networking.
	•	Adapter 2: NAT networking.

Host-only networking enabled communication between the Kali virtual machine and Windows host, while NAT provided internet connectivity.

## PHASE 02 — Network Interface Verification
```
ip -br -4 addr
```
Used to identify IPv4 addresses assigned to the Kali network interfaces.

Routing information was examined using:
```
ip route
```
## PHASE 03 — Nmap Installation Verification
```
nmap --version
```

Verified the installed Nmap version before beginning the assessment.

## PHASE 04 — Host Discovery

Objective: Identify active devices within the Host-only subnet.
```
nmap -sn 192.168.26.0/24
```
The -sn option performs host discovery without conducting a port scan.

Observed Results:

IP Address	Status	MAC Vendor / Identification
```
192.168.26.1	UP	VMware
192.168.26.254	UP	VMware
192.168.26.129	UP	Not displayed
```
Scan Summary:
	•	Total IP addresses scanned: 256
	•	Active hosts detected: 3
	•	Scan duration: 6.92 seconds

## PHASE 05 — Multiple Output Formats

To preserve scan results in different formats:
```
nmap -sn 192.168.26.0/24 -oA hostonly_discovery
```
Nmap generated three output files:

Extension	Format	Purpose
.nmap	Normal	Human-readable scan report
.gnmap	Grepable	Compact output for searching
.xml	XML	Structured output for further analysis

## PHASE 06 — TCP Port Scanning
```
Target: 192.168.26.1

nmap 192.168.26.1
```
Performed a scan of the default 1,000 commonly used TCP ports.

For detailed port-state information:
```
nmap -p 1-1000 --reason 192.168.26.1
```
To examine all TCP ports:
```
nmap -p- 192.168.26.1
```
Observed Findings:

Port State	Observed Result	Meaning
OPEN	8000/tcp	A service is accepting TCP connections.
CLOSED	65,532 ports reported	No service is listening on those ports.

Verify the exact port counts against the saved full-port scan before final submission.

## PHASE 07 — Service & Version Detection
```
sudo nmap -sV -p 8000 192.168.26.1
```
The -sV option attempts to identify the service and software version associated with an open port.

## PHASE 08 — Operating System Detection
```
sudo nmap -O 192.168.26.1
```
The -O option performs operating system fingerprinting by analysing network responses.

OS detection may be affected by firewall filtering and the availability of open and closed ports.

⸻

## 06. TECHNICAL FINDINGS
```
Finding	Observation
Host Discovery	3 active hosts identified
Network Scope	192.168.26.0/24
Open Port	8000/tcp reported
Closed Ports	65,532 reported; verify against full scan
Service Detection	Attempted using -sV
OS Fingerprinting	Attempted using -O
Output Formats	Nmap, Grepable and XML
```
##Understanding TCP Port States

OPEN
	•	A service is listening and accepting connections.
	•	The service should be identified and assessed.

CLOSED
	•	The target is reachable.
	•	No application is listening on the scanned port.

FILTERED
	•	A firewall or network filter prevents Nmap from determining whether the port is open or closed.

⸻

## 07. SECURITY ANALYSIS

1. Exposed Ports

An open port represents a reachable network service and should be investigated to determine whether it is necessary and securely configured.

2. Closed Ports

Closed ports indicate that no application is accepting connections on those ports at the time of scanning.

3. Firewall Behaviour

Filtered ports demonstrate how firewall configurations can restrict network visibility and interfere with scanning probes.

4. Attack Surface Awareness

Identifying exposed services helps administrators understand which network entry points require monitoring and protection.

Recommended Security Practices
	•	Regularly audit listening network services.
	•	Disable unnecessary services.
	•	Restrict access to required ports.
	•	Maintain appropriate firewall configurations.
	•	Investigate unexpected open ports.
	•	Perform periodic network security assessments.

⸻

## 08. PROJECT STRUCTURE
```
OIBSIP/
│
├── README.md
│
└── Task-1-Network-Scanning/
    │
    ├── README.md
    │
    ├── hostonly_discovery.nmap
    ├── hostonly_discovery.gnmap
    ├── hostonly_discovery.xml
    │
    ├── task1_results.txt
    │
    └── Screenshots/
        ├── network_configuration.png
        ├── host_discovery.png
        ├── port_scanning.png
        ├── service_detection.png
        └── os_detection.png

```
⸻

## 09. KEY LEARNINGS
	•	Network interface and subnet identification.
	•	Host discovery using Nmap.
	•	TCP port scanning and port-state analysis.
	•	Service and version detection.
	•	Operating system fingerprinting.
	•	Firewall behaviour and network filtering.
	•	Generating Nmap reports in multiple formats.
	•	Understanding exposed network services.

⸻

## 10. CONCLUSION

This project provided practical exposure to network reconnaissance and security assessment using Nmap.

Through host discovery, TCP port scanning, service detection, and operating system fingerprinting, the exercise demonstrated how network devices respond to scanning probes and how firewall configurations influence the visibility of network services.

The assessment strengthened practical understanding of network infrastructure, port states, and fundamental cybersecurity reconnaissance techniques.

⸻

## ETHICAL USE DISCLAIMER

All activities were conducted within a controlled educational virtual lab environment using authorised systems and private network configurations.

This project is intended exclusively for educational and cybersecurity learning purposes. Network scanning must only be performed on systems for which proper authorisation has been obtained.

⸻

```
<p align="center">
  <b>OASIS INFOBYTE | CYBERSECURITY INTERNSHIP</b>
  <br>
  <i>Explore. Analyse. Secure.</i>
</p>
``
