# Integrated IT Service Desk & Endpoint Management Infrastructure Lab

A production-mimicking local lab environment integrating a containerized microservice monitoring stack, an enterprise Unified Endpoint Management (UEM) platform, and an automated backup recovery pipeline. 

## 🌐 Architecture Overview

This project focuses on the strategic deployment, networking, and security configuration of critical IT administration tools running on an Ubuntu Server host environment.

* **Ticketing & ITSM Platform:** osTicket running on Apache, PHP, and MariaDB.
* **Unified Endpoint Management (UEM):** MeshCentral operating natively via Node.js runtime environments.
* **Proactive Monitoring Stack:** Uptime Kuma isolated within a Docker container wrapper.

---

## 🛠️ Implementation & Technical Milestones

### 1. Isolated Container-to-Host Routing
To maintain a secure footprint, Uptime Kuma was deployed inside an isolated Docker container. To achieve monitoring capabilities without exposing unnecessary host resources, network routing was established across the private Docker network bridge interface (`docker0`). 

* **Gateway Mapping:** Configured endpoints to audit host services directly via the internal gateway IP (`172.17.0.1`).
* **Protocol Alignment:** Successfully diagnosed and decoupled protocol mismatches (debugging blank raw responses by routing plain text HTTP for osTicket on Port 80, and enforcing secure TLS/SSL handshakes for MeshCentral on Port 8080).

### 2. Automated Redundancy Pipeline
To ensure data integrity and system recoverability for the ticketing database, a custom automated shell script was engineered to execute daily database dumps.

* **Mechanism:** Utilizing `mysqldump` piped directly into `gzip` compression to minimize storage footprints.
* **Scheduling:** Managed system tasks by anchoring the backup matrix inside a midnight `cron` retention loop.

### 3. Service Optimization & Security Validation
* Audited and managed background application lifecycles, identifying and tracking active Node.js processes bypassing traditional `systemd` limitations.
* Leveraged command-line diagnostics (`curl` networking flags and `ping` validation vectors) to map out end-to-end service paths before exposing monitoring dashboards.

---

## 📊 Verification & Live Monitoring

The following implementation capture verifies successful real-time monitoring across the private bridge network. The CLI outputs validate active `HTTP 200 OK` handshakes, mapped perfectly to the live, green Uptime Kuma monitoring matrix:

![Infrastructure Verification Dashboard](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME/raw/main/Screenshot_20260520_060639.jpg)

## 🧰 Core Skills Demonstrated
* Linux System Administration (Ubuntu Server, Process Management, Cron)
* Network Defense (Bridge Networking, Container Isolation, TLS/SSL Configurations)
* Network Infrastructure (Port-to-Protocol Mapping, Routing Verification)
* Information Technology Infrastructure (ITSM/UEM Stack Management)
