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
