# Lab 6: Scanning
- **Name:** Muhammad Afif Hidayatullah bin Hasbullah
- **Class:** L02-B02
- **Subject:** Vulnerability Analysis

---

## Lab A: Nmap

### 1. Local HTTP Server Setup & Initial Scan

**Steps 1–7**

```bash
sudo apt update
mkdir -p lab/http-server && cd lab/http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

<img width="770" height="265" alt="image" src="https://github.com/user-attachments/assets/c896b94f-5869-4dfe-9220-f05eb3567e2c" />
<br><br>
<img width="186" height="50" alt="image" src="https://github.com/user-attachments/assets/2b1b11db-13fd-41c6-b463-27b5130deb92" />
<br><br>
<img width="166" height="47" alt="image" src="https://github.com/user-attachments/assets/06512a93-6383-45ec-bef9-12453193440b" />
<br><br>
<img width="245" height="59" alt="image" src="https://github.com/user-attachments/assets/2bab4efc-3ddb-4eea-ac72-c7840656aa9f" />
<br><br>
<img width="931" height="69" alt="image" src="https://github.com/user-attachments/assets/6902d5bf-8395-4374-81c4-7f4efc4e270c" />
<br><br>

**Step 8: `nmap -p 8000 localhost`**

```bash
nmap -p 8000 localhost
```

<img width="687" height="245" alt="image" src="https://github.com/user-attachments/assets/3b76c016-b4bd-441e-94ff-db07c9ca1598" />
<br><br>

**What is the output?**

- Port `8000/tcp` appears as `open` with the service label `http-alt`.
- Without version probing enabled, Nmap maps port `8000` from its internal service database rather than probing the HTTP server banner.

---

### 2. Comparing Scan Flags (`-sV`, `-v`, `-sT`)

**Step 9: Try scanning again with different features:**

**ii. `-sV` (Service & Version Detection)**

```bash
nmap -sV -p 8000 localhost
```

<img width="935" height="283" alt="image" src="https://github.com/user-attachments/assets/a0e5639c-29d1-4324-a0af-8310c471388f" />
<br><br>

**iii. `-v` (Verbose Mode)**

```bash
nmap -v -p 8000 localhost
```

<img width="683" height="346" alt="image" src="https://github.com/user-attachments/assets/dcdfb731-7312-43f0-b437-9df940235650" />
<br><br>

**iv. `-sT` (TCP Connect Scan)**

```bash
nmap -sT -p 8000 localhost
```

<img width="674" height="237" alt="image" src="https://github.com/user-attachments/assets/ba78b0f4-63d1-4c82-913f-deb4e43291a3" />
<br><br>

**Are there differences with the output?**

- **`-sV`:** Actively probes port `8000` and identifies the running HTTP server implementation/version (`SimpleHTTPServer` / Python HTTP) instead of showing only `http-alt`.
- **`-v`:** Displays extra scan details such as timing, probe/discovery reasons, and live progress information.
- **`-sT`:** Completes the full TCP three-way handshake (`SYN` -> `SYN-ACK` -> `ACK`) through the OS networking stack, establishing a full connection that generates a request log entry on the server.

---

### 3. Scanning Another Target & Testing Additional Features

**Step 12: Scan ports `1–1000` and test additional features**

```bash
sudo nmap -sV -T4 -n -p 1-1000 scanme.nmap.org
```

<img width="943" height="368" alt="image" src="https://github.com/user-attachments/assets/b8858f17-60aa-4aa2-9748-45bc380df56a" />
<br><br>

**Findings:**

- **Port Range (`-p 1-1000`):** Scans TCP ports `1` through `1000` on `scanme.nmap.org`, using `-T4` for faster timing and `-n` to skip reverse DNS resolution.
- **Service Detection & Port States:** `-sV` probes open ports to identify service names and versions, while ports appear as `open` (`SYN-ACK`), `closed` (`RST`), or `filtered` (no response or dropped by a firewall/network filter).

---

## Lab B: Metasploit – Port Scanning

### 1. Module Configuration & Execution

```text
sudo msfconsole
use auxiliary/scanner/portscan/syn
set RHOSTS <target_ip>
set PORTS 1-1000
set THREADS 20
run
```

<img width="933" height="304" alt="image" src="https://github.com/user-attachments/assets/5bd68fbb-f9f2-45b0-a4a9-bdde8eefac2a" />
<br><br>

### 2. Findings & Comparison with Nmap

- **Result:** Metasploit reports `TCP OPEN` on open port(s) found within ports `1–1000` on `<target_ip>`.
- **Is it the same as Nmap?** Yes for open TCP ports—both use a half-open TCP SYN scan (`SYN` sent, `SYN/ACK` received without completing the three-way handshake) and identify the same open TCP ports on the same target and port range.
- **Differences in Output & Behavior:**
  - Metasploit prints only `TCP OPEN` lines and omits closed/filtered port counts.
  - This SYN scanner module does not run service version detection (`-sV`) or OS fingerprinting by default.
  - Running with `sudo` grants raw-packet privileges (`CAP_NET_RAW`) on the network interface, and `THREADS 20` runs checks concurrently.

---

## Lab C: File Analysis - Scanning Result (`packet1.pcap`, `packet2.pcap`, 'Network Scan.nessus`)

