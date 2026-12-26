# TCP/UDP Traffic Analysis — Technical Report

## 1. Executive Summary

This laboratory analyzes TCP and UDP network communications in the isolated OSIS-LAB environment.

The investigation focused on transport-layer behavior, TCP connection establishment and termination, UDP datagram transmission, service identification, socket inspection, and SSH connectivity and authentication.

Packet captures were analyzed using Wireshark, while Linux networking utilities and Nmap were used to validate services and connections.

The laboratory demonstrated the operational differences between TCP and UDP and provided practical experience interpreting network traffic from a defensive security perspective.

## 2. Laboratory Environment

| Component | Description |
|---|---|
| Laboratory | OSIS-LAB |
| Network | Isolated VirtualBox Internal Network |
| Network range | 10.10.10.0/24 |
| Kali Linux | 10.10.10.20 |
| Ubuntu Server | 10.10.10.30 |
| Packet analyzer | Wireshark |
| Network scanner | Nmap |
| Network utilities | Netcat, ss, SSH |
| Transport protocols | TCP and UDP |

All tests were conducted within the authorized virtual laboratory environment.

## 3. Objectives

- Analyze TCP connection establishment using the Three-Way Handshake.
- Identify TCP connection termination and reset behavior.
- Inspect UDP datagrams and application payloads.
- Compare TCP and UDP traffic.
- Identify listening ports and active sockets.
- Verify SSH service availability and version.
- Analyze SSH host-key verification and authentication results.
- Interpret network evidence from a SOC perspective.

## 4. TCP Traffic Analysis

### 4.1 Three-Way Handshake

The TCP connection establishment process was examined in Wireshark.

The expected sequence was identified:

1. SYN — The client requests a connection.
2. SYN-ACK — The server acknowledges the request.
3. ACK — The client confirms the connection.

This exchange establishes the TCP connection before application data is transferred.

### 4.2 TCP Connection Termination

TCP connection termination was examined through FIN and ACK flags.

The capture showed connection termination activity and subsequent server responses.

The FIN flag indicates an orderly closing request, while ACK confirms receipt of relevant TCP information.

### 4.3 TCP Reset (RST)

RST packets were identified in the captured traffic.

A TCP RST can indicate that a connection is being rejected or abruptly reset.

A reset packet alone does not demonstrate malicious activity. It must be correlated with the connection state, application behavior, and surrounding traffic.

## 5. UDP Traffic Analysis

### 5.1 UDP Datagram Transmission

A UDP message was sent from Kali Linux to the Ubuntu Server using Netcat.

Destination:

- Server IP: 10.10.10.30
- Destination port: 5000/UDP

The receiver displayed the transmitted message:

`Prueba UDP desde Kali`

### 5.2 Wireshark Inspection

The UDP packet was inspected using the display filter:

`udp.port == 5000`

The packet analysis identified:

- Source port: 43205
- Destination port: 5000
- UDP payload: 22 bytes
- UDP datagram length: 30 bytes

The receiver confirmed successful delivery of the test message.

### 5.3 UDP Characteristics

UDP does not provide built-in connection establishment, acknowledgments, retransmissions, or ordered delivery.

Therefore, application-level validation is important when reliable delivery is required.

## 6. TCP and UDP Comparison

| Characteristic | TCP | UDP |
|---|---|---|
| Connection-oriented | Yes | No |
| Handshake | Three-Way Handshake | None |
| Acknowledgments | Yes | No built-in ACK |
| Retransmissions | Supported | Not built in |
| Ordering | Supported | Not guaranteed |
| Reliability | Transport-level mechanisms | Application-dependent |
| Typical use | SSH, HTTPS, file transfer | DNS, VoIP, real-time traffic |

## 7. Socket and Service Inspection

The following Linux commands were used:

`sudo ss -tunap`

`sudo ss -s`

The inspection identified listening sockets, UDP sockets, TCP sockets, associated processes, and transport statistics.

The SSH service was identified as listening on TCP port 22.

The socket summary reported:

- Total sockets: 783
- TCP sockets: 6
- UDP sockets: 5
- RAW sockets: 1

These values represent the environment at the time of inspection.

## 8. SSH Service Analysis

### 8.1 Service Status

The SSH service was inspected using:

`sudo systemctl status ssh --no-pager`

The service was reported as:

- State: active (running)
- Startup configuration: enabled
- Service: OpenSSH Secure Shell server
- Port: TCP/22

