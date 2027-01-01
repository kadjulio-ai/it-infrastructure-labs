# Laboratory 06 – Cybersecurity Fundamentals

## Overview

This laboratory focuses on basic cybersecurity practices and security assessment procedures in an Ubuntu Server environment.

The activities include network scanning, service identification, SSH configuration auditing, firewall inspection, packet capture, log analysis, public key authentication, and SSH hardening.

The main goal was to understand how to inspect a Linux server, identify potential security issues, and apply basic security improvements.

## Lab Environment

- **Host OS:** Windows 11
- **Virtualization:** Oracle VirtualBox 7.2.12
- **Guest OS:** Ubuntu Server 24.04 LTS
- **Virtual Machine:** Ubuntu2404
- **RAM:** 4 GB
- **vCPUs:** 2
- **Network Mode:** NAT
- **Guest IP Address:** 10.0.2.15
- **SSH Connection:** localhost, port 2222 (host port forwarding to guest port 22)
- **User:** kate

## Tools Used

- Nmap
- OpenSSH
- UFW (Uncomplicated Firewall)
- tcpdump
- curl
- ss
- journalctl
- apt
- ssh-keygen
- scp

---

## Security Assessment and Initial Checks

### Test 01 – Open Port Scanning

**Objective:** Identify open ports on the server.

Command:

```bash
nmap 127.0.0.1
```

A more detailed scan was performed to inspect the server's exposed services.
<br>

![Nmap scan](screenshots/nmap-scan.png)

*Figure 1 - Nmap scan output showing open ports and OpenSSH service identification.*
<br>
<br>

### Test 02 – Service Identification

**Objective:** Identify the services and versions running on open ports.

Command:

```bash
sudo nmap -sV 127.0.0.1
```

The scan identified OpenSSH 9.6p1 on port 22.

### Test 03 – SSH Configuration Check

**Objective:** Inspect the initial SSH server configuration.

Command:

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

Initial results:

```text
permitrootlogin without-password
pubkeyauthentication yes
passwordauthentication yes
```

The results showed that public key authentication was enabled, while password authentication was also allowed.

### Test 04 – Authentication Attempt Analysis

**Objective:** Inspect SSH authentication logs and identify successful or failed login attempts.

Command:

```bash
sudo journalctl -u ssh --no-pager -n 30
```

Additional filtering:

```bash
sudo journalctl -u ssh --no-pager | grep -Ei 'failed password|invalid user|authentication failure'
```

Successful SSH login events were found. No entries matching the searched failure patterns were returned.

### Test 05 – Port Inspection

**Objective:** Inspect listening network ports and identify the services using them.

Command:

```bash
sudo ss -tulnp
```

The inspection identified SSH listening on TCP port 22, as well as DNS and DHCP-related UDP sockets.

### Test 06 – Firewall Rules Inspection

**Objective:** Verify the firewall status and configured rules.

Command:

```bash
sudo ufw status verbose
```

Results showed:

- Firewall status: active
- Default incoming policy: deny
- Default outgoing policy: allow
- SSH port 22 allowed for IPv4 and IPv6
<br>

![UFW status](screenshots/ufw-status.png)

*Figure 2 - UFW status showing default policies and port 22 allowed.*
<br>
<br>

### Test 07 – Firewall Blocking Log Inspection

**Objective:** Search kernel logs for UFW-related firewall events.

Command:

```bash
sudo journalctl -k -b | grep -i UFW
```

No matching entries were returned during this inspection.

This result does not necessarily mean that no packets were blocked. It only indicates that no matching UFW entries were found in the queried logs.

### Test 08 – System Version and Security Updates Check

**Objective:** Check the installed kernel version and identify available package updates.

Commands:

```bash
uname -r
```

```bash
sudo apt list --upgradable
```

The system initially used kernel version 6.8.0-151-generic, and available updates included a newer kernel version.

### Test 09 – Package List Update

**Objective:** Refresh the local package index.

Command:

```bash
sudo apt update
```

The package list was successfully updated without errors.

The subsequent system upgrade installed 119 package updates.

---

## Network Traffic Analysis

### Test 10 – Packet Capture with Tcpdump

**Objective:** Capture and inspect network traffic.

Commands:

```bash
tcpdump --version
```

```bash
ip -br addr
```

```bash
sudo tcpdump -i enp0s3 -c 10
```

The output showed different types of network traffic, including:

- ICMPv6 router advertisements
- Multicast listener reports
- DNS reverse lookup requests
- ARP requests

A DNS-specific capture was also performed:

```bash
sudo tcpdump -i enp0s3 -n port 53 -c 10
```

DNS queries and responses were observed, including A (IPv4) and AAAA (IPv6) records.
<br>

![DNS packet capture](screenshots/tcpdump-dns.png)

*Figure 3 - DNS queries and responses showing A and AAAA records.*
<br>
<br>

### Test 11 – HTTP/HTTPS Traffic Analysis

**Objective:** Inspect HTTPS traffic and analyze HTTP response headers.

Command:

```bash
sudo tcpdump -i enp0s3 -n 'tcp port 443' -c 10
```

An HTTPS request was also performed:

```bash
curl -I https://ubuntu.com
```

The packet capture showed TCP connection establishment and encrypted TLS traffic.

The response headers included:

- Strict-Transport-Security
- Content-Security-Policy
- X-Content-Type-Options
- Referrer-Policy
- Cache-Control

These headers provide information about browser security policies, transport security, and caching behavior. They additionaly help enforce secure browser behavior and reduce certain web-based security risks.

