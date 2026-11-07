# Multi-Blueprint Architecture Console, Axion VM LLD & Engineering Activity Changelog - Design Document

**Date:** 2026-11-07  
**Author:** Antigravity (Pair Programming with Mihir Maurya)  
**Status:** In Review / Ready for Approval  
**Target File:** `D:\DEV_OPS\Portfholio\index.html` (Serves `https://mihirmaurya-dev.github.io/`)

---

## 1. Intent and Why

Mihir Maurya wants to expand the architecture depth and demonstrate current engineering momentum on his portfolio website:
1. **Multi-Blueprint Architecture Console:** Elevate the single topology diagram into an interactive multi-tab architecture console featuring 4 distinct enterprise systems:
   - **Blueprint 1:** Azure CAF Zero-Trust Hub-and-Spoke Topology & 4-Stage CI/CD Security Gate.
   - **Blueprint 2:** Axion Monolithic 3-Tier Infrastructure & Full Low Level Design (LLD) for VM Creation (from `https://github.com/devopsinsiders/axion-monolithic-infra.git`).
   - **Blueprint 3:** Axion Telemetry Query Service & Containerized Deployment Lifecycle (from `https://github.com/devopsinsiders/axion-telemetry-query-service.git`).
   - **Blueprint 4:** Monorepo Dynamic Matrix CI/CD & FinOps Cost Gating Engine (`Master_PipeLine`).
2. **Comprehensive Low Level Design (LLD) for VM Creation & Axion Deployment:** Provide a dedicated architectural breakdown detailing all required Azure resources, dependency chains, IP addressing, compute specs, and application runtime prerequisites for deploying the Axion telemetry system on Ubuntu 24.04 LTS VMs.
3. **What I'm Doing: Yesterday & Today Live Changelog:** Add a dedicated terminal-style activity feed that surfaces his real, verified work over the past 48 hours (Azure Service Endpoints lab, Azure DevOps pipeline runs 27–35, Axion infrastructure LLD, and portfolio engineering console).

---

## 2. Goals, Non-Goals, and Anti-Goals

### Goals
- **Tabbed Interactive Architecture Console:** Implement a responsive tab switcher inside `#architecture` allowing instantaneous switching between all 4 architecture blueprints.
- **Detailed Low Level Design (LLD) for VM Creation:**
  - Map exact dependency order:
    1. Resource Group (`rg-dev-001`, `eastus`)
    2. Virtual Network (`vnet-dev-001`, `10.0.0.0/16`)
    3. Subnet Slicing (`Frontend-Subnet 10.0.1.0/24`, `Backend-Subnet 10.0.2.0/24`, `Database-Subnet 10.0.3.0/24`)
    4. Static Public IPs (`pip-axion-ui`, `pip-telemetry-query`, `pip-ingestion`, `pip-database`)
    5. Network Interface Cards with Dynamic Private + Static Public IP binding
    6. Linux Virtual Machines (`Standard_B1s`, Canonical `ubuntu-24_04-lts`, `Standard_LRS` OS disk)
  - Detail application deployment prerequisites for Axion:
    - Python 3.12, FastAPI, Uvicorn binding to `0.0.0.0:8000`
    - Docker container image `devopsinsiders/axion-telemetry-query-service:latest`
    - TimescaleDB (PostgreSQL) database connection on port `5432`
    - NSG rules allowing inbound TCP `8000` (API) and TCP `22` (SSH)
- **Live Engineering Changelog Section (`#activity`):**
  - **Today (Nov 7):** Azure DevOps multi-stage CI/CD pipeline automation (runs 27–35) for Terraform Service Endpoints & PaaS firewall rules; Axion 3-tier VM infrastructure LLD; portfolio architecture overhaul.
  - **Yesterday (Nov 6):** Azure Virtual Network Service Endpoint lab (`Microsoft.Storage` routing over private backbone, blocking internet with default-deny 403); client-side `.pre-commit-config.yaml` with `.gitleaks.toml` regex secret scanning and Infracost budgeting.
  - **Previous (Nov 5):** GitHub profile README complete modernization.
- **Performance & Usability:** Vanilla JS tab switching, responsive SVG vectors with horizontal panning on mobile, zero external JS libraries.

### Non-Goals
- Modifying remote repositories at `github.com/devopsinsiders`.
- Adding backend database servers or external APIs to the static client.

### Anti-Goals
- **NO INVENTED CLAIMS:** All Axion resources must match the verified Terraform definitions in `devopsinsiders/axion-monolithic-infra` and `devopsinsiders/axion-telemetry-query-service`.
- **NO BROKEN SVG RENDERING:** All 4 SVGs must have clear `viewBox` definitions and responsive CSS wrappers.

---

## 3. Architecture Blueprint Console Specification

### Blueprint 1: Azure CAF Hub-and-Spoke Topology & DevSecOps Gate
- Central Hub (`10.0.0.0/16`) with Bastion, NAT Gateway, Key Vault private endpoints.
- Spoke VNets (`spoke-dev 10.1.0.0/16`, `spoke-prod 10.2.0.0/16`).
- 4-Stage CI/CD Security Gate (Plan/FinOps -> Scan -> Approval -> Apply).

