
# Secure Small Network & Automation Toolkit

Developed for the National CERT Internship Program, this mini-project demonstrates a fully functioning local email infrastructure hosted on a hardened Ubuntu virtual machine. It features self-signed SSL/TLS encryption, strict UFW firewall policies, least-privilege access controls, and a custom Python automation script to continuously validate the network's security posture.

## Project Details
* **Domain:** `internal.lab`
* **Team:** Mohsin Rasul, Usman, Rana Rameez, Abdul Rehman, Hasnain Masood
* **Technologies:** Postfix, Dovecot, OpenSSL, Python 3, UFW, Ubuntu (VMware)

## 1. Core Infrastructure Setup

**User Account Creation**
Created system accounts for the team to establish separate, least-privilege mailboxes:
```bash
sudo adduser mohsin
sudo adduser usman
sudo adduser rameez
sudo adduser rehman
sudo adduser hasnain

```

**SSL/TLS Certificate**
Generated a self-signed certificate to secure the network traffic:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/internal.lab.key -out /etc/ssl/certs/internal.lab.crt

```

**Postfix SMTP Configuration**
Configured Postfix to use the SSL certificate:

```bash
sudo postconf -e 'smtpd_tls_cert_file = /etc/ssl/certs/internal.lab.crt'
sudo postconf -e 'smtpd_tls_key_file = /etc/ssl/private/internal.lab.key'
sudo postconf -e 'smtpd_use_tls = yes'

```

Opened Port 465 by editing `/etc/postfix/master.cf` and uncommenting:

```text
submissions     inet  n       -       y       -       -       smtpd
  -o syslog_name=postfix/submissions
  -o smtpd_tls_wrappermode=yes

```

Restarted Postfix: `sudo systemctl restart postfix`

**Dovecot IMAP Configuration**
Enabled SSL in `/etc/dovecot/conf.d/10-ssl.conf`:

```text
ssl = yes
ssl_cert = </etc/ssl/certs/internal.lab.crt
ssl_key = </etc/ssl/private/internal.lab.key

```

Restarted Dovecot: `sudo systemctl restart dovecot`

## 2. Client Setup (Thunderbird)

End devices were configured to connect to the server manually over the bridged network. Due to the private network structure, the self-signed certificate exception was permanently accepted on the initial connection.

* **IMAP (Incoming):** Port 993 | SSL/TLS | Normal Password
* **SMTP (Outgoing):** Port 465 | SSL/TLS | Normal Password

## 3. System Hardening

The Ubuntu host was locked down to ensure a secure operating environment.

**Firewall Configuration (UFW)**
Default policies were applied to drop unused traffic, explicitly allowing only SSH and secure mail ports:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 465/tcp
sudo ufw allow 993/tcp
sudo ufw enable

```

**SSH Hardening**
Root login was permanently disabled to enforce least-privilege access. Modified `/etc/ssh/sshd_config`:

```text
PermitRootLogin no

```

Restarted SSH: `sudo systemctl restart ssh`

## 4. Automation Toolkit

A custom Python script (`securityCheck.py`) was developed to automatically poll the system's security posture and verify that all hardening measures remain active.

**Execution:**

```bash
sudo python3 securityCheck.py

```

**Validation Checks Performed:**

1. Verifies the Postfix service is actively running.
2. Verifies the Dovecot service is actively running.
3. Parses `/etc/ssh/sshd_config` to confirm root login is explicitly disabled.
4. Checks UFW status to confirm the firewall is active.
5. Verifies ports 22, 465, and 993 are the only allowed ingress routes.

```

```
