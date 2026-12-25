# Roboshop-Ansible-V1

Automated provisioning and configuration management for the **RoboShop** microservices e-commerce application on AWS using **Ansible** (V1).

## Overview

This repository provides a V1 Ansible setup for the 10-component RoboShop stack—covering AWS EC2/Route 53 provisioning and individual playbooks for databases, message broker, backend APIs, and the Nginx frontend. Each service is configured using standalone playbooks, systemd unit files, repository definitions, and a static inventory file.

## Repository Structure

```text
Roboshop-Ansible-V1/
├── group_vars/
├── ansible.cfg
├── inventory.ini
├── aws-server-provisioning.yaml
├── ansible-mongodb.yaml
├── ansible-redis.yaml
├── ansible-mysql.yaml
├── ansible-rabbitmq.yaml
├── ansible-catalogue.yaml
├── ansible-user.yaml
├── ansible-cart.yaml
├── ansible-shipping.yaml
├── ansible-payment.yaml
├── ansible-frontend.yaml
├── mongo.repo
├── rabbitmq.repo
├── catalogue.service
├── user.service
├── cart.service
├── shipping.service
├── payment.service
└── roboshop.conf
```

## File Breakdown

| Category | Files | Purpose |
| :--- | :--- | :--- |
| **Configuration & Variables** | `ansible.cfg`, `inventory.ini`, `group_vars/` | Ansible defaults, target host inventory, and shared variables (such as SSH user and key path) |
| **AWS Provisioning** | `aws-server-provisioning.yaml` | Provisions AWS EC2 instances and Route 53 DNS records for the RoboShop stack |
| **YUM/DNF Repositories** | `mongo.repo`, `rabbitmq.repo` | Package repository definitions for MongoDB and RabbitMQ |
| **Systemd Service Units** | `catalogue.service`, `user.service`, `cart.service`, `shipping.service`, `payment.service` | Service definitions for running backend microservices via `systemctl` |
| **Frontend Proxy Config** | `roboshop.conf` | Nginx reverse proxy configuration routing requests to backend services |
| **Database & Broker Playbooks** | `ansible-mongodb.yaml`, `ansible-redis.yaml`, `ansible-mysql.yaml`, `ansible-rabbitmq.yaml` | Installs and configures stateful components |
| **Backend & Frontend Playbooks** | `ansible-catalogue.yaml`, `ansible-user.yaml`, `ansible-cart.yaml`, `ansible-shipping.yaml`, `ansible-payment.yaml`, `ansible-frontend.yaml` | Deploys and configures application microservices and the web frontend |

## Prerequisites

- **Ansible** installed on the control node
- **AWS CLI / boto3** (configured with appropriate IAM permissions) for running `aws-server-provisioning.yaml`
- An existing **EC2 key pair** (`.pem` file) with SSH access to the provisioned instances
- **Route 53 hosted zone** configured for your domain (e.g., `anilkumarpatnana.online`)

## Setup & Usage

### 1. Clone the repository

```bash
git clone [https://github.com/anilkumarpatnana/Roboshop-Ansible-V1.git](https://github.com/anilkumarpatnana/Roboshop-Ansible-V1.git)
cd Roboshop-Ansible-V1
```

### 2. Provision AWS infrastructure

Run the provisioning playbook to create the EC2 instances and Route 53 records:

```bash
ansible-playbook aws-server-provisioning.yaml
```

*(Update `inventory.ini` and `group_vars/` with the provisioned IPs/DNS names and your SSH key path before configuring the servers.)*

### 3. Configure the RoboShop services

Run the playbooks in order—starting with databases and the message broker, then backend APIs, and finally the frontend:

```bash
# Databases & Message Broker
ansible-playbook -i inventory.ini ansible-mongodb.yaml
ansible-playbook -i inventory.ini ansible-redis.yaml
ansible-playbook -i inventory.ini ansible-mysql.yaml
ansible-playbook -i inventory.ini ansible-rabbitmq.yaml

# Backend Microservices
ansible-playbook -i inventory.ini ansible-catalogue.yaml
ansible-playbook -i inventory.ini ansible-user.yaml
ansible-playbook -i inventory.ini ansible-cart.yaml
ansible-playbook -i inventory.ini ansible-shipping.yaml
ansible-playbook -i inventory.ini ansible-payment.yaml

# Frontend (Nginx)
ansible-playbook -i inventory.ini ansible-frontend.yaml
```

## Verification

- Check connectivity to all hosts in the inventory:

```bash
ansible all -i inventory.ini -m ping
```

- Access the deployed RoboShop web UI in your browser using the frontend EC2 public IP or configured Route 53 domain name.