### Blueprint 2: Axion Monolithic 3-Tier Infrastructure & VM Creation LLD
- Virtual Network (`vnet-dev-001` at `10.0.0.0/16`) sliced into:
  * `Frontend-Subnet` (`10.0.1.0/24`) -> `pip-axion-ui` -> `vm-axion-ui` (`Standard_B1s`, Ubuntu 24.04 LTS).
  * `Backend-Subnet` (`10.0.2.0/24`) -> `pip-telemetry-query` -> `vm-telemetry-query` & `pip-ingestion` -> `vm-ingestion`.
  * `Database-Subnet` (`10.0.3.0/24`) -> `pip-database` -> `vm-database` (TimescaleDB / PostgreSQL).
- Visualizes the exact provision dependency flow: Resource Group -> VNet -> Subnets + Public IPs -> NICs -> Linux VMs.

### Blueprint 3: Axion Telemetry Query Service & Container Deployment
- Exposes RESTful API for time-series metrics & alarms (`main.py` + FastAPI).
- GitHub Actions CI/CD workflow building and pushing Docker image `devopsinsiders/axion-telemetry-query-service:latest` to Docker Hub.
- Deployment to `vm-telemetry-query` VM: Uvicorn serving on `0.0.0.0:8000`, connecting internally to `vm-database` on port `5432`.

### Blueprint 4: Monorepo Dynamic Matrix CI/CD & FinOps Engine
- `tj-actions/changed-files` path filtering on `**/*.tf`.
- Matrix job dynamically spawning parallel runners per modified environment directory.
- Shift-left pre-commit hooks, Gitleaks, tfsec CIS, and Infracost breakdown comments.

---

## 4. Low Level Design (LLD) Specification Drawer

Directly under Blueprint 2 & 3 in the UI, an expandable/interactive **Low Level Design (LLD) Technical Specification** will be presented:
1. **Azure Resource Inventory & Dependency Graph:**
   - Table detailing each resource type, resource name, subnet assignment, and public/private IP allocation.
2. **VM Creation Prerequisite Checklist:**
   - Subscription & Resource Group: `rg-dev-001` (East US).
   - VNet & Subnets: `10.0.0.0/16` with `/24` subnets.
   - Public IPs: Static Basic/Standard SKU.
   - NICs: Dynamic private IP + Static public IP association.
   - VM Spec: `Standard_B1s` (1 vCPU, 1 GiB RAM), OS Disk `Standard_LRS` (ReadWrite caching), Image: `Canonical:ubuntu-24_04-lts:server:latest`.
3. **Axion Deployment Execution Steps:**
   - Step 1: NSG rule allow inbound `TCP 8000` (API) and `TCP 22` (SSH).
   - Step 2: System runtime setup (`sudo apt update && sudo apt install -y python3-pip python3-venv docker.io`).
   - Step 3: Application execution via Docker: `docker run -d -p 8000:8000 --name axion-telemetry devopsinsiders/axion-telemetry-query-service:latest`.
   - Step 4: Health check: `curl http://<PUBLIC_IP>:8000/health`.

---

## 5. Live Engineering Changelog ("Yesterday & Today")

Rendered as a sleek, terminal-styled telemetry card `#activity`:
- Header: `LIVE_ACTIVITY_STREAM.log — RECENT ENGINEERING WORK (YESTERDAY & TODAY)`
- **Today (Nov 7, 2026):**
  - `[AUTOMATION]` Azure DevOps Multi-Stage Pipeline Automation (runs 27–35): Orchestrated Terraform Service Endpoint provisioning in Azure DevOps with TFLint policy validation and Infracost cost checks.
  - `[ARCHITECTURE]` Axion Monolithic 3-Tier Infrastructure LLD: Detailed complete Azure VM provisioning lifecycle and containerized telemetry query deployment for `devopsinsiders/axion-monolithic-infra`.
  - `[UI/PORTFOLIO]` Portfolio Engineering Console Overhaul: Completed full single-file redesign with 13-repository explorer, SVG blueprints, and dark/light View Transitions.
- **Yesterday (Nov 6, 2026):**
  - `[AZURE_IAC]` Azure VNet Service Endpoints & PaaS Storage Firewall: Authored declarative Terraform for `Microsoft.Storage` routing over Azure private backbone, enforcing default-deny 403 against public internet.
  - `[DEVSECOPS]` Shift-Left Pre-Commit Hardening: Configured `.pre-commit-config.yaml`, custom `.gitleaks.toml` regex secret scanning, and Infracost budgeting hooks.
- **Previous (Nov 5, 2026):**
  - `[GOVERNANCE]` GitHub Profile README Overhaul: Redesigned profile with verified CAF landing zones, zero-trust IaC standards, and project directory.

---

## 6. What's Left to the Builder

- Exact SVG coordinate layout and styling colors matching the design token system.
- Tab click JavaScript event handling to toggle `.active` on tab buttons and switch `.blueprint-panel` visibility.