### 1. `packet1.pcap`
<img width="1722" height="328" alt="image" src="https://github.com/user-attachments/assets/ecb048ad-8308-4aef-9f53-63e89dbd60d6" />
Notice how it's the only one that got `seq 0/0`.
<br>
<img width="633" height="82" alt="image" src="https://github.com/user-attachments/assets/9369122e-379a-401d-b35a-02abbddc4063" />
</br>Problem was it is a base 64-encoded text. so we need to decode it.

- **Commands Used:**
  ```bash
  echo "U1VDVEYyMDIze2FpX2lzX2Nvb2x9" | base64 -d; echo
  ```
  <img width="593" height="87" alt="image" src="https://github.com/user-attachments/assets/167d7158-0592-4e43-958e-718f501cb12c" />

- **Findings:**
  - Packets `1–36` and `38–41` consist of normal `98`-byte ICMP Echo Request/Reply (`ping`) packets.
  - **Packet 37** stands out as an abnormal `70`-byte ICMP Echo Reply (`seq=0/0`) containing a 28-character Base64-encoded payload: `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`.
  - Decoding the Base64 string reveals the flag: **`SUCTF2023{ai_is_cool}`**.
- **Interpretation:** Attackers or CTF challenges can hide data inside anomalous ICMP payloads.
---

### 2. `packet2.pcap`

<img width="1905" height="472" alt="image" src="https://github.com/user-attachments/assets/ccc75d3f-8594-456e-8c29-ce2c15004536" />

There's nothing suspicious about `packet2.pcap` until the `ftp` protocol looks like a chain of response and request for a functioning website.
- **Commands Used:**
  ```bash
  tshark -r packet2.pcap "ftp"
  strings packet2.pcap | grep tinyurl
  ```
  <img width="789" height="469" alt="image" src="https://github.com/user-attachments/assets/49c68f48-c7cf-4936-bf90-5e26f83eab2d" />
`double checking` the chain of response and request
<img width="1889" height="736" alt="image" src="https://github.com/user-attachments/assets/889fe88b-d818-4e36-8a77-52679e26bb55" />
<br> back to the wireshark tool when I'm inspecting the ftp-data I found a singular packet </br>

<img width="1041" height="132" alt="image" src="https://github.com/user-attachments/assets/0c1a35e6-1578-43a6-ae45-3ac63c0299e4" />
<br> and it also shows a particular url. </br>
<img width="341" height="66" alt="image" src="https://github.com/user-attachments/assets/c82957fa-877e-4170-89dd-3f491c5da752" />
<br> again, I'm double checking in case I accidentally identify a wrong information. </br> 
<img width="1898" height="310" alt="image" src="https://github.com/user-attachments/assets/cf95bdf3-4e30-468b-9bd8-e77104fc3c2f" />
<br> the link brings me to a google docs titled "Club Tux" which shows the pigpen cipher </br>
<img width="1000" height="576" alt="image" src="https://github.com/user-attachments/assets/88cf787b-bd2a-487d-9ca6-3b28beabea58" />
<br>Then I went to DCode website to decode the pigpen cipher. and then I discovered the hidden message was EX MACHINA AVA </br>


