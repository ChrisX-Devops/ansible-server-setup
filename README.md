# 🔒 Ansible Server Hardening

Automated Linux server hardening with Ansible - security, packages, and user management.

## 🛡️ What It Does

- **common**: Installs nginx, git, curl, vim, htop, ufw, fail2ban
- **security**: Configures firewall, hardens SSH
- **users**: Creates admin user with sudo access

## 🚀 Quick Start

```bash
sudo apt install ansible -y
ansible-playbook playbooks/site.yml
```

## 🔒 Security Features

- UFW firewall (deny by default)
- SSH hardening (no root, no passwords)
- fail2ban brute force protection
- Admin user with passwordless sudo
