# Ansible VPS Bootstrap

> A simple yet comprehensive Ansible playbook for automating VPS server setup, security hardening, and initial configuration.

## Overview

This project demonstrates fundamental DevOps automation using Ansible to bootstrap a Virtual Private Server (VPS). The playbook handles essential server setup tasks including package management, user creation, SSH hardening, and firewall configuration—making it perfect for both learning and production use.

## Features

- **System Updates**: Automated package updates and upgrades
- **Essential Tools**: Installation of development and monitoring tools (git, curl, htop, ufw)
- **User Management**: Automated creation of a dedicated DevOps user
- **SSH Hardening**: Secure SSH configuration following best practices
- **Firewall Setup**: UFW firewall with default-deny policy and only necessary ports open

## Prerequisites

Before running this playbook, ensure you have:

- Ansible installed on your local workstation
- SSH access to your target VPS
- Root or sudo privileges on the VPS
- Basic familiarity with command-line operations

## Quick Start

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ansible-vps-bootstrap
   ```

2. **Configure your inventory**
   
   Edit `inventory.ini` to match your VPS details:
   ```ini
   [vps]
   your-server-ip ansible_user=root
   ```

3. **Set up your secrets**
   
   Create or edit the vault file with your sensitive data:
   ```bash
   ansible-vault edit group_vars/vps/vault.yml
   ```

4. **Run the playbook**
   ```bash
   ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
   ```

5. **Verify the setup**
   
   After successful execution, your VPS will be:
   - Fully updated with the latest packages
   - Configured with a new DevOps user
   - Secured with hardened SSH settings
   - Protected by an active UFW firewall

## Project Structure

```
ansible-vps-bootstrap/
├── inventory.ini              # Host definitions and connection details
├── playbook.yml               # Main Ansible playbook
├── group_vars/
│   └── vps/
│       ├── main.yml          # Public variables and configuration
│       └── vault.yml         # Encrypted secrets (passwords, keys)
└── README.md                 # This file
```

## Configuration

### Variables

Non-sensitive configuration variables are stored in `group_vars/vps/main.yml`. You can customize:
- User names and groups
- SSH port and settings
- Firewall rules and allowed ports
- Package lists

### Secrets

All sensitive data (passwords, SSH keys, API tokens) must be stored in the encrypted `group_vars/vps/vault.yml` file using Ansible Vault.

## Security Best Practices

This playbook follows DevOps security best practices:

- ✅ **Secret Management**: All passwords and sensitive data encrypted with Ansible Vault
- ✅ **SSH Hardening**: Disable root login, enforce key-based authentication
- ✅ **Firewall First**: SSH access is always allowed before enabling the firewall
- ✅ **Idempotency**: Safe to run multiple times without unintended side effects
- ✅ **Principle of Least Privilege**: Minimal open ports, restricted access
- ✅ **Separation of Concerns**: Variables separated from sensitive data

## Troubleshooting

**Connection refused**: Ensure your VPS IP is correct in `inventory.ini` and SSH is accessible.

**Authentication failure**: Verify you have proper SSH credentials and permissions.

**Vault password error**: Make sure you're using the correct vault password when prompted.

**Firewall locked out**: The playbook ensures SSH remains open before enabling UFW to prevent lockout.

## Contributing

Contributions are welcome! Feel free to:
- Report bugs or issues
- Suggest improvements or new features
- Submit pull requests

## License

This project is provided as-is for educational and personal use.

## Author

**Fabien Andrianambinintsoa**

This project was created as a personal DevOps learning initiative to explore infrastructure automation, configuration management, and security best practices.

---

*Built with ❤️ for the DevOps community*