- **Findings:**
  - **Cleartext FTP Session:** Shows `220 FTP Server Ready`, anonymous login (`USER anonymous` -> `230 Login OK`), `SYST` (`215 UNIX Type: L8`), passive mode (`227 Entering Passive Mode (171,64,20,62,147,65)`), and `RETR global_thermonuclear_war.gamerules.txt` (29 bytes).
  - **Transferred File Payload (Frame 216, `FTP-DATA`):** Contains the URL **`https://tinyurl.com/yr5zprz4`**.
  - **Cleartext TCP Stream:** Contains a *WarGames*-themed exchange (*"Did you ever play tic-tac-toe?"* / *"The game itself is pointless."*).
- **Interpretation:** This shows that attackers can hide a message in a file transferred over unencrypted FTP.
---

### 3. Interpret an Nmap Output

#### Scan Results Overview

| Port / Protocol | State | Service | Version |
| :--- | :--- | :--- | :--- |
| `21/tcp` | `open` | `ftp` | `vsftpd 2.3.4` |
| `22/tcp` | `open` | `ssh` | `OpenSSH 5.3p1` |
| `80/tcp` | `open` | `http` | `Apache 2.2.8` |
| `139/tcp` | `open` | `netbios-ssn` | — |
| `445/tcp` | `open` | `microsoft-ds` | `Windows 7 Professional 7601 Service Pack 1` |

#### 1. What can an attacker do with each port?

| Port / Protocol | Service & Version | Potential Attacker Actions |
| :--- | :--- | :--- |
| `21/tcp` | FTP (`vsftpd 2.3.4`) | Test for anonymous or weak logins, upload/download sensitive files, enumerate directories, or trigger service-level backdoors/exploits for remote shell access. |
| `22/tcp` | SSH (`OpenSSH 5.3p1`) | Attempt credential brute-forcing or password spraying, enumerate valid usernames, and use compromised accounts for remote command execution or port forwarding. |
| `80/tcp` | HTTP (`Apache 2.2.8`) | Enumerate hidden web directories/files, fingerprint hosted web applications, and exploit web application flaws such as SQL injection. |
| `139/tcp` | NetBIOS Session Service | Enumerate NetBIOS hostnames, workgroups/domains, logged-in users, and shared network resources. |
| `445/tcp` | Microsoft-DS / SMB (`Windows 7 Pro SP1`) | Enumerate SMB shares, check for null or guest sessions, capture NTLM authentication hashes, or exploit unpatched SMB vulnerabilities for remote code execution. |

#### 2. What vulnerabilities are likely present based on the version?
- **`vsftpd 2.3.4`:** Compromised distributions of `vsftpd 2.3.4` contain a known backdoor (triggered by sending `:)` in the username) that spawns a root shell on port `6200`.
- **`OpenSSH 5.3p1`:** Legacy OpenSSH version likely affected by historical username enumeration flaws and outdated cryptographic algorithms/ciphers if unhardened.
- **`Apache 2.2.8`:** End-of-life Apache 2.2 release typically vulnerable to multiple historical HTTP request parsing, CGI (`mod_cgi`), and denial-of-service CVEs.
- **`Windows 7 Professional 7601 Service Pack 1` (`139/tcp` & `445/tcp`):** End-of-support operating system; if unpatched, SMBv1 on port `445` is typically vulnerable to critical remote code execution flaws such as **EternalBlue (`MS17-010`)**.

#### 3. Which one is the highest risk and why>
- **Highest Risk:** **`445/tcp` (`microsoft-ds` on Windows 7 SP1)** alongside **`21/tcp` (`vsftpd 2.3.4`)**.
- **Justification:** Both services can allow **unauthenticated remote code execution (RCE)** with `SYSTEM`/root privileges without user interaction. Because Windows 7 SP1 is end-of-life and no longer receives security updates, an exposed SMB service on port `445` provides a direct path to full host compromise and lateral movement across the local network.

