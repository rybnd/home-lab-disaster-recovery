# Home Lab Disaster Recovery Automation


**Live interview demo:** [Open the visual walkthrough](https://rybnd.github.io/home-lab-disaster-recovery/)

> The page shows labeled sample scenario values. It does not connect to live infrastructure or claim measured production results.


Automate backup, restore, and failover simulation for a simple home lab (web, DB, file server) using Ansible and Bash.

## Features
- Automated backup and restore of configs/data for all services
- Simulated hardware/service failure and recovery tests
- Modular playbooks for each step

## Visual simulator

Open [demo/index.html](demo/index.html) for an interactive walkthrough of service status, a sample backup set, backup age, and recovery objective.

The page is **illustrative only**: it does not connect to servers or execute Ansible, and its numbers are scenario inputs rather than measured results. For an operational interview demo, run the playbooks against disposable VMs and replace the sample values with observed output.

## Usage
1. Adjust `ansible/hosts` with your VM/server IPs and SSH setup.
2. Run backup: `ansible-playbook -i ansible/hosts ansible/backup.yml`
3. Simulate failure: `ansible-playbook -i ansible/hosts ansible/failover_test.yml`
4. Restore: `ansible-playbook -i ansible/hosts ansible/restore.yml`
5. See `docs/recovery_instructions.md` for more.

## Requirements
- Ansible
- Bash
- VMs (VirtualBox/VMware) or physical servers with SSH access


## Hosted recovery scenario

Use **Simulate outage** to mark the database offline, then **Simulate restore** to return it to healthy status. The displayed 11-minute snapshot age and 2-minute-40-second recovery target are scenario inputs, not measured recovery results. No server or VM is changed by the browser demo.
