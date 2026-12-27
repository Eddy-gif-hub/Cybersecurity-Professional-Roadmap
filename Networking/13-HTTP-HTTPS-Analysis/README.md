# HTTP/HTTPS Traffic Analysis â€” OSIS-LAB

## 1. Overview

This laboratory focuses on the analysis of HTTP and HTTPS web communications within the OSIS-LAB virtual environment.

The exercises include HTTP request and response inspection, GET and POST methods, HTTP response headers, plaintext payload analysis, HTTPS communication, TLS handshake inspection, digital certificate analysis, certificate fingerprints, and Apache SSL/TLS configuration.

Wireshark was used to capture and examine network packets, while OpenSSL and Apache utilities were used to inspect and configure digital certificates and secure web communication.

The objective is to develop practical networking and defensive security skills relevant to NOC and SOC Analyst L1 operations.

## 2. Laboratory Environment

| Component | Configuration |
|---|---|
| Laboratory | OSIS-LAB |
| Virtualization | Oracle VirtualBox |
| Operating System | Kali Linux |
| Web server | Apache |
| Web protocols | HTTP / HTTPS |
| HTTP port | TCP/80 |
| HTTPS port | TCP/443 |
| Packet analyzer | Wireshark |
| Web browser | Firefox |
| Certificate utility | OpenSSL |
| Test domain | example.com |

All tests were performed within the authorized laboratory environment.

## 3. Learning Objectives

- Understand HTTP and HTTPS communication.
- Analyze HTTP GET and POST requests.
- Identify HTTP response codes.
- Inspect HTTP request and response headers.
- Examine HTTP payloads and plaintext transmission.
- Understand the differences between HTTP and HTTPS.
- Capture and analyze HTTPS traffic using Wireshark.
- Identify TLS Client Hello and Server Hello messages.
- Examine TLS Client Hello extensions.
- Understand TLS handshake operations.
- Inspect digital certificates using OpenSSL.
- Identify certificate fingerprints.
- Understand Apache SSL/TLS configuration.
- Interpret encrypted and unencrypted network traffic.
- Analyze web traffic from a SOC perspective.

## 4. Practical Exercises

| Exercise | Description |
|---|---|
| 01 | HTTP GET request and server response |
| 02 | Wireshark HTTP GET and 200 OK analysis |
| 03 | HTTP response headers inspection |
| 04 | HTTP payload analysis |
| 05 | HTTP POST request test |
| 06 | Wireshark HTTP POST analysis |
| 07 | HTTPS and TLS traffic capture |
| 08 | TLS Client Hello identification |
| 09 | TLS Client Hello extensions analysis |
| 10 | TLS Server Hello identification |
| 11 | OpenSSL TLS certificate inspection |
| 12 | Digital certificate fingerprint analysis |
| 13 | Apache SSL certificate configuration |
| 14 | Additional laboratory activity â€” evidence pending identification |
| 15 | Apache TLS configuration analysis |

## 5. Tools and Commands

### Wireshark

HTTP traffic:

```text
http
```

HTTP port 80:

```text
tcp.port == 80
```

HTTPS port 443:

```text
tcp.port == 443
```

TLS traffic:

```text
tls
```

HTTP GET requests:

```text
http.request.method == "GET"
```

HTTP POST requests:

```text
http.request.method == "POST"
```

HTTP successful responses:

```text
http.response.code == 200
```

### OpenSSL

TLS connection inspection:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Certificate information:

```bash
openssl x509 -in certificate.crt -text -noout
```

Certificate fingerprint:

```bash
openssl x509 -in certificate.crt -noout -fingerprint -sha256
```

### Apache SSL/TLS

Apache SSL configuration and TLS settings were examined as part of the practical exercises.

The configuration analysis focused on certificate installation, secure communication, and TLS settings.

## 6. Main Results

### HTTP Analysis

- Successfully accessed the HTTP test website.
- Identified HTTP GET requests.
- Observed HTTP 200 OK responses.
- Inspected HTTP response headers.
- Examined HTTP payload content.
- Performed an HTTP POST test.
- Analyzed HTTP POST traffic using Wireshark.
- Observed readable application data.

