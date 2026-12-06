<div align="center">

<img src="./assets/banner.svg" alt="Mihir Maurya — Cloud & DevSecOps Engineer" width="100%" />

<br/>

<a href="https://readme-typing-svg.demolab.com/">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=18&pause=1400&color=00FF66&center=true&vCenter=true&width=880&height=44&lines=Cloud+%26+DevSecOps+Engineer+%7C+Azure+Infrastructure+%26+CI%2FCD+Security;Azure+CAF+Landing+Zones+%7C+Zero-Trust+Hub-and-Spoke+Architecture;Secretless+OIDC+Pipelines+%7C+Checkov%2C+tfsec%2C+Trivy+%26+Gitleaks;Dynamic+Matrix+Terraform+Automation+%26+Infracost+FinOps+Gates" alt="Cloud & DevSecOps Highlights" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-mihirmaurya--dev.github.io-7B2CBF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mihirmaurya-dev.github.io/)
[![Featured IaC](https://img.shields.io/badge/Flagship_IaC-Azure_Hub--Spoke-00FF66?style=for-the-badge&logo=terraform&logoColor=0B0813)](https://github.com/MihirMaurya-dev/azure-hub-spoke-architecture)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mihirmauryaa1)
[![Email](https://img.shields.io/badge/Email-Contact_Mihir-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chhotuverma2238@gmail.com)
[![GitHub](https://img.shields.io/badge/Repositories-13_Public_Builds-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MihirMaurya-dev?tab=repositories)

</div>

---

## 👋 Engineering Profile

I am a **Cloud & DevSecOps Engineer** focused on automating **Microsoft Azure cloud platforms**, declarative **Infrastructure as Code (Terraform / OpenTofu)**, and shift-left **CI/CD security pipelines** across GitHub Actions and Azure DevOps. Backed by an analytical foundation in **Computer Applications & Mathematics** (`M.Sc Computer Science`, `B.Sc Mathematics & Computer Applications`), I build infrastructure enforced by secretless identity, pre-merge security gates, and automated cost governance.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>☁️ Cloud Architecture &amp; Azure CAF</h3>
      <ul>
        <li>Hub-and-Spoke topologies, micro-segmented VNets, UDRs, and VNet peering</li>
        <li>Zero-public-IP ingress via <strong>Azure Bastion</strong> &amp; static egress via <strong>NAT Gateway</strong></li>
        <li>Private access via <strong>Key Vault Private Endpoints</strong> &amp; PaaS <strong>Service Endpoints</strong></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🏗️ Declarative IaC &amp; State Safety</h3>
      <ul>
        <li>Reusable <strong>Terraform / OpenTofu</strong> modules with dynamic <code>for_each</code> subnet slicing</li>
        <li>Decoupled environment roots (<code>hub</code>, <code>dev</code>, <code>prod</code>) to isolate blast radius</li>
        <li>Remote state in <strong>Azure Blob Storage</strong> with lease locking &amp; drift prevention</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ Shift-Left DevSecOps &amp; FinOps</h3>
      <ul>
        <li>Secretless <strong>OIDC Workload Identity Federation</strong> eliminating static SP secrets</li>
        <li>Multi-engine gates: <strong>Checkov</strong>, <strong>tfsec</strong>, <strong>Trivy</strong>, <strong>TFLint</strong>, <strong>Gitleaks</strong>, and <strong>TruffleHog</strong></li>
        <li>Pre-merge cost control via <strong>Infracost</strong> &amp; the <strong>Azure Retail Prices API</strong></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 CI/CD Bots &amp; Agentic SRE</h3>
      <ul>
        <li>Dynamic monorepo matrix pipelines via <code>tj-actions/changed-files</code></li>
        <li>Multi-stage Azure DevOps pipelines with immutable <code>tfplan</code> artifacts &amp; approvals</li>
        <li><strong>MCP</strong> &amp; <strong>LangGraph</strong> workflows for alert ingestion and remediation PRs</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🧭 End-to-End Delivery Blueprint

<div align="center">
  <img src="./assets/architecture.svg" alt="End-to-End Cloud & DevSecOps Delivery Blueprint" width="100%" />
</div>

<details>
<summary><b>📖 Inspect Stage-by-Stage Delivery Flow (Text Summary)</b></summary>

1. **Author & Pre-Commit:** Modular Terraform (`for_each` networking, decoupled state roots) passes local `gitleaks`, `tflint`, and `terraform fmt -check` hooks before leaving the workstation.
2. **Secretless CI & Policy Gates:** PRs trigger OIDC-authenticated runners (`GitHub Actions` / `Azure DevOps`) executing `Checkov` CIS checks, `tfsec`, `Trivy`, `TruffleHog`, and `Infracost` / `Azure Retail Prices API` FinOps diffs.
3. **Zero-Trust Azure Runtime:** Verified `tfplan` artifacts deploy to Central Hub (`10.0.0.0/16` with Firewall, Bastion, Key Vault Private Endpoint) and peered Spokes (`10.1.0.0/16`, `10.2.0.0/16`) backed by lease-locked Blob state.
4. **Autonomous SRE Loop (`agentic-ai-devops`):** Prometheus/alert webhooks enter an MCP Host and LangGraph triage workflow that drafts GitOps remediation PRs back through Stage 2 security gates.

</details>

---

## 🚀 Flagship Engineering Systems

### 1. 🕸️ [`azure-hub-spoke-architecture`](https://github.com/MihirMaurya-dev/azure-hub-spoke-architecture) — Enterprise Hub-and-Spoke CAF Landing Zone

Multi-tenant Azure network architecture built with modular Terraform, isolating `hub`, `spoke-dev`, and `spoke-prod` states while enforcing shift-left CIS scanning before apply.

| Dimension | Implementation |
|---|---|
| **Hub & Spokes** | Hub VNet (`10.0.0.0/16`: `AzureFirewallSubnet`, `GatewaySubnet`, `BastionSubnet`, `ManagementSubnet`, Private Key Vault) peered to `spoke-dev` (`10.1.0.0/16`) &amp; `spoke-prod` (`10.2.0.0/16`) |
| **State & Security** | Decoupled Azure Blob remote state per environment with lease locking + automated **Checkov** CIS SAST via `run-pipeline.ps1` &amp; `azure-pipelines.yml` |

> **Inspect:** [`Codebase`](https://github.com/MihirMaurya-dev/azure-hub-spoke-architecture) · [`Hub Environment`](https://github.com/MihirMaurya-dev/azure-hub-spoke-architecture/tree/main/terraform/environments/hub) · [`Network Module`](https://github.com/MihirMaurya-dev/azure-hub-spoke-architecture/tree/main/terraform/modules/network) · [`Pipeline Harness`](https://github.com/MihirMaurya-dev/azure-hub-spoke-architecture/blob/main/run-pipeline.ps1)

<details>
<summary><b>🔬 Inspect Repository Layout</b></summary>

```text
HUB-SPOKE/
├── azure-pipelines.yml         # Multi-stage Azure DevOps CI/CD pipeline
├── run-pipeline.ps1            # Shift-left Checkov + Terraform CI harness
└── terraform/
    ├── environments/           # Isolated state roots: hub, spoke-dev, spoke-prod
    └── modules/                # Reusable modules: key_vault, network (for_each), vpn
```

</details>

---

### 2. 🤖 [`Master_PipeLine`](https://github.com/MihirMaurya-dev/Master_PipeLine) — Dynamic Matrix Terraform Bot & Pre-Commit Suite

Monorepo CI/CD automation engine that detects only modified Terraform directories per pull request, executes parallel matrix runners, and posts plan + FinOps cost breakdowns directly onto GitHub PRs.

| Dimension | Implementation |
|---|---|
| **Dynamic Matrix** | `tj-actions/changed-files` (`**/*.tf`) triggers isolated parallel matrix jobs only for touched directories |
| **Pre-Commit & FinOps** | Client-side hooks (Gitleaks, private-key check, `terraform fmt/validate`) paired with **Infracost** PR monthly delta comments |

> **Inspect:** [`Codebase`](https://github.com/MihirMaurya-dev/Master_PipeLine) · [`GitHub Actions Workflow`](https://github.com/MihirMaurya-dev/Master_PipeLine/blob/main/.github/workflows/terraform.yml) · [`Pre-Commit Config`](https://github.com/MihirMaurya-dev/Master_PipeLine/blob/main/.pre-commit-config.yaml)

<details>
<summary><b>📐 Inspect Matrix Detection Flow</b></summary>

```yaml
jobs:
  detect-changes: # Maps modified **/*.tf directories via tj-actions/changed-files@v44
  terraform-matrix:
    needs: detect-changes
    strategy:
      matrix:
        directory: ${{ fromJson(needs.detect-changes.outputs.tf_dirs) }}
    # Runs: terraform fmt -check -> init -backend=false -> validate -> infracost breakdown
```

</details>

---

### 3. 🛡️ [`master-devsecops-pipeline`](https://github.com/MihirMaurya-dev/master-devsecops-pipeline) — 4-Stage Azure DevOps Security & FinOps Pipeline

End-to-end immutable IaC delivery pipeline in Azure DevOps combining live Azure pricing queries, four parallel security scanners, human environment approval, and verified `tfplan` execution.

| Stage | Gate & Tooling |
|---|---|
| **1 · Plan & FinOps** | `terraform init/fmt/validate`, `tflint`, compiles `tfplan`, and queries **Azure Retail Prices API** dynamically |
| **2 · Security Scan** | **Gitleaks** regex scan, **TruffleHog** verified secrets, **tfsec** CIS checks, and **Trivy** config scan |
| **3–4 · Approve & Apply** | `production-approval` environment gate followed by immutable `tfplan` artifact download and zero-drift apply |

> **Inspect:** [`Codebase`](https://github.com/MihirMaurya-dev/master-devsecops-pipeline) · [`Azure Pipelines YAML`](https://github.com/MihirMaurya-dev/master-devsecops-pipeline/blob/main/terraform-pipeline/azure-pipelines.yml) · [`Gitleaks Policy`](https://github.com/MihirMaurya-dev/master-devsecops-pipeline/blob/main/terraform-pipeline/.gitleaks.toml)

<details>
<summary><b>🔐 Inspect 4-Stage Pipeline Skeleton</b></summary>

```yaml
stages:
  - stage: Terraform_Plan         # fmt/validate/tflint + Azure Retail Prices API -> publish tfplan
  - stage: DevSecOps_Security_Scan # gitleaks + trufflehog + tfsec (JUnit) + trivy CRITICAL,HIGH
  - stage: Production_Approval_Gate # deployment job targeting environment: 'production-approval'
  - stage: Terraform_Apply        # download verified tfplan artifact -> immutable apply
```

</details>

---

### 4. 🏛️ [`azure-caf-modular-iac`](https://github.com/MihirMaurya-dev/azure-caf-modular-iac) — Modular Azure Infrastructure Blueprints

Production-patterned Terraform module library enforcing zero-public-IP compute access, deterministic outbound routing, and isolated `Dev`/`Prod` environment stacks.

| Component | Security & Network Boundary |
|---|---|
| **Zero-Public-IP Ingress** | **Azure Bastion** TLS jumpbox connectivity eliminating public IPs on workload VMs |
| **Predictable Egress & Tiers** | **NAT Gateway** static IP egress + parameterized VNets/NSGs across decoupled `Dev` and `Prod` roots |

> **Inspect:** [`Codebase`](https://github.com/MihirMaurya-dev/azure-caf-modular-iac) · [`Reusable Modules`](https://github.com/MihirMaurya-dev/azure-caf-modular-iac/tree/main/modules) · [`Environments`](https://github.com/MihirMaurya-dev/azure-caf-modular-iac/tree/main/Environments)

<details>
<summary><b>🧩 Inspect Modular Stack Boundaries</b></summary>

```text
azure-caf-modular-iac/
├── modules/        # Parameterized VNet/Subnet/NSG, Azure Bastion, NAT Gateway modules
└── Environments/   # Isolated Dev & Prod deployment configurations consuming shared modules
```

</details>

---

## 🔒 Engineering Standards Enforced

| Principle | Execution Standard |
|---|---|
| **1 · Zero-Trust Identity** | Secretless **OIDC Workload Identity Federation** across CI/CD runners — zero long-lived client secrets |
| **2 · Immutable IaC** | Strict plan-then-apply lifecycle: only the exact cryptographic `tfplan` reviewed in gates reaches apply |
| **3 · Shift-Left Security** | Pre-commit hooks (`Gitleaks`) + CI SAST (`Checkov`, `tfsec`, `Trivy`, `TruffleHog`) block misconfigurations pre-merge |
| **4 · Blast-Radius Isolation** | Separate `hub` / `dev` / `prod` root modules, segmented `/16` VNets, and Azure Blob state lease locking |
| **5 · Predictive FinOps** | Every infrastructure PR is cost-evaluated via **Infracost** or **Azure Retail Prices API** before approval |

---

## 🧰 Technology & Tooling Matrix

<div align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=azure,aws,terraform,kubernetes,docker,linux,ubuntu,bash,powershell,githubactions,git,python,fastapi,mysql,prometheus,grafana,vscode,postman&theme=dark&perline=9" alt="Mihir Maurya Cloud & DevSecOps Stack" />
  </a>
</div>

<br/>

| Domain | Tools, Frameworks & Standards |
|:---|:---|
| ☁️ **Cloud Architecture** | Microsoft Azure, CAF Landing Zones, Hub-and-Spoke VNets, Azure Bastion, NAT Gateway, Key Vault Private Endpoints, Service Endpoints |
| 🏗️ **Infrastructure as Code** | Terraform, OpenTofu, Modular IaC, Dynamic `for_each` Slicing, Azure Blob Remote State & Lease Locking, Drift Control |
| 🔄 **CI/CD & GitOps** | GitHub Actions, Azure DevOps Pipelines, Secretless OIDC Federation, Dynamic Matrix Runners, Environment Approval Gates |
| 🛡️ **DevSecOps & FinOps** | Checkov (CIS Azure), tfsec, Trivy, TFLint, Gitleaks, TruffleHog, Pre-Commit, Infracost, Azure Retail Prices API |
| 🤖 **Agentic AI & SRE** | Model Context Protocol (MCP), LangGraph Cyclical Agents, Prometheus Alert Ingestion, Automated Remediation PRs |
| ☸️ **Containers & Systems** | Docker, Kubernetes, Ubuntu Linux, Bash, PowerShell Core, Python, FastAPI, .NET Core / IIS, MySQL, Git |

---

## 🗂️ Public Repository Directory (13 Builds)

| Category | Repository | Scope & Engineering Highlight | Core Stack | Gate / Focus |
|:---|:---|:---|:---|:---:|
| **Flagship** | **[`azure-hub-spoke-architecture`](https://github.com/MihirMaurya-dev/azure-hub-spoke-architecture)** | Multi-tenant Hub-and-Spoke CAF topology & state isolation | Terraform, Bastion, VNet Peering | `Checkov CIS` |
| **Flagship** | **[`Master_PipeLine`](https://github.com/MihirMaurya-dev/Master_PipeLine)** | Monorepo change-detection matrix bot & pre-commit suite | GitHub Actions, Infracost, Pre-Commit | `Dynamic Matrix` |
| **Flagship** | **[`master-devsecops-pipeline`](https://github.com/MihirMaurya-dev/master-devsecops-pipeline)** | 4-stage DevSecOps pipeline & live Azure pricing checks | Azure DevOps, Gitleaks, tfsec, Trivy | `Azure Prices API` |
| **Flagship** | **[`azure-caf-modular-iac`](https://github.com/MihirMaurya-dev/azure-caf-modular-iac)** | Reusable Azure CAF modules & Dev/Prod environment stacks | Terraform Modules, Bastion, NAT GW | `Zero Public IP` |
| **AI & SRE** | **[`agentic-ai-devops`](https://github.com/MihirMaurya-dev/agentic-ai-devops)** | Autonomous incident triage via MCP & LangGraph remediation PRs | MCP, LangGraph, Python, Prometheus | `Self-Healing PR` |
| **Security** | **[`genesis-iac-security-framework`](https://github.com/MihirMaurya-dev/genesis-iac-security-framework)** | Custom Gitleaks regex policies, TFLint rules & Trivy validation | Terraform, Gitleaks, TFLint, Trivy | `Pre-Commit Gate` |
| **CI/CD** | **[`azure-devops-iis-automation`](https://github.com/MihirMaurya-dev/azure-devops-iis-automation)** | Self-hosted Windows agent .NET testing, Cobertura & IIS deploy | Azure DevOps, .NET Core, PowerShell, IIS | `Coverage Gate` |
| **Cloud IaC** | **[`axion-enterprise-infra`](https://github.com/MihirMaurya-dev/axion-enterprise-infra)** | 3-tier Web / App / DB production architecture on Ubuntu Linux VMs | Terraform, Segmented Subnets, Linux | `GitHub Actions CI` |
| **Automation** | **[`PipeLine`](https://github.com/MihirMaurya-dev/PipeLine)** | Declarative GitHub Actions Azure IaC automation engine | GitHub Actions, Checkov, TFLint | `CI/CD Gates` |
| **Cloud IaC** | **[`Terraform`](https://github.com/MihirMaurya-dev/Terraform)** | Production Azure IaC module library & load balancer patterns | Modular Terraform, Azure VNets | `Modular IaC` |
| **CI/CD** | **[`CI-CD`](https://github.com/MihirMaurya-dev/CI-CD)** | Reusable continuous integration & deployment workflow templates | GitHub Actions, Azure IaC | `Automated CI` |
| **Web / API** | **[`FlexZone`](https://github.com/MihirMaurya-dev/FlexZone)** | Full-stack workout engine & REST API fronted by Cloudflare Edge | PHP 8, MySQL, Cloudflare Edge | `Cloudflare Edge` |
| **Portfolio** | **[`MihirMaurya-dev.github.io`](https://github.com/MihirMaurya-dev/MihirMaurya-dev.github.io)** | Interactive Cloud & DevSecOps portfolio & architecture console | HTML5, CSS3, Vanilla JS | `GitHub Pages` |

---

## 🤝 Let's Connect

Open to **Cloud Engineer**, **DevOps Engineer**, and **DevSecOps Engineer** opportunities.

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-mihirmaurya--dev.github.io-7B2CBF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mihirmaurya-dev.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect_with_Mihir-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mihirmauryaa1)
[![Email](https://img.shields.io/badge/Email-chhotuverma2238@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chhotuverma2238@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow_MihirMaurya--dev-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MihirMaurya-dev)

<br/><br/>

<img src="./assets/footer.svg" alt="Mihir Maurya — Zero-Trust Infrastructure & Shift-Left DevSecOps" width="100%" />

</div>
