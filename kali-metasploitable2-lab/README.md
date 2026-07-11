# Kali Linux – Metasploitable2 Exploitation Lab

A hands-on penetration testing lab using **Kali Linux** and the **Metasploit Framework** against **Metasploitable2** (an intentionally vulnerable Linux VM built for security training) in VMware Workstation.

## Overview

This lab walks through a full mini pentest cycle:

1. Reconnaissance with `nmap`
2. Exploit research with `searchsploit` and the Exploit Database
3. Exploitation via Metasploit (`msfconsole`)
4. Gaining a Meterpreter shell on the target

**Target:** Metasploitable2 (intentionally vulnerable VM — safe to attack, designed for this purpose)
**Attacker:** Kali Linux

> IP addresses in screenshots and notes have been redacted/replaced with placeholders (`TARGET_IP`, `ATTACKER_IP`) since this was run on a local NAT'd VMware network.

## Repo structure

```
kali-metasploitable2-lab/
├── README.md
├── docs/
│   ├── walkthrough.md      # Full step-by-step writeup
│   └── images/              # Terminal screenshots
└── notes/
    └── vsftpd-234-backdoor.md  # Notes on the exploit used
```

## Key result

Successfully exploited the **vsFTPd 2.3.4 backdoor** (`exploit/unix/ftp/vsftpd_234_backdoor`) on the target, obtaining a Meterpreter session and confirming remote code execution.

See [docs/walkthrough.md](docs/walkthrough.md) for the full process.

## Disclaimer

This lab was performed entirely against **Metasploitable2**, a deliberately vulnerable virtual machine distributed by Rapid7 specifically for security training and Metasploit practice. All activity took place in an isolated local VM environment. This is not a guide for attacking systems you don't own or have explicit permission to test.
