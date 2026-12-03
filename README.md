# Lab 6: Network & Vulnerability Scanning

- **Name:** Muhammad Afif Hidayatullah bin Hasbullah
- **Class:** L02-B02
- **Subject:** Vulnerability Analysis

---

## Lab A: Nmap Port & Service Scanning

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

- **`-sV`:** Actively probes port `8000` and identifies the running HTTP server implementation/version instead of showing only `http-alt`.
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

**Findings :**

- **Port Range (`-p 1-1000`):** Scans TCP ports `1` through `1000` on `<target>`, using `-T4` for faster timing and `-n` to skip reverse DNS resolution.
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

## Lab C: VLE File Analysis (`Network Scan.nessus`, `packet1.pcap`, `packet2.pcap`)

### 1. `Network Scan.nessus`

`[Insert Screenshot of Imported Nessus Scan Results]`
<br><br>

- **Findings:** Imported from `Network_Scan.nessus` (configured under **Basic Network Scan**). Record your scanned host IP, open ports, and Critical/High/Medium findings from the **Vulnerabilities** tab.
- **Interpretation:** Address Critical and High severity findings first—especially remotely exposed services, weak or default authentication, and unpatched/outdated software.

---

### 2. `packet1.pcap`

`[Insert Screenshot of Wireshark Capture for packet1.pcap]`
<br><br>

- **Findings:**
  - Contains sequential ICMP Echo Request (`ping`) packets alongside a TCP packet carrying a Base64-encoded string: `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`.
  - Decoding the Base64 string reveals `SUCTF2023{ai_is_cool}`.
- **Interpretation:** Shows how hidden text or flags can be carried inside network capture traffic and extracted by inspecting packet payloads in Wireshark.

---

### 3. `packet2.pcap`

`[Insert Screenshot of Wireshark TCP Stream for packet2.pcap]`
<br><br>

- **Findings:**
  - **Cleartext FTP Session:** Shows `220 FTP Server Ready`, anonymous login (`USER anonymous` -> `230 Login OK`), `SYST` (`215 UNIX Type: L8`), passive mode (`227 Entering Passive Mode (171,64,20,62,147,65)`), and transfer of `global_thermonuclear_war.gamerules.txt` containing `https://tinyurl.com/yr5zprz4`.
  - **Cleartext TCP Stream:** Contains a *WarGames*-themed exchange (*"Did you ever play tic-tac-toe?"* / *"The game itself is pointless."*).
- **Interpretation:** Because FTP transmits commands, credentials, and file contents in cleartext, packet captures can expose transferred files and session text (`Follow -> TCP Stream`). Disable anonymous FTP access and use encrypted alternatives such as **SFTP** or **FTPS**.
