# Walkthrough

## 1. Environment

- **Attacker:** Kali Linux (VMware Workstation)
- **Target:** Metasploitable2 (VMware Workstation, same NAT'd network)
- Both VMs on the same private subnet.

## 2. Reconnaissance — `nmap`

Ran an `nmap` scan against the target to enumerate open ports and services.

![nmap scan](images/13-nmap-scan.png)

Notable open ports discovered: `21` (ftp), `22` (ssh), `23` (telnet), `25` (smtp), `53` (domain), `80` (http), `111` (rpcbind), `139/445` (samba), `512-514` (r-services), `1099` (rmiregistry), `1524` (ingreslock), among others — a long list of intentionally vulnerable services typical of Metasploitable2.

## 3. Exploit research — `searchsploit`

Used the local Exploit-DB mirror (`searchsploit`) to look for known exploits matching services and versions found during recon.

Updated exploitdb first:

![apt upgrade exploitdb](images/02-apt-upgrade-exploitdb.png)

Browsed exploit-db categories and searched by service:

![searchsploit ftp](images/01-searchsploit-ftp.png)
![searchsploit ftp results](images/19-searchsploit-ftp-v2.png)
![searchsploit vsftpd](images/18-searchsploit-vsftpd.png)

Also explored other searches for reference/practice (Windows, PHP):

![searchsploit windows](images/17-searchsploit-windows.png)
![searchsploit windows 10 filtered](images/16-searchsploit-windows10-filtered.png)
![searchsploit php](images/15-searchsploit-php.png)

Reviewed a sample exploit write-up directly from exploitdb (Axigen XSS, unrelated CVE used just to see exploit-db entry format):

![nano exploit details](images/14-nano-axigen-exploit.png)

The FTP banner from the nmap scan (`vsFTPd 2.3.4`) matched a well-known backdoor vulnerability:

![searchsploit vsftpd match](images/12-msf-search-vsftpd.png)

## 4. Exploitation — Metasploit

Launched `msfconsole` and explored core commands:

![msf help menu](images/07-msf-help-menu.png)
![msf search usage](images/08-msf-search-usage.png)

(Had an early msfconsole crash on first attempt — restarted cleanly and continued.)

![msf crash log](images/09-msf-crash-log.png)

Searched and browsed exploit modules within Metasploit itself:

![msf show exploits](images/04-msf-show-exploits.png)
![msf search windows](images/06-msf-search-windows.png)
![msf info tftp exploit](images/05-msf-info-tftp-exploit.png)

Also experimented with an unrelated web exploit module for practice (vTiger CRM SOAP upload):

![msf vtiger soap set](images/03-msf-vtiger-soap-set.png)

Selected the vsFTPd 2.3.4 backdoor module and reviewed its options:

![msf show options vsftpd](images/11-msf-show-options-vsftpd.png)

Set `RHOSTS` to the target IP and ran the exploit:

```
msf exploit(unix/ftp/vsftpd_234_backdoor) > set RHOSTS TARGET_IP
msf exploit(unix/ftp/vsftpd_234_backdoor) > exploit
```

## 5. Result — Meterpreter shell obtained

The exploit succeeded — the vsFTPd backdoor spawned a shell, and Metasploit upgraded it into a full Meterpreter session.

![exploit success meterpreter](images/10-exploit-success-meterpreter.png)

```
meterpreter > ls
Listing: /
...
```

Confirmed remote code execution and file listing access on the target root filesystem.

## Notes / lessons

- vsFTPd 2.3.4's source was maliciously backdoored between 2011-06-30 and 2011-07-03 — any server running that exact build responds to a crafted username containing `:)` by opening a shell on port 6200.
- This is one of the most commonly used "first exploit" demonstrations in penetration testing training due to its reliability and zero required configuration.
- See [notes/vsftpd-234-backdoor.md](../notes/vsftpd-234-backdoor.md) for more detail on how the exploit works.
