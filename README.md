# Integrated IT Service Desk & Endpoint Management Infrastructure Lab

A production-mimicking local lab environment integrating a containerized microservice monitoring stack, an enterprise Unified Endpoint Management (UEM) system, and an automated Help Desk ecosystem deployed on a headless Ubuntu Server 24.04 LTS instance. This project demonstrates advanced Linux systems administration, relational database optimization, secure web server routing, container-to-host network isolation, and programmatic API telemetry ingestion across a segmented network infrastructure.

---

## 🌐 Architecture Overview

This project focuses on the strategic deployment, networking, and security configuration of critical IT administration tools running on an isolated network segment managed by a central pfSense security gateway, enforcing strict access controls between administrative zones, production systems, and the application layer.

```text
       [ Ingestion Layer: Web UI / Uptime Kuma Container / JSON API ]
                                     │
                                     ▼
                [ pfSense Gateway ] (VLAN Routing & DHCP)
                                     │
                                     ▼
               [ Corp-osTicket-Server ] (10.20.0.10: LAMP Stack)
                   ├── Apache2 (mod_rewrite Virtual Paths)
                   ├── PHP-FPM 8.3 (Application Logic Engine)
                   └── MySQL/MariaDB (Relational Schema Vault)
```

* **Ticketing & ITSM Platform:** osTicket running natively on Apache, PHP 8.3, and MySQL/MariaDB.
* **Unified Endpoint Management (UEM):** MeshCentral operating natively via Node.js runtime environments to manage background application lifecycles.
* **Proactive Monitoring Stack:** Uptime Kuma isolated within a Docker container wrapper, executing automated programmatic alert webhooks directly into the ticketing database core.

| Component | Network Zone / VLAN | IP Address | Primary Role / Service |
| :--- | :--- | :--- | :--- |
| **pfSense Gateway** | Core Firewall / Router | 10.20.0.1 | Inter-VLAN Routing & DHCP Management |
| **Corp-Admin-Workstation** | Management Zone | DHCP Assigned | Admin UI Configuration & Endpoint Testing |
| **Corp-osTicket-Server** | Server Isolated Zone | 10.20.0.10 | Headless Application Host (Apache, PHP, MySQL) |

---

## 🛠️ Implementation & Technical Milestones

### 1. Isolated Container-to-Host Routing
To maintain a secure footprint, Uptime Kuma was deployed inside an isolated Docker container. To achieve monitoring capabilities without exposing unnecessary host resources, network routing was established across the private Docker network bridge interface (`docker0`).
* **Gateway Mapping:** Configured endpoints to audit host services directly via the internal gateway IP (`172.17.0.1`).
* **Protocol Alignment:** Successfully diagnosed and decoupled protocol mismatches (debugging blank raw responses by routing plain text HTTP for osTicket on Port 80, and enforcing secure TLS/SSL handshakes for MeshCentral on Port 8080).

### 2. Automated Redundant Pipeline
To ensure data integrity and system recoverability for the ticketing database, a custom automated shell script was engineered to execute daily database dumps.
* **Mechanism:** Utilizing `mysqldump` piped directly into `gzip` compression to minimize storage footprints.
* **Scheduling:** Managed system tasks by anchoring the backup matrix inside a midnight `cron` retention loop.

### 3. Service Optimization & Security Validation
* Audited and managed background application lifecycles, identifying and tracking active Node.js processes bypassing traditional `systemd` limitations.
* Leveraged command-line diagnostics (`curl` networking flags and `ping` validation vectors) to map out end-to-end service paths before exposing monitoring dashboards.

### 4. Dynamic Data Ingestion & Custom Schemas
Configured custom data-capture forms mapping directly to high-priority Help Topics (such as *Network Outage / VLAN Connectivity*). The portal dynamically enforces the capture of critical troubleshooting telemetry from end-users, requiring specific technical metrics before ticket instantiation:
* **VLAN Tag / ID** (`vlan_id` string mapping)
* **Affected Subnet** (`subnet` string mapping)

### 5. Automated Keyword-Based Logic Engine
Built automated global intercept ticket filters to optimize ticket distribution. The filtering engine scans the body text strings of incoming general support queues for infrastructure-critical terms (`pfsense`, `firewall`, `blocked`). Upon a positive match, the engine overrides default routing to automatically:
* Escalate the ticket status to **High Priority**.
* Re-route the asset ownership to the **Network Engineering Department** without human intervention.

### 6. Secure Programmatic API Ingestion Pipeline
Provisioned an authenticated machine-to-machine telemetry pipeline utilizing custom cryptographic tokens restricted strictly by source IP address. 

Configured Apache’s URL rewrite engine (`mod_rewrite`) and virtual directory overrides (`AllowOverride All`) to enable virtual path parsing for automated backend components. This allows production monitoring nodes to autonomously generate rich JSON-payload alerts directly into the ticketing database core.

#### Sample Telemetry Payload:
```bash
curl -X POST \
  -H "X-API-Key: D10E8D****************************" \
  -H "Content-Type: application/json" \
  -d '{
    "alert": true,
    "autorespond": false,
    "source": "API",
    "name": "Automated Telemetry Probe",
    "email": "support@jboyles93.it.com",
    "subject": "CRITICAL ALERT: High Storage Utilization on Node-01",
    "message": "data: ICU capacity exceeded 92% on primary root volume partition /dev/sda1."
  }' \
  [http://10.20.0.10/osticket/api/tickets.json](http://10.20.0.10/osticket/api/tickets.json)
```

---

## 📊 Verification & Live Monitoring

The following implementation capture verifies successful real-time monitoring across the private bridge network. The CLI outputs validate active `HTTP 200 OK` handshakes, mapped perfectly to the live, green Uptime Kuma monitoring matrix:

![Infrastructure Verification Dashboard](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME/raw/main/Screenshot_20260520_060639.jpg)

---

## 🧰 Core Skills Demonstrated
* **Linux System Administration:** Ubuntu Server management, process lifecycle mapping, Cron orchestration, and shell scripting.
* **Network Defense & Security:** Bridge Networking (`docker0`), container network isolation, firewall routing policies, and TLS/SSL configurations.
* **Network Infrastructure:** Port-to-protocol mapping, routing verification, and inter-VLAN infrastructure mapping.
* **Information Technology Infrastructure:** Enterprise ticketing operations, API management, and ITSM/UEM stack integration.