<br>

![HTTPS headers](screenshots/https-headers.png)

*Figure 4 - curl -I command output showing HTTPS security headers.*

Note: The Content-Security-Policy (CSP) header was included in the server response but is not displayed in full in the screenshot due to its considerable length. It defines the permitted sources for different types of web content.
<br>
<br>

### Test 12 – Network Connection Inspection

**Objective:** Inspect active and listening network connections.

Commands:

```bash
sudo ss -tunap
```

```bash
sudo ss -tnp state established
```

The inspection identified listening SSH and DNS sockets, as well as UDP sockets used by DNS and DHCP services.

No established TCP connections were displayed in the second command at the time of inspection.

---

## SSH Security Analysis

### Test 13 – SSH Log Analysis

**Objective:** Review SSH service logs and identify authentication events.

Command:

```bash
sudo journalctl -u ssh --no-pager -n 30
```

The logs showed:

- SSH service startup and listening events
- Successful authentication for user `kate`
- SSH connections originating from the VirtualBox host-side address 10.0.2.2
- No matching failed authentication entries in the searched log patterns

### Test 14 – SSH Server Configuration Audit

**Objective:** Inspect the SSH server configuration file and effective security settings.

Commands:

```bash
ls -l /etc/ssh/sshd_config
```

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|x11forwarding'
```

The initial effective configuration included:

```text
permitrootlogin without-password
pubkeyauthentication yes
passwordauthentication yes
x11forwarding yes
```

The configuration was reviewed before applying security hardening.

### Test 15 – SSH File and Directory Permissions

**Objective:** Verify permissions on the SSH configuration directory and related files.

Commands:

```bash
ls -ld ~/.ssh
```

```bash
ls -la ~/.ssh
```

The `.ssh` directory had permissions set to 700, while `authorized_keys` and `known_hosts` had permissions set to 600.

The `authorized_keys` file was initially empty.

---

## SSH Public Key Authentication

### Test 16 – Preparation for SSH Public Key Authentication

**Objective:** Prepare the Windows host and Ubuntu Server for public key authentication.

On Windows PowerShell, the SSH key pair was generated using Ed25519:

```powershell
ssh-keygen -t ed25519
```

The generated files were:

- `id_ed25519` – private key
- `id_ed25519.pub` – public key
<br>

![SSH key generation](screenshots/ssh-key-generation.png)

*Figure 5 - Public and private SSH key pair generation using ssh-keygen. (some parts were intentionally omitted)*
<br>
<br>

The public key file was checked:

```powershell
Test-Path "$env:USERPROFILE\.ssh\id_ed25519.pub"
```

The public key was transferred to the Ubuntu Server using SCP:

```powershell
scp -P 2222 "$env:USERPROFILE\.ssh\id_ed25519.pub" kate@localhost:/home/kate/
```

This step prepared the public key for installation on the server.

### Test 17 – SSH Public Key Authentication Test

**Objective:** Configure and test SSH login using public key authentication.

On Ubuntu Server, the public key was added to the authorized keys file:

```bash
cat ~/id_ed25519.pub >> ~/.ssh/authorized_keys
```

The file permissions were adjusted:

```bash
chmod 600 ~/.ssh/authorized_keys
```

The resulting file permissions were verified:

```bash
ls -l ~/.ssh/authorized_keys
```

From Windows PowerShell, the SSH connection was tested using the private key:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 kate@localhost
```

Authentication succeeded. The private key passphrase was requested instead of the Ubuntu account password.

<br>

![SSH public key login](screenshots/ssh-key-login.png)

*Figure 6 - Successful SSH connection using private key authentication.*
<br>

This confirmed that public key authentication was working correctly.
<br>
<br>

### Test 18 – SSH Hardening

**Objective:** Improve SSH server security by disabling password authentication and X11 forwarding.

Before making changes, a backup of the SSH configuration file was created:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
```

The following settings were changed in `/etc/ssh/sshd_config`:

```text
PasswordAuthentication no
X11Forwarding no
```

The configuration syntax was checked:

```bash
sudo sshd -t
```

The effective configuration was then verified:

```bash
sudo sshd -T | grep -E 'passwordauthentication|x11forwarding|pubkeyauthentication'
```

Final results:

```text
pubkeyauthentication yes
passwordauthentication no
x11forwarding no
```
<br>

![SSH hardening](screenshots/ssh-hardening.png)

*Figure 7 - Three SSH configuration parameters modified to harden security.*
<br.
<br>

The SSH service was reloaded:

```bash
sudo systemctl reload ssh
```

Finally, a new SSH connection was tested from Windows PowerShell with password authentication explicitly disabled:

```powershell
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2222 kate@localhost
```

The connection succeeded using public key authentication.

---

## Conclusion

This laboratory provided practical experience with basic cybersecurity assessment and Linux server security.

The activities covered network scanning, service identification, firewall inspection, package updates, packet capture, HTTPS traffic analysis, SSH log monitoring, file permissions, and public key authentication.

The final SSH hardening stage successfully disabled password authentication and X11 forwarding while maintaining public key authentication.

These exercises helped develop practical skills in Linux administration, network monitoring, and basic server security.

## Skills Practiced

- Network scanning with Nmap
- Service and port identification
- SSH configuration auditing
- Authentication log analysis
- Firewall inspection with UFW
- Package management with APT
- Network packet capture with Tcpdump
- HTTP/HTTPS traffic inspection
- Network connection monitoring with `ss`
- SSH file permission management
- Public key authentication with Ed25519
- SSH hardening
