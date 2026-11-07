# Portfolio Blueprints, Axion VM LLD & Activity Changelog Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Expand `D:\DEV_OPS\Portfholio\index.html` with an interactive 4-blueprint architecture console, a comprehensive Low Level Design (LLD) technical specification for Azure VM creation and Axion telemetry service deployment, and a live engineering activity changelog detailing verified work from yesterday and today.

**Architecture:** Extend the existing single-file static web application (`index.html`) using semantic HTML5, modern CSS custom properties, responsive vector SVGs with horizontal panning wrappers, and lightweight Vanilla JavaScript for tab switching and interactive drawer toggling.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript (ES6+), FontAwesome 6.5.2, Google Fonts (`Inter`, `JetBrains Mono`).

**Spec:** [`docs/superpowers/specs/2026-11-07-portfolio-blueprints-lld-changelog-design.md`](file:///D:/DEV_OPS/profile-README/docs/superpowers/specs/2026-11-07-portfolio-blueprints-lld-changelog-design.md)

## Global Constraints

- **Target File:** `D:\DEV_OPS\Portfholio\index.html` exclusively; preserve existing assets `profile.jpg` and `Mihir_Maurya_Resume.pdf`.
- **Zero Runtime Dependencies:** Pure vanilla HTML, CSS, and JS. No node_modules, build tools, or external front-end libraries.
- **Accurate Axion Specs:** Reflect exact Terraform resource attributes and application runtime requirements from `devopsinsiders/axion-monolithic-infra` and `devopsinsiders/axion-telemetry-query-service`.
- **No Broken Layouts:** All 4 SVGs must render cleanly with `viewBox` coordinates and maintain mobile responsiveness.

## Review Focus

1. **Tab switching state isolation:** Clicking a blueprint tab must hide inactive blueprint panels and activate the chosen panel without interfering with other tab buttons on the page (e.g. skills or repository category tabs).
2. **LLD Spec Drawer visibility:** The LLD specification drawer must be easily accessible and expandable without creating layout breakage on mobile devices.
3. **Anchor jump-links across all blueprints:** Ensure in-diagram anchor links resolve correctly to existing repository cards.
4. **Activity stream chronological accuracy:** Verify that work from today (Nov 7) and yesterday (Nov 6) corresponds accurately to verified commit logs.

---

### Task 1: 4-Blueprint Architecture Console (Tab Switcher & Vector SVGs)

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-blueprints.ps1`

**Interfaces:**
- Produces: Blueprint tab switcher `#blueprint-tabs`, 4 `.blueprint-panel` containers, and vector SVGs for Blueprints 2, 3, and 4.

- [ ] **Step 1: Write verification test script for Task 1**

Create `tests/verify-blueprints.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$asserts = @(
  ($html -match 'data-blueprint="hubspoke"'),
  ($html -match 'data-blueprint="axion-infra"'),
  ($html -match 'data-blueprint="axion-telemetry"'),
  ($html -match 'data-blueprint="matrix-finops"'),
  ($html -match 'rg-dev-001'),
  ($html -match 'vnet-dev-001'),
  ($html -match 'pip-axion-ui'),
  ($html -match 'vm-telemetry-query'),
  ($html -match 'tj-actions/changed-files')
)
if ($asserts -contains $false) {
  Write-Error "Task 1 verification failed!"
  exit 1
} else {
  Write-Output "Task 1 verification PASSED"
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pwsh -File tests/verify-blueprints.ps1`  
Expected: FAIL

- [ ] **Step 3: Implement 4-blueprint tab switcher and vector SVGs**

In `D:\DEV_OPS\Portfholio\index.html`:
- Add blueprint tab bar inside `#architecture`:
  - `Azure CAF Hub-Spoke & CI/CD` (`data-blueprint="hubspoke"`, default active)
  - `Axion 3-Tier VM Infrastructure` (`data-blueprint="axion-infra"`)
  - `Axion Telemetry Deployment Flow` (`data-blueprint="axion-telemetry"`)
  - `Dynamic Matrix FinOps CI/CD` (`data-blueprint="matrix-finops"`)
- Retain existing Blueprint 1 inside `<div class="blueprint-panel active" id="blueprint-hubspoke">`.
- Add Blueprint 2 inside `<div class="blueprint-panel" id="blueprint-axion-infra">`:
  - SVG illustrating `rg-dev-001` (East US), `vnet-dev-001` (`10.0.0.0/16`), `Frontend-Subnet` (`10.0.1.0/24`), `Backend-Subnet` (`10.0.2.0/24`), `Database-Subnet` (`10.0.3.0/24`), static public IPs, NICs, and Ubuntu VMs (`vm-axion-ui`, `vm-telemetry-query`, `vm-ingestion`, `vm-database`).
- Add Blueprint 3 inside `<div class="blueprint-panel" id="blueprint-axion-telemetry">`:
  - SVG illustrating FastAPI app (`main.py`), GitHub Actions Docker buildx workflow pushing to Docker Hub, deployment to `vm-telemetry-query` on port `8000` via Uvicorn, and TimescaleDB connection on port `5432`.
- Add Blueprint 4 inside `<div class="blueprint-panel" id="blueprint-matrix-finops">`:
  - SVG illustrating monorepo change detection (`tj-actions/changed-files`), parallel directory matrix runners, pre-commit Gitleaks scan, and Infracost PR cost comments.
- Add JS event listener to handle `.blueprint-btn` clicks.

- [ ] **Step 4: Run test to verify it passes**

Run: `pwsh -File tests/verify-blueprints.ps1`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: implement 4-blueprint architecture console with tab switcher"
```

---

### Task 2: Low Level Design (LLD) Technical Specification Drawer for VM Creation & Axion

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-lld.ps1`

**Interfaces:**
- Produces: Collapsible/expandable `#lld-drawer` technical specification with resource inventory table and Axion deployment runbook.

- [ ] **Step 1: Write verification test script for Task 2**

Create `tests/verify-lld.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$asserts = @(
  ($html -match 'id="lld-spec"'),
  ($html -match 'azurerm_resource_group'),
  ($html -match 'azurerm_virtual_network'),
  ($html -match 'Frontend-Subnet'),
  ($html -match 'Backend-Subnet'),
  ($html -match 'Database-Subnet'),
  ($html -match 'Standard_B1s'),
  ($html -match 'ubuntu-24_04-lts'),
  ($html -match 'uvicorn main:app --host 0\.0\.0\.0 --port 8000')
)
if ($asserts -contains $false) {
  Write-Error "Task 2 verification failed!"
  exit 1
} else {
  Write-Output "Task 2 verification PASSED"
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pwsh -File tests/verify-lld.ps1`  
Expected: FAIL

- [ ] **Step 3: Implement LLD Specification Drawer**

In `D:\DEV_OPS\Portfholio\index.html`:
- Under the architecture blueprints, add an expandable card `#lld-spec` titled **Low Level Design (LLD): VM Creation & Axion Deployment Runbook**.
- Add resource inventory breakdown:
  * Resource Group: `rg-dev-001` (East US)
  * VNet: `vnet-dev-001` (`10.0.0.0/16`)
  * Subnets: Frontend (`10.0.1.0/24`), Backend (`10.0.2.0/24`), Database (`10.0.3.0/24`)
  * Public IPs: `pip-axion-ui`, `pip-telemetry-query`, `pip-ingestion`, `pip-database`
  * NICs: Dynamic Private IP + Static Public IP mapping per VM
  * Compute: `Standard_B1s` (1 vCPU, 1 GiB RAM), Canonical `ubuntu-24_04-lts:server:latest`, `Standard_LRS` OS disk with ReadWrite caching
- Add Axion Telemetry Query Service deployment steps:
  * NSG rule allow inbound `TCP 8000` (API) & `TCP 22` (SSH)
  * System runtime: Python 3.12, venv, and Docker
  * Application execution: `uvicorn main:app --host 0.0.0.0 --port 8000` or `docker run -d -p 8000:8000 --name axion-telemetry devopsinsiders/axion-telemetry-query-service:latest`
  * TimescaleDB integration on port `5432`

- [ ] **Step 4: Run test to verify it passes**

Run: `pwsh -File tests/verify-lld.ps1`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: add low level design (lld) specification for vm creation and axion"
```

---

### Task 3: Live Engineering Activity Changelog ("Yesterday & Today")

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-activity.ps1`

**Interfaces:**
- Produces: `#activity` section in `<main>` with terminal-styled live telemetry feed and updated navbar `#activity` link.

- [ ] **Step 1: Write verification test script for Task 3**

Create `tests/verify-activity.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$asserts = @(
  ($html -match 'id="activity"'),
  ($html -match 'LIVE_ACTIVITY_STREAM\.log'),
  ($html -match 'Azure DevOps Multi-Stage Pipeline Automation'),
  ($html -match 'Azure VNet Service Endpoints & PaaS Storage Firewall'),
  ($html -match 'href="#activity"')
)
if ($asserts -contains $false) {
  Write-Error "Task 3 verification failed!"
  exit 1
} else {
  Write-Output "Task 3 verification PASSED"
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pwsh -File tests/verify-activity.ps1`  
Expected: FAIL

- [ ] **Step 3: Implement Live Activity Changelog Section**

In `D:\DEV_OPS\Portfholio\index.html`:
- Add `#activity` section between `#architecture` and `#skills`:
  - Terminal-style card titled `LIVE_ACTIVITY_STREAM.log — RECENT ENGINEERING WORK (YESTERDAY & TODAY)`.
  - Item 1 (Today, Nov 7): Azure DevOps Multi-Stage Pipeline Automation (runs 27–35) for Terraform Service Endpoints and PaaS firewall rules; Axion 3-tier VM infrastructure LLD; portfolio console overhaul.
  - Item 2 (Yesterday, Nov 6): Azure Virtual Network Service Endpoint lab (`Microsoft.Storage` routing over private backbone, blocking internet with default-deny 403); client-side `.pre-commit-config.yaml` with `.gitleaks.toml` secret scanning and Infracost budgeting.
  - Item 3 (Previous, Nov 5): GitHub Profile README overhaul.
- Update header and footer navigation to include `<a href="#activity">Activity</a>`.

- [ ] **Step 4: Run test to verify it passes**

Run: `pwsh -File tests/verify-activity.ps1`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: add live engineering activity changelog for yesterday and today"
```

---

### Task 4: Comprehensive End-to-End Verification & Polish

**Files:**
- Test: Verification script `tests/verify-all-phase2.ps1`
- Inspect: `D:\DEV_OPS\Portfholio\index.html`

- [ ] **Step 1: Write comprehensive end-to-end verification script**

Create `tests/verify-all-phase2.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$cards = [regex]::Matches($html, '<article\s+class="[^"]*\brepo-card\b[^"]*"').Count
if ($cards -ne 13) { throw "Expected 13 repo-card elements, found $cards" }

$panels = [regex]::Matches($html, 'class="[^"]*\bblueprint-panel\b[^"]*"').Count
if ($panels -ne 4) { throw "Expected 4 blueprint-panel elements, found $panels" }

if ($html -notmatch 'id="lld-spec"') { throw "LLD spec drawer missing!" }
if ($html -notmatch 'id="activity"') { throw "Activity section missing!" }

Write-Host "All Phase 2 End-to-End checks PASSED! (13 Repos, 4 Blueprints, LLD Drawer, Activity Stream)" -ForegroundColor Green
```

- [ ] **Step 2: Run verification**

Run: `pwsh -File tests/verify-all-phase2.ps1`  
Expected: PASS

- [ ] **Step 3: Clean up test files & final commit**

```bash
Remove-Item -Path tests -Recurse -Force -ErrorAction SilentlyContinue
git -C D:\DEV_OPS\Portfholio status
```