#### 4. What attack path can be built from this?
1. **Reconnaissance & Enumeration:** Discover open ports (`21`, `22`, `80`, `139`, `445`) and outdated service/OS banners via Nmap, then enumerate SMB shares (`445`), web directories (`80`), and anonymous FTP access (`21`).
2. **Initial Access / Exploitation:** Exploit unpatched SMB (`445/tcp`, e.g., MS17-010) or the `vsftpd 2.3.4` backdoor (`21/tcp`)—or exploit a vulnerable web application on port `80`—to gain an initial remote shell.
3. **Privilege Escalation & Lateral Movement:** Escalate to `SYSTEM`/administrator privileges, dump local password hashes/credentials, and pivot to adjacent internal systems over SMB (`445/tcp`) or SSH (`22/tcp`).

#### v. What should be the remediation?
- **Upgrade & Patch Systems:** Migrate off end-of-life **Windows 7 SP1** and **Apache 2.2.8** to supported, actively patched releases, and update `vsftpd` and `OpenSSH` to current versions.
- **Disable Legacy & Insecure Protocols:** Disable SMBv1, block ports `139` and `445` from untrusted networks, and replace cleartext FTP (`21/tcp`) with **SFTP** or **FTPS**.
- **Harden Access & Network Controls:** Enforce key-based authentication and login rate limiting (`fail2ban`) on SSH (`22/tcp`), disable anonymous logins, and restrict exposed services using host and perimeter firewall rules.

#### 4. Identify the OS (OS Fingerrprinting) - TTL
Image 1 <br>
<img width="1366" height="697" alt="image" src="https://github.com/user-attachments/assets/152527f1-dcb5-4903-9c43-7230d5f558ff" />
</br>
Answer : The ping output shows TTL = 64, so directly this OS is Linux since default TTL value for Linux is 64

Image 2 <br>
<img width="646" height="480" alt="image" src="https://github.com/user-attachments/assets/f2c5703e-61ea-45e1-b2ca-042edafab803" />
</br>
Answer : The wireshark capture shows ICMP packets with TTL 225. A TTL value of 255 indicates a cisco router or other network device since even in the window title it stated FastEthernet interface.

Image 3 <br>
<img width="1080" height="682" alt="image" src="https://github.com/user-attachments/assets/fd688844-42ca-47a2-b6c8-456f818ccc5e" />
</br>
Answer : The TTL shows 128 which directly show that it is Windows OS since 128 is the default TTL value for Windows.

#### 5. Analyse the Nessus file
Upload to your nessus (Network_Scan.nessus) and analyse the files. Focus on critical or high
findings that was identifies in analysis named “Ghostcat”.
<img width="999" height="438" alt="image" src="https://github.com/user-attachments/assets/1e81f62f-c751-4bba-b835-7c6d28f28c2e" />
searching up cat and found 3 identified vulnerabilities
<br><img width="763" height="383" alt="image" src="https://github.com/user-attachments/assets/7ffd2b81-d187-4bec-b27a-d5ac40963511" /> </br>
I opened the mixed and discovered that there's 3 vulnerabilities regarding the scan.
<br> <img width="741" height="322" alt="image" src="https://github.com/user-attachments/assets/9a255fe1-e92c-4bd1-9a2d-9e06dcc1c9bd" /> </br>
However, following the instruction of the question, I opened the highest severity and found the required target.
<br>
<img width="352" height="110" alt="image" src="https://github.com/user-attachments/assets/627691c6-8386-4557-882a-a71529f4b44e" /> </br>
Some additional information 
### 1. What is the affected Port number
8009 (Apache JServ Protocol / AJP)
### 2. What is the affected protocol
TCP
### 3. What is the CVSS Score of vulnerability found
9.8 (CVSS v3.0 Critical)
### 4. Can you find any exploit related to this vulnerability?
Yes, for example a remote, unauthenticated attacker could exploit this vulnerability to read web application files from a vulnerable server.In instances where the vulnerable server allows file uploads, an attacker could upload malicious JavaServer Pages (JSP) code within a variety of file types and gain remote code execution.
### 5. Find CVE for this vulnerability.
CVE-2020-1938, CVE-2020-1745


