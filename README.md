# Rocky Linux Home Lab

A hands-on Linux systems administration lab built on Rocky Linux — a binary-compatible rebuild of Red Hat Enterprise Linux (RHEL) — simulating enterprise infrastructure used across DoD agencies and government contractors.

---

## 🖥️ Lab Environment

- **OS:** Rocky Linux 9 (RHEL-compatible)
- **Platform:** VirtualBox
- **Purpose:** Simulate enterprise RHEL environments used in DoD and government contractor settings

---

## ✅ Completed Configurations

### Security Hardening
- Configured SELinux in enforcing mode
- Managed firewalld rules for service access control
- Implemented SSH hardening including key-based authentication and port restrictions
- Applied auditd logging for security event monitoring

### System Administration
- Managed system services and daemons using systemctl and systemd
- Administered software packages with dnf and rpm
- Configured cron jobs for scheduled task automation
- Monitored system health and logs using journalctl

### User & Access Management
- Created and managed user accounts and groups
- Configured sudo access and permissions
- Applied file and directory permission controls

### Bash Scripting & Automation
- Wrote Bash scripts to automate user account management
- Built log parsing scripts for system health reporting
- Automated file permission audits

---

## 🔨 In Progress

- DoD STIG hardening configurations
- OpenSCAP security compliance scanning
- Ansible automation for configuration management
- Advanced SELinux policy configuration

---

## 🎯 Lab Goals

- Achieve full RHCSA exam readiness
- Implement DoD STIG compliance configurations
- Build Ansible playbooks for automated system hardening
- Document all configurations for portfolio reference

---

## 📁 Repository Structure
rocky-linux-homelab/
├── bash-scripts/        # Automation and admin scripts
├── configs/             # System configuration files
├── hardening/           # Security hardening documentation
└── docs/                # Lab notes and procedures

---

## 🔗 Related

- [CompTIA Security+ SY0-701](https://www.comptia.org/certifications/security)
- [Rocky Linux Official Site](https://rockylinux.org)
- [DoD STIG Library](https://public.cyber.mil/stigs/)
