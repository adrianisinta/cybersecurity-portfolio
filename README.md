# 🛡️ Cybersecurity Portfolio

## About Me

Hello! My name is **Adrian Isinta**, and I am a cybersecurity student with a strong interest in hands-on technical problem solving. I became interested in cybersecurity first through network security and offensive security topics, then got into Capture The Flag (CTF) competitions, where I enjoy breaking down real-world security problems and learning how attackers exploit weaknesses in systems. These challenges helped me better understand how defensive security practices are informed by offensive techniques.

I am especially interested in **enumeration & exploitation**, **web application exploitation**, and **cryptography**, and I enjoy using tools to analyze, decode, and uncover hidden information. I am currently continuing my studies toward SANS/GIAC certifications.

---

## National Cyber League (NCL) Experience

I have competed in the National Cyber League, a nationwide cybersecurity competition that evaluates technical skills across multiple domains through timed, real-world–inspired challenges.

### 👥 NCL Fall 2026 Team Game — Team "SANS.edu Zero Trust Issues"

- **Standard Student Rank:** 24 out of 3,034 teams
- **National Percentile:** 100th
- **Performance Score:** 3,000 / 3,000 (perfect score)
- **Accuracy:** 97.1% (national average: 67.5%)
- **Completion:** 100% (national average: 52.8%)

Our team achieved **100% completion across all nine categories** and a perfect performance score, with top-category finishes in OSINT (100th percentile), Password Cracking, and Cryptography (99th percentile each). The team game reinforced the value of dividing work by each member's strengths, handing off stalled challenges for fresh eyes, and coordinating under time pressure.

🔗 **2026 Team Game Report:** https://cyberskyline.com/report/MT3TWQA8NAJM

### 🏆 NCL Fall 2026 Individual Game

- **Standard Student Rank:** 168 out of 5,961
- **National Percentile:** 98th
- **Performance Score:** 2,660 / 3,000
- **Accuracy:** 84.9% (national average: 74.8%)
- **Completion:** 93.3% (national average: 46.2%)
- **Earned:** SANS.edu NCL Challenge Coin (80%+ completion and accuracy) · 21 CompTIA CEU hours

Top categories (99th–98th percentile): **Cryptography**, **Enumeration & Exploitation**, and **Password Cracking** — scoring 100% completion and accuracy in both Cryptography and Enumeration & Exploitation.

🔗 **2026 Individual Report:** https://cyberskyline.com/report/62M1G28A330H

### NCL Fall 2025 Individual Game

- **National Rank:** 1,130 out of 7,873
- **National Percentile:** 86th
- **Performance Score:** 1,430 / 3,000
- **Completion Rate:** 60.7%

🔗 **2025 Individual Report:** https://cyberskyline.com/report/MX7DBUFLPL95

Across seasons my individual percentile rose from the **86th to the 98th**, with performance score nearly doubling and completion climbing from ~61% to 93% — a year of deliberate practice in exploitation, web, and cryptography.

---

## Skill Highlights by Category

> ⚠️ **Note:** In accordance with NCL policies, detailed challenge solutions and walkthroughs are not publicly shared. The items below describe skills and tools at a category level only.

### 🔐 Cryptography
- Identified and decoded a range of classical and modern encodings (A1Z26, Morse, ROT, NATO phonetic, tap code, pseudo-languages)
- Exploited XOR and AES-CTR keystream reuse using known-plaintext and crib-dragging attacks
- Verified Merkle-tree integrity to detect a tampered transaction
- Reverse-engineered compiled Python bytecode, and exploited a public-key weakness to decrypt another user's vault
- Broke an LFSR-based stream-cipher keystream generator

### 💻 Enumeration & Exploitation
- Reverse-engineered input validators and obfuscated malware
- Chained privilege escalation via SMB share access and abuse of a root-run script
- Achieved remote code execution by exploiting a heap use-after-free in a C++ binary
- Practiced reading disassembly and reasoning about memory-safety flaws in compiled programs

### 🌐 Web Application Exploitation
- Exploited IDOR and unsigned, client-controlled tokens to reach admin-only data
- Leveraged path traversal (server- and client-side) and web-server vulnerabilities to read sensitive files and reach restricted routes
- Chained advanced client-side attacks (stored XSS + CSRF + SSTI; CSPT + CRLF injection) to bypass access controls

### 🔑 Password Cracking
- Identified hash types and cracked SHA-family, MD5, NTLM, sha512crypt, and KeePass (KDBX) hashes
- Used John the Ripper, hashcat, and mdxfind with wordlist, rule, hybrid mask, combinator, and fingerprint attacks
- Extracted and cracked hashes from ZIP, Office documents, and htpasswd files

### 📊 Log Analysis
- Parsed Apache, CEF, and Zeek logs to identify directory traversal, data exfiltration, and compromised workstations
- Cross-referenced proprietary binary logs with undocumented fields to identify bad actors

### 📡 Network Traffic Analysis
- Analyzed packet captures to enumerate services and trace ARP poisoning, LLMNR spoofing, and NTLM relay
- Decoded encrypted radio-protocol communications and investigated wireless handshake artifacts
- Manually crafted packets to perform port knocking

### 🔎 Open Source Intelligence (OSINT)
- Used public data sources, geolocation and mapping services, certificate chains, ASN lookups, and image-provenance analysis
- Reconstructed real-world–style investigations from publicly available information

### 🧪 Forensics
- Recovered exposed secrets with YARA pattern matching and reconstructed browser artifacts
- Performed entropy analysis to identify and reconstruct encrypted files
- Analyzed radio-signal frequencies to identify and decode an unknown protocol

### 🔭 Scanning & Reconnaissance
- Enumerated services via banner analysis and the Linux `/proc` filesystem
- Walked a DNSSEC NSEC chain to enumerate a zone, and built multi-hop SOCKS tunnels with Chisel for lateral movement

---

## Reflections & Growth

Across three NCL games, this competition has been one of the most valuable parts of my cybersecurity learning journey. In the individual game my national percentile rose year over year from the 86th to the 98th, and in the Fall 2026 team game our team placed 24th of 3,034 with a perfect score and 100% completion across every category. Beyond the technical skills, NCL reinforced habits that matter in real security work: methodical enumeration, familiarity with the right tools, careful time management under pressure, and — in the team game — coordinating effort and handing off problems to teammates with complementary strengths. I perform strongest in cryptography, enumeration & exploitation, web application exploitation, and password cracking, and I continue to grow in forensics and advanced binary exploitation.
