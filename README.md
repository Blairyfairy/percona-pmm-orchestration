# Percona Orchestration: PMM, ProxySQL, Docker, Watchtower & Kubernetes

A production-ready, fully automated repository to deploy and manage high-availability **Percona Server for MySQL**, **ProxySQL** (load balancing), and **Percona Monitoring and Management (PMM)** using **Ansible**, **Docker Compose** (with automated updates via **Watchtower**), and **Kubernetes** manifests.

## 🚀 Architecture Overview

This repository provides two deployment paths depending on your infrastructure topology:
1. **Container Orchestration (Docker Compose)**: Best for single-node setups, edge environments, or staging. Features integrated **Watchtower** for autonomous container image lifecycle updates and auto-restarting.
2. **Cloud-Native Topology (Kubernetes)**: Multi-pod deployment using Deployments, ConfigMaps, and Services for high-availability scaling.

### Core Stack Components
*   **Percona Server for MySQL**: High-performance, enterprise-grade, open-source MySQL drop-in replacement.
*   **ProxySQL**: High-performance, high-availability, protocol-aware proxy for MySQL with read/write splitting.
*   **Percona Monitoring and Management (PMM)**: Comprehensive observability dashboard for database performance, metrics, and deep-dive query analytics.
*   **Watchtower**: Automated container monitoring and update manager (keeps ProxySQL and Percona services up to date seamlessly).

---

## 📂 Repository Structure

```text
├── README.md
├── docker-compose/
│   ├── docker-compose.yml
│   └── proxysql.cnf
├── kubernetes/
│   ├── percona-db.yaml
│   ├── proxysql.yaml
│   ├── pmm-server.yaml
│   └── watchtower-cron.yaml
└── ansible/
    ├── site.yml
    ├── inventory.ini
    └── roles/
        ├── docker/
        │   └── tasks/main.yml
        ├── proxysql/
        │   ├── tasks/main.yml
        │   └── templates/proxysql.cnf.j2
        └── pmm-client/
            └── tasks/main.yml
```

---

## 🛠️ Configuration & Deployment Guide

### Option 1: Automation via Ansible
The Ansible playbooks provision Docker, deploy the containerized Percona/ProxySQL stack, and bootstrap the PMM-client monitoring agent directly to target servers.

1. **Update Inventory**: Open `ansible/inventory.ini` and set your target nodes.
2. **Execute Deployment**:
   ```bash
   cd ansible
   ansible-playbook -i inventory.ini site.yml
   ```

### Option 2: Standalone Docker Compose
For localized or direct node deployment:
```bash
cd docker-compose
docker-compose up -d
```
*Watchtower runs transparently in the background, polling for newer image tags and completing graceful runtime restarts automatically.*

### Option 3: Kubernetes Orchestration
Apply the cloud manifests to your active cluster context:
```bash
cd kubernetes
kubectl apply -f pmm-server.yaml
# Wait for PMM server to bootstrap, then execute remaining manifests
kubectl apply -f percona-db.yaml
  kubectl apply -f proxysql.yaml
kubectl apply -f watchtower-cron.yaml
```

---

## 📊 Accessing Dashboards & Interfaces

| Component | Default Port / Access | Purpose |
| :--- | :--- | :--- |
| **ProxySQL Frontend** | `3306` | Main database query routing traffic endpoint |
| **ProxySQL Admin Interface** | `6032` (User: `admin` / Pass: `admin`) | Live cluster routing, query cache, & host weight configuration |
| **Percona PMM Dashboard** | `8080` (User: `admin` / Pass: `admin`) | Complete database monitoring, telemetry, and QAN |

---

## 🔒 Security Best Practices
*   **Credential Rotation**: Replace all default `MYSQL_ROOT_PASSWORD`, `PROXYSQL_ADMIN_PASSWORD`, and PMM authorization tokens in the variables files before deploying to staging/production.
*   **Network Isolation**: Ensure port `6032` (ProxySQL Admin) and `9104` (MySQL exporter metrics) are tightly locked behind internal private subnets or secure VPC boundaries.
