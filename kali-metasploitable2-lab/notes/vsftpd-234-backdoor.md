# vsFTPd 2.3.4 Backdoor — Notes

**Module:** `exploit/unix/ftp/vsftpd_234_backdoor`
**Type:** Backdoor command execution
**Rank:** Excellent
**CVE:** N/A (malicious source tampering, not a code vulnerability)

## Background

Between June 30, 2011 and July 3, 2011, the vsFTPd 2.3.4 source tarball hosted on the official download site was replaced with a maliciously modified version by an unknown attacker. Anyone who downloaded and compiled vsFTPd during that window unknowingly built in a backdoor.

## How it works

The backdoor triggers when a client sends a username containing the smiley face sequence `:)` during FTP login. This causes the server to open a listener on **TCP port 6200**, which spawns a root shell for anyone who connects to it.

Metasploit's module automates this entire process:
1. Connects to the FTP service (port 21) with a crafted username containing `:)`
2. Waits briefly for the backdoor listener to spawn on port 6200
3. Connects to port 6200 and upgrades the resulting shell into a Meterpreter session

## Why Metasploitable2 is vulnerable

Metasploitable2 ships with this exact backdoored vsFTPd build intentionally, specifically so learners can practice this exploit safely in an isolated lab.

## Key takeaway

This is a supply-chain compromise, not a code-level vulnerability — a good reminder to verify checksums/signatures of downloaded software, especially older or less-actively-maintained packages.
