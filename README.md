
# Email Server Infrastructure

This repository contains the configuration guides and automation scripts for deploying a private, secure email server. The infrastructure isolates mail traffic on a private network while permitting seamless, authenticated client-to-client interaction using Mozilla Thunderbird.

## Technical Stack
* **Operating System:** Ubuntu Linux Server
* **MTA (Mail Transfer Agent):** Postfix
* **MDA (Mail Delivery Agent):** Dovecot
* **Cryptography:** OpenSSL (Self-Signed Certificates)
* **Networking:** Tailscale (Mesh VPN)
* **Domain:** `nastp.lab`
* **Automation:** Ansible

## Repository Contents
* `installThunderbird.yml`: Ansible playbook for automated Thunderbird deployment across Linux client nodes.
* `Project_Report.pdf`: Comprehensive documentation of the architecture, troubleshooting, and configuration processes.

---

## Core Configuration Steps

### 1. Service Installation
Update your system and install the required mail utilities. When prompted by Postfix, select "Internet Site" and set the system mail name to `nastp.lab`.
```bash
sudo apt update
sudo apt install postfix dovecot-core dovecot-imapd -y

```

### 2. Cryptographic Setup (OpenSSL)

Generate a self-signed certificate for the local domain to enforce TLS encryption over the network.

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nastp.lab.key -out /etc/ssl/certs/nastp.lab.crt

```

### 3. Postfix (SMTP) Configuration

Configure Postfix to use the generated certificates and enable the secure submission port.

```bash
sudo postconf -e 'smtpd_tls_cert_file = /etc/ssl/certs/nastp.lab.crt'
sudo postconf -e 'smtpd_tls_key_file = /etc/ssl/private/nastp.lab.key'
sudo postconf -e 'smtpd_use_tls = yes'

```

Uncomment the `submissions` section in `/etc/postfix/master.cf` to enable Port 465, then restart Postfix:

```bash
sudo systemctl restart postfix

```

### 4. Dovecot (IMAP) Configuration

Point Dovecot to the SSL certificates in `/etc/dovecot/conf.d/10-ssl.conf`:

```text
ssl = yes
ssl_cert = </etc/ssl/certs/nastp.lab.crt
ssl_key = </etc/ssl/private/nastp.lab.key

```

Enable the Postfix auth socket in `/etc/dovecot/conf.d/10-master.conf` so Postfix can verify user passwords during the handshake:

```text
unix_listener /var/spool/postfix/private/auth {
  mode = 0666
  user = postfix
  group = postfix
}

```

Restart Dovecot to apply changes:

```bash
sudo systemctl restart dovecot

```

### 5. Secure Network Routing (Tailscale)

To keep the server off the public internet and bypass local NAT restrictions, deploy it behind a Tailscale mesh VPN.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

```

Ensure your DNS server has an **A Record** pointing the hostname to your server's Tailscale IP, and an **MX Record** routing `nastp.lab` to the mail server.

### 6. User Provisioning

Because this setup utilizes local system accounts for mailboxes, simply add users via the Linux terminal. The OS will automatically provision their mailbox directories.

```bash
sudo adduser username

```

---

## Client Setup & Automation (Mozilla Thunderbird)

### 1. Automated Client Installation

To automate the installation of Thunderbird on Ubuntu client nodes, install Ansible and run the included playbook directly on the client machine:

```bash
sudo apt update
sudo apt install ansible -y
sudo ansible-playbook installThunderbird.yml --connection=local

```

### 2. Client Configuration

Once installed, launch the application by typing `thunderbird` in your terminal. To connect to the mail server, ensure the client machine is authenticated on the same Tailscale network as the server. Use the following parameters to configure the client:

* **Incoming Server (IMAP):** Port 993
* **Outgoing Server (SMTP):** Port 465
* **Connection Security:** SSL/TLS
* **Authentication Method:** Normal Password
* **Server Address:** Your server's Tailscale IP address (or `mail.nastp.lab` if DNS resolution is active).

*Note: Because this infrastructure utilizes self-signed certificates for internal privacy, clients will need to accept a permanent security exception upon their first login to establish the encrypted tunnel.*

