Here is the updated `README.md` perfectly aligned with the configuration and architectural changes detailed in your final LaTeX report. I removed the Tailscale dependencies and updated Step 5 and the client settings to reflect the VMware Bridged Mode and the Netplan static IP (192.168.18.78).

```markdown
# Email Server Infrastructure

This repository contains the configuration guides and automation scripts for deploying a private, secure email server. The infrastructure isolates mail traffic on a private network while permitting seamless, authenticated client-to-client interaction using Mozilla Thunderbird.

## Technical Stack
* **Operating System:** Ubuntu Linux Server
* **MTA (Mail Transfer Agent):** Postfix
* **MDA (Mail Delivery Agent):** Dovecot
* **Cryptography:** OpenSSL (Self-Signed Certificates)
* **Networking:** VMware Bridged Mode & Netplan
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

### 5. Static Network Routing (Netplan)

To expose the server to physical host machines across the local network, set the hypervisor network adapter to Bridged Mode. To prevent boot delays and lock the server's location, apply a static Netplan configuration.

Create or edit `/etc/netplan/01-netcfg.yaml`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 192.168.18.78/24
      routes:
        - to: default
          via: 192.168.18.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]

```

Apply the configuration to the kernel:

```bash
sudo netplan apply

```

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

Once installed, launch the application by typing `thunderbird` in your terminal. Ensure the client machine is connected to the same bridged network subnet as the server. Use the following parameters to configure the client:

* **Incoming Server (IMAP):** Port 993
* **Outgoing Server (SMTP):** Port 465
* **Connection Security:** SSL/TLS
* **Authentication Method:** Normal Password
* **Server Address:** `192.168.18.78`

*Note: Because this infrastructure utilizes self-signed certificates for internal privacy, clients will need to accept a permanent security exception upon their first login to establish the encrypted tunnel.*

```

```
