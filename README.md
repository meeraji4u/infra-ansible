# Infrastructure Ansible Playbooks

Ansible automation for hospital infrastructure deployment — PACS, monitoring, and server setup.

## Structure
## Usage

```bash
# 1. Edit inventory with your server details
nano inventory/hosts.ini

# 2. Deploy full stack
ansible-playbook site.yml -i inventory/hosts.ini

# 3. Deploy PACS only (with prompts)
ansible-playbook pacs-only.yml -i inventory/hosts.ini

# 4. Deploy monitoring only
ansible-playbook monitoring-only.yml -i inventory/hosts.ini
```

## Requirements
- Ansible 2.9+
- Target server: Ubuntu 20.04+ or Rocky Linux 9
- SSH access to target server

## Author
Balaji K. — DevOps Engineer
[GitHub](https://github.com/meeraji4u)