### HTTPS and TLS Analysis

- Captured HTTPS communications over TCP port 443.
- Identified TLS Client Hello messages.
- Inspected Client Hello extensions.
- Identified TLS Server Hello messages.
- Examined TLS handshake information.
- Observed encrypted Application Data.

### Digital Certificates

- Inspected TLS certificates using OpenSSL.
- Examined certificate information.
- Identified certificate fingerprints.
- Reviewed Apache SSL certificate configuration.
- Examined Apache TLS configuration.

## 7. Evidence and Practical Analysis

The following screenshots document the practical exercises performed during the laboratory.

### 7.1 HTTP GET Request and Response

**Evidence 01 â€” HTTP GET Response**

Demonstrates the HTTP GET request and the browser response when accessing the test website.

![Evidence 01](Screenshots/01-HTTP-GET-Response-PROTEGIDA.png)

**Evidence 02 â€” Wireshark HTTP GET 200 OK**

Demonstrates the HTTP GET request and successful HTTP 200 OK response captured in Wireshark.

![Evidence 02](Screenshots/02-Wireshark-HTTP-GET-200-OK-PROTEGIDA.png)

### 7.2 HTTP Headers and Payload

**Evidence 03 â€” HTTP Response Headers**

Shows the inspection of HTTP response headers and server response information.

![Evidence 03](Screenshots/03-HTTP-Response-Headers-PROTEGIDA.png)

**Evidence 04 â€” HTTP Payload Analysis**

Documents the inspection of HTTP payload information and readable application content.

![Evidence 04](Screenshots/04-HTTP-Payload-Analysis-PROTEGIDA.png)

### 7.3 HTTP POST Analysis

**Evidence 05 â€” HTTP POST Test**

Documents the HTTP POST request test performed during the laboratory.

![Evidence 05](Screenshots/05-HTTP-POST-Test-PROTEGIDA.png)

**Evidence 06 â€” Wireshark HTTP POST Analysis**

Shows the analysis of HTTP POST traffic using Wireshark.

![Evidence 06](Screenshots/06-Wireshark-HTTP-POST-Analysis(1)-PROTEGIDA.png)

### 7.4 HTTPS and TLS Traffic Capture

**Evidence 07 â€” Wireshark HTTPS TLS Capture**

Demonstrates the capture of HTTPS/TLS network traffic.

![Evidence 07](Screenshots/07-Wireshark-HTTPS-TLS-Capture-PROTEGIDA.png)

### 7.5 TLS Client Hello Analysis

**Evidence 08 â€” TLS Client Hello**

Identifies the Client Hello message exchanged during TLS session establishment.

![Evidence 08](Screenshots/08-Wireshark-TLS-Client-Hello-PROTEGIDA.png)

**Evidence 09 â€” TLS Client Hello Extensions**

Documents the inspection of TLS Client Hello extensions.

![Evidence 09](Screenshots/09-Wireshark-TLS-Client-Hello-Extensions-PROTEGIDA.png)

### 7.6 TLS Server Hello Analysis

**Evidence 10 â€” TLS Server Hello**

Demonstrates the Server Hello message sent by the server during TLS negotiation.

![Evidence 10](Screenshots/10-Wireshark-TLS-Server-Hello-PROTEGIDA.png)

### 7.7 Digital Certificate Inspection

**Evidence 11 â€” OpenSSL TLS Certificate Inspection**

Documents the inspection of TLS certificate information using OpenSSL.

![Evidence 11](Screenshots/11-OpenSSL-TLS-Certificate-Inspection(1)-PROTEGIDA.png)

**Evidence 12 â€” OpenSSL Certificate Fingerprint**

Shows the inspection of the digital certificate fingerprint.

![Evidence 12](Screenshots/12-OpenSSL-Certificate-Fingerprint-PROTEGIDA.png)

### 7.8 Apache SSL/TLS Configuration

**Evidence 13 â€” Apache SSL Certificate Configuration**

Documents the Apache SSL certificate configuration.

![Evidence 13](Screenshots/13-Apache-SSL-Certificate-Configuration-PROTEGIDA.png)

**Evidence 14 - Pending Evidence Identification**