The service configuration validation returned a successful status.

### 8.2 TCP Connectivity Verification

The connection was tested from Kali using:

`nc -vz 10.10.10.30 22`

The result indicated that TCP port 22 was open.

### 8.3 Service Identification with Nmap

The following command was executed:

`nmap -sV -p 22 10.10.10.30`

Nmap identified:

- Port: 22/tcp
- State: open
- Service: SSH
- Version detected: OpenSSH 10.2p1 Ubuntu 2ubuntu3.8

The scan confirmed that the SSH service was reachable from Kali within the isolated laboratory network.

### 8.4 SSH Host-Key Verification

During the first SSH connection, the client requested confirmation of the server's host key.

After accepting the key, it was stored in the client's `known_hosts` file.

This mechanism helps detect unexpected changes in the identity of a previously known server.

### 8.5 SSH Authentication Analysis

Two authentication outcomes were observed:

**Failed authentication**

The server returned:

`Permission denied (publickey,password)`

This indicated that the credentials presented were not accepted.

**Successful authentication**

A subsequent connection was established successfully using the Ubuntu account credentials.

The remote Ubuntu shell became available from Kali.

This confirmed successful SSH authentication and interactive remote access.

## 9. Security Observations — SOC Perspective

| Observation | Security relevance |
|---|---|
| TCP SYN packets | Useful for identifying connection attempts |
| TCP RST packets | May indicate rejected or reset connections |
| UDP datagrams | Useful for identifying application traffic |
| SSH listening on port 22 | Remote administration service requiring protection |
| Failed SSH authentication | Relevant authentication event |
| Successful SSH authentication | Relevant access event |
| Service version identification | Supports vulnerability and patch assessment |

### 9.1 Potential Security Risks

- Repeated SSH authentication failures may indicate password guessing or misconfiguration.
- Unexpected changes to SSH host keys may indicate server replacement or a possible interception attempt.
- Exposed services should be restricted to authorized sources.
- Unexpected UDP traffic should be investigated according to the expected network baseline.

No malicious activity was confirmed solely from these laboratory observations.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Network Service Discovery | T1046 | Relevant to authorized service identification and scanning |
| Brute Force | T1110 | Relevant as a potential interpretation of repeated authentication failures |

These mappings describe possible defensive investigation scenarios. The laboratory observations do not establish that an actual attack occurred.

## 11. Evidence and Artifacts

### Packet Captures

- `05-TCP-SSH-Analysis.pcapng`
- `05-UDP-Datagram-Analysis.pcapng`

### Screenshots

The Screenshots directory contains 18 numbered laboratory evidence images documenting:

- TCP handshake and connection behavior.
- TCP termination and reset analysis.
- UDP transmission and reception.
- UDP payload inspection.
- TCP/UDP comparison.
- Service and socket inspection.
- SSH service status and connectivity.
- Nmap service identification.
- SSH host-key verification.
- Failed and successful SSH authentication.

## 12. Conclusions

The laboratory demonstrated the practical differences between TCP and UDP and the importance of interpreting transport-layer traffic.

TCP analysis provided visibility into connection establishment, acknowledgment, termination, and reset behavior.

UDP analysis demonstrated datagram transmission without built-in transport-level connection management.

SSH testing confirmed that service availability, host-key verification, and user authentication are separate security considerations.

The use of Wireshark, Nmap, Netcat, SSH, and Linux socket inspection commands provided practical experience relevant to network troubleshooting and SOC monitoring.

## 13. Recommendations

- Restrict SSH access to authorized systems and users.
- Use strong authentication practices and consider SSH key-based authentication.
- Monitor repeated failed authentication attempts.
- Maintain updated SSH server software.
- Review listening services and remove unnecessary exposure.
- Correlate network traffic with endpoint and authentication logs.
- Preserve packet captures and supporting evidence for incident investigations.

## 14. Tools and Technologies

- Kali Linux
- Ubuntu Server
- VirtualBox
- Wireshark
- Nmap
- Netcat
- OpenSSH
- Linux `ss`
- systemd journal logs

## 15. Laboratory Scope and Authorization

All activities were performed in the isolated OSIS-LAB environment using authorized virtual machines.

No production systems or external networks were targeted.

The results represent observations from this controlled laboratory exercise and should not be interpreted as evidence of compromise in a production environment.