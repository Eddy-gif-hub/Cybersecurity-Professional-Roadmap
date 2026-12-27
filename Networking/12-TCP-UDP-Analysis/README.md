# TCP/UDP Traffic Analysis â€” OSIS-LAB

## 1. Overview

This laboratory focuses on the analysis of TCP and UDP transport-layer communications within the isolated OSIS-LAB virtual network.

The exercises include TCP connection establishment and termination, UDP datagram transmission, packet inspection, service identification, socket monitoring, and SSH connectivity and authentication analysis.

The objective is to develop practical networking and defensive security skills relevant to NOC and SOC Analyst L1 operations.

## 2. Laboratory Environment

| Component | Configuration |
|---|---|
| Laboratory | OSIS-LAB |
| Virtualization | Oracle VirtualBox |
| Network type | Internal Network |
| Network range | 10.10.10.0/24 |
| Kali Linux | 10.10.10.20 |
| Ubuntu Server | 10.10.10.30 |
| Packet analyzer | Wireshark |
| Network scanner | Nmap |
| Network utilities | Netcat, SSH, ss |

All tests were performed within the authorized isolated laboratory network.

## 3. Learning Objectives

- Understand TCP and UDP transport-layer behavior.
- Analyze the TCP Three-Way Handshake.
- Identify TCP FIN, ACK, and RST flags.
- Capture and inspect UDP datagrams.
- Examine UDP application payloads.
- Compare TCP and UDP traffic characteristics.
- Identify listening ports and active sockets.
- Verify SSH service availability and version.
- Analyze SSH authentication and service logs.
- Interpret network observations from a SOC perspective.

## 4. Practical Exercises

| Exercise | Description |
|---|---|
| 01 | TCP Three-Way Handshake analysis |
| 02 | TCP connection closing |
| 03 | TCP RST analysis |
| 04 | UDP datagram analysis |
| 05 | UDP receiver on Ubuntu |
| 06 | UDP sender from Kali |
| 07 | UDP payload inspection |
| 08 | TCP versus UDP comparison |
| 09 | TCP/UDP listening services |
| 10 | SSH authentication analysis |
| 11 | SSH service status |
| 12 | TCP/UDP socket statistics |
| 13 | Socket and process inspection |
| 14 | SSH connectivity verification |
| 15 | Nmap SSH service detection |
| 16 | SSH host-key verification |
| 17 | SSH authentication failure |
| 18 | SSH authentication success |

## 5. Tools and Commands

### Wireshark

Display filters used:

```text
tcp.port == 22
udp.port == 5000
```

### Netcat

UDP receiver on Ubuntu:

```bash
nc -ulv -p 5000
```

UDP sender from Kali:

```bash
echo "Prueba UDP desde Kali" | nc -u -w 2 10.10.10.30 5000
```

### Socket inspection

```bash
sudo ss -tuln
sudo ss -tulnp
sudo ss -tunap
sudo ss -s
```

### SSH service status

```bash
sudo systemctl status ssh --no-pager
```

### SSH connectivity

```bash
nc -vz 10.10.10.30 22
```

### Nmap service detection

```bash
nmap -sV -p 22 10.10.10.30
```

### SSH connection

```bash
ssh eddy-madrid@10.10.10.30
```

## 6. Main Results

### TCP

- Observed TCP connection establishment.
- Identified SYN, SYN-ACK, and ACK packets.
- Analyzed FIN and ACK connection termination behavior.
- Identified TCP RST packets.
- Examined SSH traffic on TCP port 22.

### UDP

- Successfully transmitted a UDP test message from Kali to Ubuntu.
- Confirmed reception on UDP port 5000.
- Inspected the datagram header and application payload in Wireshark.
- Identified source and destination ports and payload length.

### SSH

- Confirmed that TCP port 22 was open.
- Identified the OpenSSH service using Nmap.
- Inspected the SSH service status.
- Observed host-key verification.
- Examined failed and successful authentication attempts.

## 7. Security Analysis â€” SOC Perspective

The laboratory provided visibility into network and authentication events that can be relevant to defensive monitoring.

Important observations include:

- Unexpected TCP connection attempts.
- Repeated TCP resets.
- Unusual UDP traffic.
- Exposed administrative services.
- Repeated SSH authentication failures.
- Unexpected SSH host-key changes.

Potential MITRE ATT&CK references:

| Technique | ID |
|---|---|
| Network Service Discovery | T1046 |
| Brute Force | T1110 |

These are potential investigation mappings, not confirmation that an attack occurred in the laboratory.

## 8. Evidence and Deliverables

Packet Captures

The Evidence/ directory contains the sanitized public packet captures:

05-TCP-SSH-Analysis-PUBLIC.pcapng

05-UDP-Datagram-Analysis-PUBLIC.pcapng

Sanitization note: The public PCAPNG files were sanitized before publication. Identifying metadata and original network identifiers were removed or replaced to protect the laboratory environment. Consequently, packet-level IP and MAC addresses may differ from the original laboratory configuration documented in this README.

The UDP test payload was also modified during sanitization. Therefore, its contents may differ from the original message transmitted during the practical exercise.

Screenshots

The Screenshots/ directory contains 18 numbered WEBP images documenting the practical exercises, from TCP connection analysis to SSH authentication verification.

Technical Report

The Reports/ directory contains:

05-TCP-UDP-Technical-Report.md

This report documents the laboratory environment, methodology, results, observations, and security recommendations.

## 9. Conclusion

This laboratory developed practical skills in TCP and UDP traffic analysis, network service verification, socket inspection, and SSH security monitoring.

The combination of Wireshark, Nmap, Netcat, SSH, and Linux networking utilities provided hands-on experience applicable to network troubleshooting and SOC Analyst L1 investigations.

## 10. Scope and Authorization

All activities were performed within the isolated OSIS-LAB VirtualBox environment.

The tests were restricted to authorized virtual machines:

- Kali Linux: 10.10.10.20
- Ubuntu Server: 10.10.10.30

No production systems or external networks were targeted.
