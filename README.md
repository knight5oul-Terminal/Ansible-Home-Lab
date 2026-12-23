# Ansible Home Lab | Infrastructure Automation

## About This Project

Welcome to my Ansible Home Lab!

This repository is where I document my journey into Ansible, infrastructure automation and configuration management.

I've been working in systems and networking for approximately a year, and during that time I've developed a strong interest in infrastructure engineering and DevOps. Most of my technical knowledge comes from independent learning, hands-on experimentation, certification pathways, technical documentation and YouTube.

Over the past year, I've also had the opportunity to deploy and manage technologies such as **Zabbix and Grafana**, which encouraged me to explore infrastructure automation more seriously.

I realised that Ansible was one of the areas where I needed to improve, so instead of just watching tutorials, I decided to build my own lab, get my hands dirty and learn by doing.

The goal is simple: understand how Ansible works, experiment with different modules and playbooks, troubleshoot problems and gradually build something more advanced.

This repository will evolve as I learn and implement new things. I'll be documenting the process along the way, including the mistakes and challenges.

## Lab Architecture

I started this project by building two Oracle virtual machines, one acting as the Ansible controller and the other as a managed target.

The controller is responsible for running Ansible and communicating with the target machine through SSH.

| Machine | Role | Purpose |
| :--- | :--- | :--- |
| Controller | Ansible Control Node | Runs Ansible and manages the infrastructure |
| Target | Managed Node | Receives and executes Ansible tasks |

I configured SSH authentication, created my inventory file and started developing simple playbooks to understand how everything fits together.

## Technologies & Tools

**Ansible** for infrastructure automation and configuration management.

**Linux** for server administration and system management.

**YAML** for writing playbooks and configuration files.

**SSH** for secure communication between machines.

**Git and GitHub** for version control, documenting changes and managing the project.

## Repository Structure

```text
ansible/
├── inventory
├── .gitignore
└── playbooks/
    ├── apache_deployment.yml
    ├── create_user.yml
    ├── disk_info.yml
    ├── firewall_setup.yml
    ├── ping.yml
    └── system_info.yml
```

Private SSH keys and credentials are excluded from version control.

## Current Playbooks

| Playbook | Description |
| :--- | :--- |
| apache_deployment.yml | Automates Apache web server deployment. |
| create_user.yml | Handles user creation and management. |
| disk_info.yml | Collects disk and storage information. |
| firewall_setup.yml | Automates firewall configuration. |
| ping.yml | Tests connectivity between the controller and managed hosts. |
| system_info.yml | Collects system information from managed machines. |

These are some of my first steps towards understanding Ansible fundamentals, YAML syntax, modules, Fully Qualified Collection Names (FQCNs), inventories and remote execution.

## What I Want to Learn Next

This lab is a continuous learning project, and there is plenty more I want to explore.

Some of the things I have planned include:

- [ ] Expand my collection of Ansible playbooks.
- [ ] Learn how to structure and implement Ansible roles.
- [ ] Improve inventory management and variable organization.
- [ ] Implement Ansible Vault for handling sensitive information.
- [ ] Automate Zabbix deployment and configuration.
- [ ] Explore Docker and container management.
- [ ] Introduce Ansible Lint and YAML validation.
- [ ] Explore GitHub Actions and CI/CD workflows.
- [ ] Build more complex infrastructure automation scenarios.

## Follow My Learning Journey

Besides documenting my work here on GitHub, I also share some of my technical adventures, installations, troubleshooting experiences and learning projects on YouTube.

I've created a dedicated playlist where I document my Ansible journey from scratch. If you're also learning Ansible, feel free to follow along!

**[Ansible From Scratch | My YouTube Playlist](https://youtube.com/playlist?list=PLcSGjTZvZfkk&si=19y5moAxH4aOv2g4)**

## A Little About Me

I'm a Systems and Networking Technician with approximately one year of professional experience, currently working towards developing my skills and moving into Infrastructure Engineering and DevOps.

I'm a big believer in self-learning and hands-on experience. Most of the technologies I've learned so far have been through independent research, experimentation, technical documentation and plenty of troubleshooting.

I enjoy understanding how things work behind the scenes, building services from scratch and figuring out problems along the way.

This repository is another step in that journey.

**GitHub:** [@knight5oul-Terminal](https://github.com/knight5oul-Terminal)

---

*This project is actively evolving as I learn, experiment and improve my infrastructure automation skills. Thanks for stopping by!*
