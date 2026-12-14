# aNewHope

> *"Help me, Ubuntu-Bash Scripts. You're my only hope."*

> [!NOTE]
> **Historical Archive (2019–2023):** This repository is a personal collection of Bash automation scripts written before AI coding assistants were commonplace. Many scripts target older OS releases and toolchains (Ubuntu 18.04, CentOS 7, `docker-compose` v1, Node 16, `create-react-app`) and are preserved here as a reference archive rather than production-ready tooling.

## Overview

Originally created to automate repetitive Linux server provisioning, networking, and local dev environment setup tasks across Ubuntu, CentOS, DigitalOcean, and macOS.

## Contents

### App & Environment Setup (2023)

| Script | Target | Description |
| --- | --- | --- |
| `install_docker.sh` | macOS (Homebrew) | Installs Homebrew (if missing), Docker, and Docker Compose, then launches Docker. |
| `pg_node_react.sh` | macOS (Homebrew) | Scaffolds a local PostgreSQL + Express + React starter project. |
| `dndkit.sh` | Ubuntu | Scaffolds a React demo app wired up with `@dnd-kit/core` and `@dnd-kit/sortable`. |
| `reverse_proxy_jupyter.sh` | Ubuntu / Docker | Sets up a Dockerized Jupyter Notebook behind an Nginx SSL reverse proxy. |
| `selkies_matlab.sh` | Linux / Docker | Runs a Selkies GStreamer container and measures stream FPS via MATLAB. |

### Server Provisioning & Sysadmin (`archived/`, 2019–2022)

| Script | Target | Description |
| --- | --- | --- |
| `archived/i_docker.sh` | Ubuntu 18.04 | Installs Docker CE via apt repository. |
| `archived/i_dockercompose.sh` | Linux | Installs standalone `docker-compose`. |
| `archived/i_docker_centos.sh` | CentOS 7 (via SSH) | Remotely installs and enables Docker on a target host. |
| `archived/add_docker_sudo.sh` | Linux | Adds the current user to the `docker` group. |
| `archived/i_go.sh` | Linux | Downloads and configures Go (`GOPATH` and `PATH`). |
| `archived/i_nvm.sh` | Linux | Installs `nvm` (Node Version Manager). |
| `archived/newuser.sh` | Ubuntu | Creates a sudo-enabled user with `.ssh/authorized_keys`. |
| `archived/add_user_centos.sh` | CentOS 7 (via SSH) | Remotely creates a `wheel` user and copies SSH keys. |
| `archived/change_hostname.sh` | Ubuntu (`cloud-init`) | Sets hostname and updates `/etc/cloud/cloud.cfg` to preserve it across reboots. |
| `archived/staticIP_netplan.sh` | Ubuntu 18.04 | Configures a static IP via Netplan using the active gateway/interface. |
| `archived/iptable_ssh_only.sh` | Linux | Locks down `iptables` rules to allow SSH-only traffic. |
| `archived/firewall_centos.sh` | CentOS 7 (via SSH) | Remotely installs `firewalld` and opens specified services. |
| `archived/setup_apache_centos.sh` | CentOS 7 (via SSH) | Remotely installs Apache (`httpd`) and creates virtual host configs. |
| `archived/CA_apache.sh` | CentOS 7 (via SSH) | Remotely configures SSL certificates for Apache via Certbot. |
| `archived/git_server.sh` | Ubuntu | Launches a local Git web interface using `git instaweb`. |
| `archived/digital_ocean_scripts/create_alias.sh` | DigitalOcean CLI | Creates an `A` DNS record via `doctl`. |

## Usage Warning

Review any script carefully before running it on a modern system—several scripts modify firewall rules, network configs, or reboot the machine, and many depend on deprecated packages or repositories.
