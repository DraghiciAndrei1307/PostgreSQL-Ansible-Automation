# :wrench: PostgreSQL-Ansible-Automation :wrench:

## Short Description

This is an automation framework focused on **PostgreSQL** administration tasks on **RHEL / Rocky Linux**. It uses **Ansible** for provisioning, storage management, backup, and recovery, and extends functionality with custom **Python** scripts and API integrations (complemented by `PostgreSQL-Python-Automation`).

> **Status:** Active prototype — undergoing documentation review, CI setup, and refactoring as part of my Master's dissertation.

## Architecture Overview

![API Logic When Provisioning a New VM](./docs/API_Logic_When_Provisioning_New_VM.png)

## What the project does

- **Provisioning & Storage:** Installs PostgreSQL and automates VM/storage setup (logical volumes)
- **Backup & Recovery:** Configures full/incremental backups with retention using **pgBackRest**, including restore and **PITR** workflows
- **Scheduling:** Automates recurring backup jobs via `cron`
- **Documentation & Diagrams:** Includes operational guides, troubleshooting notes, and architecture diagrams (`docs/`)
- **Replication & API Integration:** In progress — see [docs/ROADMAP.md](./docs/ROADMAP.md)

## 📁 Project structure

- `ansible/` – inventory, playbooks, and configurations
- `scripts/` – custom Python scripts and packages
- `docs/` – detailed documentation, diagrams, troubleshooting, and roadmap
- `README.md` – project overview
- `ansible.cfg` – Ansible configuration

👉 For full documentation, see [docs/index.md](./docs/index.md)

## 🗺️ Roadmap & Next Steps

- See the detailed roadmap in [docs/ROADMAP.md](./docs/ROADMAP.md)
- Planned repository improvements (CI linting, docs audit, `LICENSE`, `CONTRIBUTING.md`) are tracked in the [Issues](../../issues) tab.
