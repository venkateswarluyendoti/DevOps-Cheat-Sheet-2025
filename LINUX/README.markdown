# Linux for DevOps Cheat Sheet (2025)

This repository provides a comprehensive **Linux for DevOps Cheat Sheet** tailored for fresher DevOps engineers in 2025. It covers essential Linux commands for file management, system administration, networking, and modern DevOps tools like **Docker**, **Kubernetes**, **Terraform**, **Ansible**, **Helm**, **CI/CD**, monitoring, and cloud CLIs. Based on the YouTube video *"Linux For DevOps In One Shot"* by TrainWithShubham (October 21, 2024), this cheat sheet includes additional commands (e.g., **whoami**, **uname**, **env**, **tar**, **netstat**, **helm**) to align with current DevOps job market needs.

> **Note**: Commands are highlighted in **bold** for emphasis. In Word/PDF formats, apply: Blue (RGB: 0,0,255) for headers, Navy (RGB: 0,0,128) for commands, Gray (RGB: 184,184,184) for table headers, Light Gray (RGB: 240,240,240) for alternating rows, Yellow (RGB: 255,255,224) for notes.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Cheat Sheet Structure](#cheat-sheet-structure)
- [Command Categories](#command-categories)
  - [Basic Commands and Navigation](#basic-commands-and-navigation)
  - [File & Directory Commands](#file--directory-commands)
  - [File Permissions](#file-permissions)
  - [Users & Groups Management](#users--groups-management)
  - [VI Editor Basics](#vi-editor-basics)
  - [Package Management](#package-management)
  - [Service Management (Systemd)](#service-management-systemd)
  - [Process Management](#process-management)
  - [Network Commands](#network-commands)
  - [Disk/Volume Management](#diskvolume-management)
  - [Text Processing](#text-processing)
  - [Shell Scripting](#shell-scripting)
  - [Cron Jobs](#cron-jobs)
  - [Git Version Control](#git-version-control)
  - [Containerization (Docker)](#containerization-docker)
  - [Kubernetes Basics](#kubernetes-basics)
  - [CI/CD (GitHub Actions Example)](#cicd-github-actions-example)
  - [Infrastructure as Code (Terraform)](#infrastructure-as-code-terraform)
  - [Infrastructure as Code (Ansible)](#infrastructure-as-code-ansible)
  - [Monitoring (Prometheus/Grafana Basics)](#monitoring-prometheusgrafana-basics)
  - [Security](#security)
  - [Cloud CLIs (AWS, Azure, GCP)](#cloud-clis-aws-azure-gcp)
- [Notes](#notes)
- [How to Use This Cheat Sheet](#how-to-use-this-cheat-sheet)

## Overview

This cheat sheet is designed for fresher DevOps engineers to master Linux commands and tools essential for 2025 job roles. It draws from the *"Linux For DevOps In One Shot"* video by TrainWithShubham and incorporates modern DevOps practices, including containerization (**Docker**, **Kubernetes**, **Helm**), infrastructure as code (**Terraform**, **Ansible**), CI/CD pipelines (**GitHub Actions**), monitoring (**Prometheus**, **Grafana**), and cloud management (**AWS**, **Azure**, **GCP**). For Debian-based systems, replace `yum`/`dnf` with `apt` (e.g., `apt install`).

## Prerequisites

- **Environment**: A Linux system (Ubuntu, RHEL, or similar) or a virtual machine (VirtualBox, Vagrant) or cloud sandbox (AWS/GCP free tier).
- **Tools**: Install `git`, `docker`, `kubectl`, `helm`, `terraform`, `ansible`, and cloud CLIs (`aws`, `az`, `gcloud`) for DevOps sections.
- **Practice**: Test commands in a non-production environment to avoid system damage.
- **Optional for Word/PDF**: Install `texlive-full`, `texlive-fonts-extra`, `latexmk`, and `pandoc` for LaTeX-to-Word conversion, or use Overleaf.

## Cheat Sheet Structure

The cheat sheet is organized into command categories, each presented in a table with:
- **Command**: The Linux or DevOps command/tool (in **bold**).
- **Description**: A brief explanation of its purpose.
- **Syntax/Example**: Example usage and expected output.

## Command Categories

### Basic Commands and Navigation

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **pwd** | Print working directory | `pwd` → /home/user |
| **ls** | List files/directories | `ls -la` → All files with details |
| **cd** | Change directory | `cd /path` or `cd ~` (home) |
| **echo** | Display text/variables | `echo "Hello"` → Hello |
| **man** | View command manual | `man ls` |
| **history** | Show command history | `history` |
| **whoami** | Display current user | `whoami` → user |
| **uname** | System information | `uname -a` → Kernel/OS details |
| **env** | Show environment variables | `env` or `env \| grep PATH` |

### File & Directory Commands

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **mkdir** | Create directory | `mkdir newdir` |
| **rmdir** | Remove empty directory | `rmdir olddir` |
| **touch** | Create empty file | `touch file.txt` |
| **cp** | Copy files/directories | `cp file.txt /backup/` |
| **mv** | Move/rename files | `mv old.txt new.txt` |
| **rm** | Remove files/directories | `rm -rf dir/` *(caution: force remove)* |
| **cat** | Display file content | `cat file.txt` |
| **head** | First lines of file | `head -n 5 file.txt` |
| **tail** | Last lines of file | `tail -f log.txt` (real-time) |
| **rsync** | Sync files/directories | `rsync -av /src /dest` |
| **tar** | Archive files | `tar -cvf archive.tar /dir` or `tar -xvf archive.tar` (extract) |
| **gzip** | Compress file | `gzip file.txt` → file.txt.gz |
| **gunzip** | Decompress file | `gunzip file.txt.gz` |

### File Permissions

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **chmod** | Change permissions | `chmod 755 script.sh` |
| **chown** | Change owner/group | `chown user:group file.txt` |
| **ls -l** | View permissions | `ls -l` → Shows rwxr-xr-x |

### Users & Groups Management

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **useradd** | Add user | `useradd -m newuser` |
| **passwd** | Set password | `passwd newuser` |
| **userdel** | Delete user | `userdel -r newuser` |
| **groupadd** | Add group | `groupadd devops` |
| **usermod** | Modify user | `usermod -aG devops user` |
| **id** | Show user/group IDs | `id user` |
| **su** | Switch user | `su - user` |
| **sudo** | Run as superuser | `sudo apt update` |

### VI Editor Basics

| **Command/Mode** | Description | Syntax/Example |
|------------------|-------------|---------------|
| **vi file.txt** | Open/create file | `i` (insert), `Esc`, `:w` (save), `:q` (quit), `:wq` (save & quit) |
| **/search** | Search in file | `/pattern` (forward search) |

### Package Management

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **yum install** | Install package (RHEL) | `yum install nginx` |
| **apt install** | Install package (Ubuntu) | `apt install nginx` |
| **yum update** | Update packages (RHEL) | `yum update` |
| **apt update** | Update package lists (Ubuntu) | `apt update && apt upgrade` |
| **yum remove** | Remove package (RHEL) | `yum remove nginx` |
| **apt remove** | Remove package (Ubuntu) | `apt remove nginx` |

### Service Management (Systemd)

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **systemctl start** | Start service | `systemctl start nginx` |
| **systemctl stop** | Stop service | `systemctl stop nginx` |
| **systemctl status** | Check status | `systemctl status nginx` |
| **systemctl enable** | Enable on boot | `systemctl enable nginx` |
| **systemctl restart** | Restart service | `systemctl restart nginx` |
| **journalctl** | View system logs | `journalctl -u nginx` |

### Process Management

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **ps** | List processes | `ps aux` |
| **top** | Interactive viewer | `top` (q to quit) |
| **htop** | Enhanced viewer | `htop` (install if needed) |
| **kill** | Terminate process | `kill -9 PID` |
| **pkill** | Kill by name | `pkill nginx` |

### Network Commands

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **ip addr** | Show interfaces | `ip addr show` |
| **ping** | Test connectivity | `ping google.com` |
| **ss** | Network stats | `ss -tuln` |
| **netstat** | Network connections (legacy) | `netstat -tuln` (install if needed) |
| **curl** | Transfer data | `curl https://example.com` |
| **wget** | Download file | `wget https://file.url` |
| **ssh** | Secure login | `ssh user@host` |
| **scp** | Secure copy | `scp file user@host:/path` |
| **nslookup** | Query DNS | `nslookup example.com` |
| **dig** | Detailed DNS lookup | `dig example.com` |
| **traceroute** | Trace network path | `traceroute google.com` |

### Disk/Volume Management

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **df -h** | Disk usage | `df -h` |
| **du -sh** | Directory size | `du -sh /dir` |
| **fdisk -l** | List disks | `fdisk -l` (sudo) |
| **pvcreate** | Create physical volume (LVM) | `pvcreate /dev/sdb` |
| **vgcreate** | Create volume group | `vgcreate vg1 /dev/sdb` |
| **lvcreate** | Create logical volume | `lvcreate -L 10G -n lv1 vg1` |
| **mkfs** | Format filesystem | `mkfs.ext4 /dev/vg1/lv1` |
| **mount** | Mount filesystem | `mount /dev/vg1/lv1 /mnt` |

### Text Processing

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **grep** | Search patterns | `grep -i "error" log.txt` (case-insensitive) |
| **find** | Search files | `find /dir -name "*.txt"` |
| **awk** | Process patterns | `awk '{print $1}' file.txt` |
| **sed** | Edit streams | `sed 's/old/new/g' file.txt` |

### Shell Scripting

| **Concept** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **Shebang** | Script header | `#!/bin/bash` |
| **chmod +x** | Make executable | `chmod +x script.sh` |
| Run script | Execute | `./script.sh` |
| Variables | Declare/use | `VAR="value"; echo $VAR` |
| Conditionals | If statements | `if [ condition ]; then echo "True"; fi` |

### Cron Jobs

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **crontab -e** | Edit crontab | Opens editor |
| **crontab -l** | List jobs | Shows jobs |
| Schedule | Min Hour Day Month Week Cmd | `* * * * * /script.sh` (every minute) |

### Git Version Control

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **git init** | Initialize repo | `git init` |
| **git clone** | Clone repo | `git clone https://repo.url` |
| **git add** | Stage changes | `git add file` or `git add .` |
| **git commit** | Commit | `git commit -m "Message"` |
| **git push** | Push to remote | `git push origin main` |
| **git pull** | Pull updates | `git pull` |
| **git status** | Check repo status | `git status` |

### Containerization (Docker)

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **docker pull** | Pull image | `docker pull nginx` |
| **docker run** | Run container | `docker run -d -p 80:80 nginx` |
| **docker ps** | List running containers | `docker ps -a` (all containers) |
| **docker stop** | Stop container | `docker stop container_id` |
| **docker rm** | Remove container | `docker rm container_id` |
| **docker images** | List images | `docker images` |
| **docker build** | Build image | `docker build -t myapp .` |
| **docker-compose up** | Run multi-container app | `docker-compose up -d` |

### Kubernetes Basics

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **kubectl get pods** | List pods | `kubectl get pods -n namespace` |
| **kubectl apply** | Apply configuration | `kubectl apply -f deployment.yaml` |
| **kubectl describe** | View resource details | `kubectl describe pod pod-name` |
| **kubectl logs** | View pod logs | `kubectl logs pod-name` |
| **kubectl exec** | Run command in pod | `kubectl exec -it pod-name -- bash` |
| **helm install** | Install chart | `helm install my-release chart-name` |
| **helm list** | List releases | `helm list` |

### CI/CD (GitHub Actions Example)

| **Concept** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **Workflow File** | Define pipeline | `.github/workflows/ci.yml` |
| **actions/checkout** | Checkout code | `uses: actions/checkout@v3` (in YAML) |
| **Run Job** | Execute job | `run: npm test` (in YAML) |

### Infrastructure as Code (Terraform)

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **terraform init** | Initialize project | `terraform init` |
| **terraform plan** | Preview changes | `terraform plan` |
| **terraform apply** | Apply changes | `terraform apply` |
| **terraform destroy** | Remove infrastructure | `terraform destroy` |

### Infrastructure as Code (Ansible)

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **ansible --version** | Check Ansible version | `ansible --version` |
| **ansible-playbook** | Run playbook | `ansible-playbook playbook.yml` |
| **ansible-inventory** | Show inventory | `ansible-inventory --list` |

### Monitoring (Prometheus/Grafana Basics)

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **Prometheus Service** | Start Prometheus | `prometheus --config.file=prometheus.yml` |
| **curl** | Query Prometheus metrics | `curl http://localhost:9090/api/v1/query?query=up` |
| **Grafana Login** | Access dashboard | Browser: `http://localhost:3000` (admin/admin) |

### Security

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **ufw allow** | Allow traffic | `ufw allow 80` (allow HTTP) |
| **ufw status** | Check firewall status | `ufw status` |
| **fail2ban-client** | Manage fail2ban | `fail2ban-client status sshd` |
| **openssl** | Generate/view certificates | `openssl req -x509 -newkey rsa:2048 -nodes -out cert.pem` |

### Cloud CLIs (AWS, Azure, GCP)

| **Command** | Description | Syntax/Example |
|-------------|-------------|---------------|
| **aws configure** | Setup AWS CLI | `aws configure` |
| **aws ec2 describe-instances** | List EC2 instances | `aws ec2 describe-instances` |
| **az login** | Login to Azure CLI | `az login` |
| **az vm list** | List Azure VMs | `az vm list` |
| **gcloud auth login** | Login to GCP CLI | `gcloud auth login` |
| **gcloud compute instances list** | List GCP instances | `gcloud compute instances list` |

## Notes

- **Practice Safely**: Use virtual machines (VirtualBox, Vagrant) or cloud sandboxes (AWS/GCP free tiers) to test commands.
- **Learning Tips**: Combine with labs (KodeKloud, Linux Academy) and projects (e.g., deploy a web app with **Docker** and **AWS**).
- **Job Market**: 2025 employers value proficiency in **Docker**, **Kubernetes**, **Terraform**, **Ansible**, **Helm**, and **CI/CD**. Build a GitHub portfolio to showcase skills.
- **Resources**: Refer to TrainWithShubham notes, freeCodeCamp, and official documentation for **Docker**, **Kubernetes**, **Ansible**, and **Helm**.

