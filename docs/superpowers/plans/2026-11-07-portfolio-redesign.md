# Portfolio Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Completely redesign the personal portfolio website (`D:\DEV_OPS\Portfholio\index.html`) into an interactive, high-impact Cloud & DevSecOps Engineering showcase featuring all 13 public repositories, a 6-domain categorized skills matrix, an interactive Azure CAF architecture topology, and zero-dependency client-side interactivity.

**Architecture:** Single-file static web application (`index.html`) built with semantic HTML5, modern CSS custom properties with responsive grid/flexbox layouts, dark/light theme switching with View Transitions API, and lightweight Vanilla JavaScript for real-time repository filtering, search, and Web Audio keyboard sound effects.

**Tech Stack:** HTML5, CSS3 (Custom properties, CSS Grid, Flexbox, Backdrop Filter, View Transitions API), Vanilla JavaScript (ES6+), FontAwesome 6.5.2, Google Fonts (`Inter`, `JetBrains Mono`).

**Spec:** [`docs/superpowers/specs/2026-11-07-portfolio-redesign-design.md`](file:///D:/DEV_OPS/profile-README/docs/superpowers/specs/2026-11-07-portfolio-redesign-design.md)

## Global Constraints

- **Target File:** `D:\DEV_OPS\Portfholio\index.html` exclusively; preserve existing assets `profile.jpg` and `Mihir_Maurya_Resume.pdf` in the same directory.
- **Zero Runtime Dependencies:** Pure vanilla HTML, CSS, and JS. No node_modules, build steps, npm dependencies, or heavy front-end frameworks.
- **All 13 Repositories Rendered:** Every repository must be explicitly defined with working links to GitHub.
- **Title and Role Standard:** "Mihir Maurya | Cloud & DevSecOps Engineer" (Azure Infrastructure & CI/CD Security Automation).
- **No Invented Telemetry:** No fake simulation strings (e.g. `HASH: 0x9D4E...`, `TELEMETRY MATRIX: ONLINE`).

## Review Focus

1. **Zero-results search query:** When a user types an unmatched string in the search bar, display a clear "No repositories match your filter" empty state rather than a blank whitespace hole.
2. **Category filter + search query intersection:** Searching while a category tab (e.g., `DevSecOps & CI/CD`) is active must only filter within that category, not globally reset or ignore the active tab.
3. **View Transitions API fallback:** On browsers that do not support `document.startViewTransition`, theme toggle must immediately toggle the `.light` class without throwing an unhandled JS TypeError.
4. **Local asset graceful fallback:** If `profile.jpg` is missing or slow to load, the `onerror` attribute must gracefully substitute a styled UI-Avatars SVG fallback without layout shift.
5. **Sound toggle accessibility:** Keyboard click audio must be muted by default if preferred, and the mute button must visibly indicate state (`fa-volume-high` vs `fa-volume-xmark`) and persist to `localStorage`.

---

### Task 1: Document Shell, Theme Design Tokens, Sticky Navigation & Hero Section

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-task1.ps1`

**Interfaces:**
- Produces: CSS `:root` and `html.light` design token system, `#navbar`, `#theme-toggle`, `#audio-toggle`, `#hero` with status badge, avatar, and CTA buttons.

- [ ] **Step 1: Write the verification test script for Task 1**

Create `tests/verify-task1.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$asserts = @(
  ($html -match '<title>Mihir Maurya \| Cloud & DevSecOps Engineer</title>'),
  ($html -match '--bg-primary: #070B14;'),
  ($html -match 'html\.light'),
  ($html -match 'id="theme-toggle"'),
  ($html -match 'id="audio-toggle"'),
  ($html -match 'Mihir_Maurya_Resume\.pdf'),
  ($html -match 'profile\.jpg')
)
if ($asserts -contains $false) {
  Write-Error "Task 1 verification failed!"
  exit 1
} else {
  Write-Output "Task 1 verification PASSED"
}
```

- [ ] **Step 2: Run test to verify it fails on unmodified or incomplete HTML**

Run: `pwsh -File tests/verify-task1.ps1`  
Expected: FAIL

- [ ] **Step 3: Implement HTML shell, CSS token variables, sticky header, and Hero section**

Update `D:\DEV_OPS\Portfholio\index.html` with:
- Standard HTML5 boilerplate, Google Fonts (`Inter`, `JetBrains Mono`), FontAwesome 6.5.2 CDN link.
- Color tokens: `--bg-primary: #070B14`, `--bg-secondary: #0D1424`, `--bg-card: rgba(15, 23, 42, 0.75)`, `--accent-cyan: #00E5FF`, `--accent-emerald: #00FF66`, `--accent-purple: #9D4EDD`.
- Sticky glassmorphic navbar with monogram `MM`, nav links (`#about`, `#architecture`, `#skills`, `#repositories`, `#experience`), audio toggle, theme toggle, and resume button.
- Hero card with `profile.jpg` avatar, active green beacon `● Open for Cloud & DevSecOps Roles`, headline, metric pills (`13+ Cloud Repositories`, `Azure CAF Compliant`, `Zero-Trust IaC`, `Shift-Left Security`), CTA action buttons ("Contact Me", "Resume", "Explore Repositories"), and social links.

- [ ] **Step 4: Run test to verify it passes**

Run: `pwsh -File tests/verify-task1.ps1`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: implement document shell, theme tokens, navbar and hero identity"
```

---

### Task 2: Professional Summary, 5-Pillar Standards & Architecture Topology SVG

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-task2.ps1`

**Interfaces:**
- Consumes: Task 1 card container classes and color tokens.
- Produces: `#about` section, `#standards` 5-pillar terminal block, and `#architecture` responsive SVG diagram with telemetry pulse lines.

- [ ] **Step 1: Write the verification test script for Task 2**

Create `tests/verify-task2.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$asserts = @(
  ($html -match 'id="about"'),
  ($html -match 'ZERO-TRUST IDENTITY'),
  ($html -match 'BLAST-RADIUS ISOLATION'),
  ($html -match 'id="architecture"'),
  ($html -match '<svg.*viewBox="0 0 900 320"'),
  ($html -match 'href="#azure-hub-spoke-architecture"'),
  ($html -match 'href="#master-devsecops-pipeline"')
)
if ($asserts -contains $false) {
  Write-Error "Task 2 verification failed!"
  exit 1
} else {
  Write-Output "Task 2 verification PASSED"
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pwsh -File tests/verify-task2.ps1`  
Expected: FAIL

- [ ] **Step 3: Implement About summary, 5-Pillar standards, and responsive vector SVG architecture**

In `D:\DEV_OPS\Portfholio\index.html`:
- Add `#about` section detailing Mihir's Cloud & DevSecOps focus, M.Sc Computer Science & B.Sc Mathematics & Computer Applications analytical foundation.
- Add terminal-styled 5-pillar charter card:
  1. `ZERO-TRUST IDENTITY: Secretless Workload Identity Federation (OIDC)`
  2. `IMMUTABLE IaC: All infrastructure planned, audited, and applied without drift`
  3. `SHIFT-LEFT GATES: Checkov & Gitleaks block vulnerabilities before merge`
  4. `BLAST-RADIUS ISOLATION: Decoupled remote states with Azure Blob lease locking`
  5. `COST GOVERNANCE: Infracost & Azure Retail Prices API gated in CI`
- Add `#architecture` section with responsive SVG (`viewBox="0 0 900 320"`) diagram visualizing:
  - Azure CAF Hub VNet (`10.0.0.0/16`), Azure Bastion, NAT Gateway, Key Vault
  - Spoke VNets (`spoke-dev`, `spoke-prod`)
  - 4-Stage CI/CD Security Gate (Plan/FinOps -> DevSecOps Scan -> Production Approval -> Immutable Apply)
  - Animated dash-offset CSS telemetry pulse connectors
  - Interactive anchor links pointing to `#azure-hub-spoke-architecture` and `#master-devsecops-pipeline`.

- [ ] **Step 4: Run test to verify it passes**

Run: `pwsh -File tests/verify-task2.ps1`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: add professional summary, 5-pillar standards, and architecture svg"
```

---

### Task 3: Categorized Technology & Tooling Matrix (6 Domains)

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-task3.ps1`

**Interfaces:**
- Consumes: Task 1 CSS tokens.
- Produces: `#skills` section with 6 domain cards (`data-domain`) and domain filter buttons.

- [ ] **Step 1: Write the verification test script for Task 3**

Create `tests/verify-task3.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$domains = @("Cloud Architecture", "Infrastructure as Code", "CI/CD & Automation", "DevSecOps & Security", "Autonomous AI & SRE", "Systems & Scripting")
$missing = @()
foreach ($d in $domains) {
  if ($html -notmatch [regex]::Escape($d)) { $missing += $d }
}
if ($missing.Count -gt 0) {
  Write-Error "Missing domains: $($missing -join ', ')"
  exit 1
} else {
  Write-Output "Task 3 verification PASSED"
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pwsh -File tests/verify-task3.ps1`  
Expected: FAIL

- [ ] **Step 3: Implement 6-domain skills grid with domain isolation tabs**

In `D:\DEV_OPS\Portfholio\index.html`:
- Add `#skills` section with title, subtitle, and domain filter buttons (`All [6]`, `Cloud`, `IaC`, `CI/CD`, `Security`, `AI/SRE`, `Systems`).
- Add 6 domain grid cards:
  1. *Cloud Architecture*: Microsoft Azure, Azure CAF Landing Zones, Hub-Spoke VNets, Azure Bastion, NAT Gateway, Private Key Vault.
  2. *Infrastructure as Code*: Terraform, OpenTofu, Modular IaC, Remote State Locking, Dynamic `for_each` Subnets.
  3. *CI/CD & Automation*: GitHub Actions, Azure DevOps Pipelines, Secretless OIDC, Dynamic Matrix Runners.
  4. *DevSecOps & Security*: Checkov CIS Benchmarks, tfsec, Gitleaks, TruffleHog, Trivy, TFLint.
  5. *Autonomous AI & SRE*: Model Context Protocol (MCP), LangGraph, Prometheus Alert Triage, Self-Healing GitOps PRs.
  6. *Systems & Scripting*: Docker, Ubuntu Linux, Bash, PowerShell Core, Python, REST APIs, Git.
- Style with skill tags, icons, and subtle badge highlights.

- [ ] **Step 4: Run test to verify it passes**

Run: `pwsh -File tests/verify-task3.ps1`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: implement 6-domain categorized technology and skills matrix"
```

---

### Task 4: Filterable Repository Explorer (All 13 Repositories)

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-task4.ps1`

**Interfaces:**
- Consumes: Task 1 card styles and color tokens.
- Produces: `#repositories` section, search bar `#repo-search`, category filter buttons `.category-btn`, and 13 `.repo-card` elements with `data-category`, `data-title`, and `data-tags`.

- [ ] **Step 1: Write the verification test script for Task 4**

Create `tests/verify-task4.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$repos = @(
  "azure-hub-spoke-architecture", "Master_PipeLine", "master-devsecops-pipeline", "azure-caf-modular-iac",
  "agentic-ai-devops", "genesis-iac-security-framework", "azure-devops-iis-automation",
  "axion-enterprise-infra", "PipeLine", "Terraform", "CI-CD", "FlexZone", "MihirMaurya-dev.github.io"
)
$missing = @()
foreach ($r in $repos) {
  if ($html -notmatch [regex]::Escape($r)) { $missing += $r }
}
$matches = [regex]::Matches($html, 'class="[^"]*repo-card[^"]*"')
if ($matches.Count -ne 13) {
  Write-Error "Expected exactly 13 repo-card elements, found $($matches.Count)"
  exit 1
}
if ($missing.Count -gt 0) {
  Write-Error "Missing repositories: $($missing -join ', ')"
  exit 1
}
Write-Output "Task 4 verification PASSED (all 13 repositories present)"
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pwsh -File tests/verify-task4.ps1`  
Expected: FAIL

- [ ] **Step 3: Implement Repository Explorer with search bar and all 13 repository cards**

In `D:\DEV_OPS\Portfholio\index.html`:
- Add `#repositories` section with search bar `<input type="text" id="repo-search" placeholder="Search 13 repositories by name, technology, or tag...">` and empty state container `#repo-empty-state`.
- Add category filter bar with buttons:
  - `All [13]` (`data-filter="all"`)
  - `Flagship Projects [4]` (`data-filter="flagship"`)
  - `DevSecOps & CI/CD [4]` (`data-filter="cicd"`)
  - `Cloud & IaC [2]` (`data-filter="iac"`)
  - `Autonomous AI & SRE [1]` (`data-filter="ai"`)
  - `Web & APIs [2]` (`data-filter="web"`)
- Implement 4 Flagship Cards with elevated styling, architecture bullets, verified gate badges, and links:
  1. `azure-hub-spoke-architecture` (`flagship`) - Checkov CIS Passed 🟢
  2. `Master_PipeLine` (`flagship`) - Dynamic Matrix CI/CD Bot 🟢
  3. `master-devsecops-pipeline` (`flagship`) - Azure Retail Prices API 🟢
  4. `azure-caf-modular-iac` (`flagship`) - Decoupled States & Bastion 🟢
- Implement 9 Secondary Repository Cards in a responsive 3-column grid:
  5. `genesis-iac-security-framework` (`cicd`) - Gitleaks & TFLint Gate 🟢
  6. `azure-devops-iis-automation` (`cicd`) - .NET & IIS Coverage Gate 🟢
  7. `PipeLine` (`cicd`) - Checkov & TFLint CI 🟢
  8. `CI-CD` (`cicd`) - Multi-environment Workflows 🟢
  9. `Terraform` (`iac`) - Production Azure IaC Library 🟢
  10. `axion-enterprise-infra` (`iac`) - 3-Tier Production Architecture 🟢
  11. `agentic-ai-devops` (`ai`) - MCP & LangGraph Triage 🟢
  12. `FlexZone` (`web`) - PHP 8 REST API & Cloudflare Edge 🟢
  13. `MihirMaurya-dev.github.io` (`web`) - Official Portfolio Site 🟢

- [ ] **Step 4: Run test to verify it passes**

Run: `pwsh -File tests/verify-task4.ps1`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: implement public repository explorer with all 13 repositories"
```

---

### Task 5: Experience & Education Timeline, Footer & Contact Links

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-task5.ps1`

**Interfaces:**
- Consumes: Task 1 CSS tokens.
- Produces: `#experience` section, timeline cards, and `footer`.

- [ ] **Step 1: Write the verification test script for Task 5**

Create `tests/verify-task5.ps1`:
```powershell
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"
$asserts = @(
  ($html -match 'DevOps Insiders'),
  ($html -match 'Cloud & DevOps Engineer Intern'),
  ($html -match 'University of Allahabad'),
  ($html -match 'M\.Sc, Computer Science'),
  ($html -match 'Ewing Christian College'),
  ($html -match 'B\.Sc, Mathematics & Computer Apps'),
  ($html -match '<footer>')
)
if ($asserts -contains $false) {
  Write-Error "Task 5 verification failed!"
  exit 1
} else {
  Write-Output "Task 5 verification PASSED"
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pwsh -File tests/verify-task5.ps1`  
Expected: FAIL

- [ ] **Step 3: Implement Experience, Education, and Footer**

In `D:\DEV_OPS\Portfholio\index.html`:
- Add `#experience` section containing:
  - Role: **Cloud & DevOps Engineer Intern** at **DevOps Insiders** (Jan 2026 - Present) with accomplishments in Azure infrastructure automation and CI/CD pipelines.
  - Academic 1: **M.Sc, Computer Science** at **University of Allahabad** (2026 - 2028).
  - Academic 2: **B.Sc, Mathematics & Computer Applications** at **Ewing Christian College** (2023 - 2026).
- Add `<footer>` with copyright notice, quick navigation anchors, GitHub profile link, and hosting credit (`Hosted on GitHub Pages`).

- [ ] **Step 4: Run test to verify it passes**

Run: `pwsh -File tests/verify-task5.ps1`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: add experience timeline, academic history, and footer"
```

---

### Task 6: Client-Side JavaScript Engine (Search, Filter, Theme, Audio & Spotlight)

**Files:**
- Modify: `D:\DEV_OPS\Portfholio\index.html`
- Test: Verification script `tests/verify-task6.js` (executed with Node.js)

**Interfaces:**
- Consumes: `#repo-search`, `.category-btn`, `.domain-btn`, `.repo-card`, `#theme-toggle`, `#audio-toggle`.
- Produces: Client-side event listeners, live filtering logic, View Transitions theme toggle with `localStorage`, Web Audio keyboard sound synthesizer with mute toggle, and cursor spotlight handler.

- [ ] **Step 1: Write Node.js verification test script for Task 6**

Create `tests/verify-task6.js`:
```javascript
const fs = require('fs');
const html = fs.readFileSync('D:/DEV_OPS/Portfholio/index.html', 'utf8');

// Verify script contains essential logic functions
const tests = [
  { name: 'Repository Search & Filter function', test: /function filterRepositories\(/ },
  { name: 'Theme toggle with View Transitions fallback', test: /startViewTransition/ },
  { name: 'LocalStorage theme persistence', test: /localStorage\.setItem\(['"]theme['"]/ },
  { name: 'Web Audio click sound synthesizer', test: /AudioContext/ },
  { name: 'Audio mute toggle with persistence', test: /localStorage\.setItem\(['"]audio-mute['"]/ },
  { name: 'Spotlight mousemove logic', test: /--mouse-x/ }
];

let failed = false;
tests.forEach(t => {
  if (!t.test.test(html)) {
    console.error(`FAILED: ${t.name}`);
    failed = true;
  } else {
    console.log(`PASSED: ${t.name}`);
  }
});

if (failed) process.exit(1);
console.log('All Task 6 JavaScript verifications PASSED');
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node tests/verify-task6.js`  
Expected: FAIL

- [ ] **Step 3: Implement JavaScript interactivity engine in `index.html`**

In `<script>` block of `D:\DEV_OPS\Portfholio\index.html`:
- Implement `filterRepositories()`:
  - Reads active category filter and search query input.
  - Normalizes text, matches `data-title`, `data-category`, and `data-tags`.
  - Shows/hides `.repo-card` elements and updates category counter pills dynamically.
  - Toggles `#repo-empty-state` if zero repositories match.
- Implement Skills Domain filter tabs:
  - Toggles visibility of domain cards based on selected pill (`data-domain`).
- Implement View Transitions API theme switch:
  - Detects `document.startViewTransition` support; falls back gracefully.
  - Calculates button center coordinates and animates circular expanding clip-path.
  - Persists preference in `localStorage.getItem('theme')`.
- Implement Web Audio API mechanical switch synthesizer:
  - Synthesizes filtered bandpass noise click on mouse down.
  - Audio mute button toggles state, updates icon (`fa-volume-high` vs `fa-volume-xmark`), and stores preference in `localStorage`.
- Implement hover card spotlight:
  - Attaches `mousemove` listener to `.card` and updates `--mouse-x` / `--mouse-y`.

- [ ] **Step 4: Run test to verify it passes**

Run: `node tests/verify-task6.js`  
Expected: PASS

- [ ] **Step 5: Commit changes**

```bash
git -C D:\DEV_OPS\Portfholio add index.html
git -C D:\DEV_OPS\Portfholio commit -m "feat: implement client-side filtering, theme transitions, audio toggle, and spotlights"
```

---

### Task 7: Full Browser & Visual Quality Verification

**Files:**
- Test: Verification script `tests/verify-all.ps1`
- Inspect: `D:\DEV_OPS\Portfholio\index.html`

- [ ] **Step 1: Write comprehensive end-to-end verification script**

Create `tests/verify-all.ps1`:
```powershell
Write-Host "Running comprehensive end-to-end portfolio verifications..."
$html = Get-Content -Raw "D:\DEV_OPS\Portfholio\index.html"

# 1. Total repo count check
$repoCards = [regex]::Matches($html, 'class="[^"]*repo-card[^"]*"').Count
if ($repoCards -ne 13) { throw "Expected 13 repo-card elements, found $repoCards" }

# 2. Asset checks
if (-not (Test-Path "D:\DEV_OPS\Portfholio\profile.jpg")) { throw "profile.jpg missing!" }
if (-not (Test-Path "D:\DEV_OPS\Portfholio\Mihir_Maurya_Resume.pdf")) { throw "Resume PDF missing!" }

# 3. Clean syntax check (no unclosed major tags)
$openTags = [regex]::Matches($html, '<(div|section|header|nav|main|footer)\b').Count
$closeTags = [regex]::Matches($html, '</(div|section|header|nav|main|footer)>').Count
if ($openTags -ne $closeTags) { throw "Tag mismatch! Open: $openTags, Close: $closeTags" }

Write-Host "All end-to-end checks PASSED! (13 repositories, assets verified, markup balanced)" -ForegroundColor Green
```

- [ ] **Step 2: Run comprehensive verification**

Run: `pwsh -File tests/verify-all.ps1`  
Expected: PASS

- [ ] **Step 3: Clean up temporary test files**

Remove scratch test scripts:
```powershell
Remove-Item -Path tests -Recurse -Force -ErrorAction SilentlyContinue
```

- [ ] **Step 4: Final commit and git status check**

```bash
git -C D:\DEV_OPS\Portfholio status
git -C D:\DEV_OPS\Portfholio log -n 1
```
