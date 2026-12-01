# Task 1: Network Scanning Using Nmap

## 1. Project Overview

This project demonstrates basic network scanning and service detection using Nmap (Network Mapper).

Nmap is an open-source network scanning tool used to discover active hosts, identify open ports, detect running services, and gather information about network devices.

**Internship:** Oasis Infobyte – Security Analyst  
**Task:** Task 1 – Network Scanning  
**Tool:** Nmap 7.993  
**Operating System:** Windows  
**Network Device:** JioFiber Router

## 2. Objectives

- Install and configure Nmap on Windows.
- Perform a localhost scan.
- Identify open TCP ports and running services.
- Scan an authorised home router.
- Discover active devices on a local network.
- Save scan results for documentation and analysis.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Nmap 7.993 | Network scanning |
| Npcap 1.90 | Packet capture support |
| Windows Command Prompt | Execute Nmap commands |
| Windows Snipping Tool | Capture evidence |

## 4. Scanning Methodology

### Scan 1: Localhost Scan

**Command:**

```bash
nmap -sV 127.0.0.1
```

**Purpose:** Identify open TCP ports and attempt to detect service versions on the local Windows computer.

**Results:**

| Port | State | Service |
|---|---|---|
| 135/tcp | Open | Microsoft Windows RPC |
| 445/tcp | Open | Microsoft-DS |

**Observation:** The scan identified two open TCP ports. Port 135 is associated with Windows Remote Procedure Call, while port 445 is associated with SMB communication.

### Scan 2: Router Scan

**Target:** `192.168.31.1`

**Command:**

```bash
nmap -sV 192.168.31.1
```

**Purpose:** Identify accessible TCP ports and services on the authorised home router.

**Results:**

| Port | State | Service | Detected Version |
|---|---|---|---|
| 53/tcp | Open | DNS | Cloudflare public DNS |
| 80/tcp | Open | HTTP | OpenWrt uHTTPd |
| 443/tcp | Open | HTTPS | OpenWrt uHTTPd |
| 7443/tcp | Open | HTTPS-related | Unidentified |
| 8080/tcp | Open | HTTP proxy | JIDU6811/JUICEJFV-1.5.5 |
| 8443/tcp | Open | HTTPS alternative | JIDU6811/JUICEJFV-1.5.5 |

**Observation:** Nmap identified six open TCP ports. The router returned Linux-based device information. Three services were not confidently identified by Nmap.

These results are service fingerprints and do not independently establish the router's exact software configuration or security status.

### Scan 3: Local Network Discovery

**Network range:** `192.168.31.0/24`

**Command:**

```bash
nmap -sn 192.168.31.0/24
```

**Purpose:** Discover responding devices on the authorised local network without performing a port scan.

**Results:** Refer to `network_discovery.txt` for the actual host discovery output.

## 5. Key Findings

1. Nmap successfully identified the local Windows computer.
2. Two open TCP ports were detected on localhost.
3. Six open TCP ports were detected on the home router.
4. Service detection identified Windows RPC, SMB, DNS, HTTP, and HTTPS-related services.
5. Nmap also identified Linux-based device information for the router.
6. Network discovery was performed to identify responding devices on the local network.

## 6. Security Recommendations

- Restrict SMB access to trusted networks.
- Use strong administrator credentials on network devices.
- Avoid using unencrypted HTTP for sensitive router administration.
- Disable unnecessary services and remote administration.
- Keep router firmware and operating systems updated.
- Regularly monitor network devices and exposed services.

An open port does not automatically indicate a security vulnerability. Further authorised configuration and vulnerability assessment would be required.

## 7. Project Files

```text
Task-1-Nmap/
│
├── localhost_scan.txt
├── router_scan.txt
├── network_discovery.txt
├── screenshots/
│   ├── 01-nmap-version.png
│   ├── 03-router-scan.png
│   └── 04-network-discovery.png
│
└── README.md
```

## 8. Conclusion

This practical exercise provided hands-on experience with Nmap for basic network discovery, port scanning, and service detection.

The scans demonstrated how security analysts can identify open ports, recognise network services, and document potential areas requiring further security review.

The exercise also highlighted the importance of restricting unnecessary network services and maintaining secure configurations.

## 9. Ethical Considerations

All scans were performed against the user's own computer and authorised home network.

Network scanning should only be performed on systems for which explicit permission has been granted.