The original laboratory numbering reserves this section for the fourteenth screenshot. Its filename and corresponding activity must be verified before inserting the image.

**Evidence 15 â€” Apache TLS Configuration**

Shows the Apache TLS configuration examined during the laboratory.

![Evidence 15](Screenshots/15-Apache-TLS-Configuration-PROTEGIDA.png)

## 8. Security Analysis â€” SOC Perspective

The laboratory provided practical visibility into web traffic and security-relevant network behavior.

Important observations include:

- HTTP requests transmitting application data without TLS encryption.
- Exposure of sensitive information through unencrypted HTTP.
- HTTP POST requests containing application data.
- HTTPS sessions using TLS encryption.
- TLS handshake messages used to establish secure communication.
- Digital certificates supporting server identity verification.
- Certificate fingerprints supporting certificate integrity verification.
- Apache SSL/TLS configuration as part of secure web server administration.

### Potential Security Risks

- Credentials transmitted through HTTP may be exposed to network observers.
- Unencrypted web traffic can be vulnerable to interception.
- Invalid or unexpected digital certificates require investigation.
- Weak TLS configurations may reduce communication security.
- Unexpected HTTP requests may indicate reconnaissance or exploitation attempts.
- Certificate changes should be investigated and validated.

No malicious activity was confirmed solely from these laboratory observations.

## 9. HTTP and HTTPS Comparison

| Characteristic | HTTP | HTTPS |
|---|---|---|
| Default port | 80 | 443 |
| TLS encryption | No | Yes |
| Data confidentiality | Not provided by HTTP | Provided by TLS |
| Server authentication | Not provided by HTTP itself | Supported through certificates |
| Payload visibility | Readable application content | Encrypted application data |
| Security | Unencrypted communication | Protected communication |

## 10. Evidence and Deliverables

### Screenshots

The `Screenshots/` directory contains 14 available PNG screenshots documenting the laboratory activities (Evidence 01–13 and 15). Evidence 14 remains pending identification.

The screenshots demonstrate:

- HTTP GET requests and responses.
- HTTP 200 OK response analysis.
- HTTP response headers.
- HTTP payload inspection.
- HTTP POST testing.
- Wireshark HTTP POST analysis.
- HTTPS traffic capture.
- TLS Client Hello and extensions.
- TLS Server Hello.
- OpenSSL certificate inspection.
- Certificate fingerprint analysis.
- Apache SSL certificate configuration.
- Apache TLS configuration.

### Packet Captures

The `Evidence/` directory contains the sanitized public packet captures:

- `19-HTTPS-TLS13-Handshake-SANITIZED.pcapng`
- `20-HTTP-Plaintext-Analysis-SANITIZED.pcapng`

**Sanitization note:** The public PCAPNG files were sanitized before publication. Identifying metadata and original network identifiers were removed or replaced to protect the laboratory environment. Consequently, packet-level IP and MAC addresses may differ from those in the original laboratory captures.

Some identifying payload elements were also modified during sanitization. The captures should therefore be interpreted in the context of these modifications.

### Technical Report

The `Reports/` directory contains:

- `HTTP-HTTPS-Technical-Report.md`

The technical report documents the laboratory environment, methodology, results, security observations, conclusions, and recommendations.

## 11. Conclusions

This laboratory developed practical skills in HTTP and HTTPS traffic analysis, web request inspection, TLS handshake identification, digital certificate analysis, and secure web server configuration.

The HTTP exercises demonstrated how GET and POST requests, response headers, and application payloads can be inspected in plaintext.

The HTTPS exercises provided visibility into TLS handshake messages, certificate information, and encrypted Application Data.

The certificate inspection and Apache configuration exercises provided additional practical experience with digital certificates and secure web communication.

The combination of Wireshark, OpenSSL, Apache, Firefox, and Kali Linux provided hands-on experience applicable to network troubleshooting, web security analysis, and SOC Analyst L1 investigations.

## 12. Scope and Authorization

All activities were performed within the authorized OSIS-LAB virtual environment.

The exercises were conducted for educational and defensive security purposes.

No unauthorized production systems or external networks were targeted.
