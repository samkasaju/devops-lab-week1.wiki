# Project 1 - Server Setup

## Goal
Provision a Ubuntu server and configure it for a new user with SSH access, 
sudo privileges, firewall rules, and audit logs.

## Steps Taken

### 1. User Creation (ssh_setup.sh)
- Created user `devopsuser` with sudo privileges
- Set up SSH directory with correct permissions
- Copied authorized_keys for key-based authentication

### 2. Firewall Setup (ufw_setup.sh)
- Installed UFW
- Allowed OpenSSH traffic
- Enabled firewall on startup

### 3. Audit Logging (audit_setup.sh)
- Installed auditd
- Configured rules to monitor:
  - /etc/passwd (user changes)
  - /etc/sudoers (sudo changes)
  - /var/log (log changes)
- Rules made persistent across reboots

## How to Run
vagrant up
ssh -i <private_key> devopsuser@localhost

## Verification
sudo ufw status          # Check firewall
sudo auditctl -l         # Check audit rules
sudo systemctl status auditd   # Check audit service

