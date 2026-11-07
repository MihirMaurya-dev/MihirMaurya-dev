# Portfolio Page Redesign - Design Document

**Date:** 2026-11-07  
**Author:** Antigravity (Pair Programming with Mihir Maurya)  
**Status:** In Review / Ready for Builder Check & User Approval  
**Target File:** `D:\DEV_OPS\Portfholio\index.html` (Serves `https://mihirmaurya-dev.github.io/`)

---

## 1. Intent and Why

Mihir Maurya's current web portfolio at `D:\DEV_OPS\Portfholio\index.html` is a constrained 800px bento-box single-page site. While functional, it presents an outdated snapshot:
- It describes him with entry-level phrasing ("Fresher Cloud & DevOps Engineer") rather than an authoritative **Cloud & DevSecOps Engineer**.
- It features legacy projects (e.g., `FlexZone`, an older PHP 8 REST API) while completely omitting his flagship Azure infrastructure, modular Terraform, automated DevSecOps pipelines, and agentic SRE systems.
- It displays only 3-4 repositories, leaving out 9+ public engineering repositories.
- Its skills list is confined to a scrolling marquee without categorized depth or proficiency context.

The goal of this redesign is to completely transform `index.html` into a production-grade, high-impact **Cloud & DevSecOps Engineering Showcase**. It will display **all 13 public repositories** with real-time search and category filtering, a comprehensive categorized skills matrix, an interactive architecture flow, and an elevated modern developer aesthetic aligned with his newly redesigned GitHub profile.

---

## 2. Goals, Non-Goals, and Anti-Goals

### Goals
- **Unified Branding & Title:** Present Mihir Maurya unmistakably as **Cloud & DevSecOps Engineer | Azure Infrastructure & CI/CD Security Automation**.
- **Display All 13 Public Repositories:** Implement an interactive **Repository Explorer** with live search and category filters (`All [13]`, `Flagship Projects [4]`, `DevSecOps & CI/CD [4]`, `Cloud & IaC [2]`, `Autonomous AI & SRE [1]`, `Web & APIs [2]`):
  1. `azure-hub-spoke-architecture` (Flagship)
  2. `Master_PipeLine` (Flagship)
  3. `master-devsecops-pipeline` (Flagship)
  4. `azure-caf-modular-iac` (Flagship)
  5. `agentic-ai-devops` (Specialized)
  6. `genesis-iac-security-framework` (Specialized)
  7. `azure-devops-iis-automation` (Specialized)
  8. `axion-enterprise-infra` (Production 3-Tier)
  9. `PipeLine` (IaC Automation)
  10. `Terraform` (Production Azure IaC Library)
  11. `CI-CD` (Multi-environment CI/CD Workflows)
  12. `FlexZone` (Cloudflare-fronted API Engine)
  13. `MihirMaurya-dev.github.io` (Official Portfolio Repo)
- **Comprehensive Skills & Tooling Matrix:** Categorize all tools across 6 clear engineering domains:
  1. *Cloud Architecture* (Azure CAF, Hub & Spoke VNets, Bastion, NAT Gateway, Private Key Vault)
  2. *Infrastructure as Code* (Terraform, OpenTofu, Remote State Locking, Modular IaC, Drift Detection)
  3. *CI/CD & GitOps* (GitHub Actions, Azure DevOps, Secretless OIDC, Dynamic Matrix Runners)
  4. *DevSecOps & Security* (Checkov CIS Benchmarks, tfsec, Gitleaks, TruffleHog, Trivy, TFLint)
  5. *Autonomous AI & SRE* (Model Context Protocol / MCP, LangGraph, Prometheus Alert Triage)
  6. *Containers, Systems & Scripting* (Docker, Ubuntu Linux, Bash, PowerShell Core, Python, REST APIs)
- **Interactive Architecture Topology:** Embed a crisp, responsive SVG/CSS architecture blueprint illustrating his Azure CAF Hub-and-Spoke topology and 4-stage shift-left CI/CD gates.
- **Enhanced Theme & UX:** Full dark and light theme support with smooth radial view transitions, card spotlight hover glow, sound-toggleable feedback, and mobile responsiveness.
- **Fast, Self-Contained Delivery:** Pure single-file `index.html` using vanilla HTML5, CSS3, and JavaScript — zero external JS runtime dependencies, zero slow bundle bloat, ensuring instant global loading via GitHub Pages CDN.

### Non-Goals
- Modifying underlying project source code or external git repositories.
- Altering the resume PDF content (`Mihir_Maurya_Resume.pdf`).
- Introducing heavy external JavaScript frameworks (React/Vue/Webpack) that would complicate GitHub Pages static deployment.

### Anti-Goals (What MUST NOT be included)
- **NO INVENTED CLAIMS OR BUZZWORDS:** Absolutely no fake telemetry strings (e.g. `HASH: 0x9D4E...`, `TELEMETRY MATRIX: ONLINE`).
- **NO INFLATED TITLES:** Do not use "Enterprise Principal Architect".
- **DO NOT EXCLUDE ANY OF THE 13 REPOSITORIES:** Every single repository must be accessible and cleanly organized.
- **NO BROKEN LINKS:** All links to GitHub repos, LinkedIn, email, and assets must resolve correctly.

---

## 3. Constraints & Technical Boundaries

- **Single-File Hosting:** Must be fully functional as a standalone static file at `D:\DEV_OPS\Portfholio\index.html` for GitHub Pages.
- **Asset Integrity:** Preserve local assets in `D:\DEV_OPS\Portfholio`: `profile.jpg` for avatar and `Mihir_Maurya_Resume.pdf` for the resume download button.
- **CDN Reliability:** Use trusted public CDNs for icons (FontAwesome 6.5.2) and typography (Google Fonts `Inter` + `JetBrains Mono` / `Fira Code`).
- **Accessibility & Performance:** Semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), ARIA attributes for search and filter buttons, visible keyboard focus indicators, and smooth performance on mobile and desktop.

---

## 4. Approaches Considered & Selection

### Approach 1: Interactive Cloud & DevSecOps Showcase (SELECTED)
- **Concept:** Expanded wide-canvas layout (1100px) with sticky glassmorphism navigation, hero elevator pitch, 5-pillar engineering charter, SVG architecture topology, filterable repository explorer with live search and tab counters, and a categorized skills matrix.
- **Why Chosen:** Directly requested by the user ("approch 1"). Solves the core challenge of presenting 13 repositories without creating an unreadable wall of text, while demonstrating modern, production-grade technical capability.
- **Resolved Builder Decisions:**
  1. *Repository Categorization:* Explicitly structured into 5 logical categories (`Flagship Projects [4]`, `DevSecOps & CI/CD [4]`, `Cloud & IaC [2]`, `Autonomous AI & SRE [1]`, `Web & APIs [2]`) with counts computed dynamically by JavaScript.
  2. *Architecture Topology Interaction:* Responsive SVG with animated telemetry flow pulses, hover glow with tooltip descriptions, and clickable jump links anchoring directly into the corresponding repository cards.
  3. *Skills Matrix Presentation:* Displays all 6 domains in a responsive 2x3 grid with domain filter pills at the top to isolate specific disciplines or view all at once.
  4. *Explorer Card Layout:* Unified catalog container featuring an elevated Flagship showcase tier followed by a responsive secondary tier, both reacting seamlessly to live search and category filters.

### Approach 2: Expanded Modern Bento Grid 2.0
- **Concept:** 1200px modular bento grid with tiles for hero, stats, flagship projects, and an accordion list for secondary repositories.
- **Why Rejected:** Browsing 13 repositories in static bento tiles requires awkward nesting and vertical scrolling fatigue compared to dynamic tabs and instant search.

### Approach 3: Terminal-Hybrid Engineering Console
- **Concept:** Visual dashboard combined with an interactive CLI emulator (`cat skills`, `ls repos`).
- **Why Rejected:** High novelty but impedes rapid evaluation by recruiters and talent acquisition specialists who need to assess qualifications within seconds.

---

## 5. Architectural & Visual Design Specification

### 5.1 Color Tokens & Design System
```css
/* Dark Theme (Default) */
:root {
  --bg-primary: #070B14;
  --bg-secondary: #0D1424;
  --bg-card: rgba(15, 23, 42, 0.75);
  --bg-card-hover: rgba(22, 36, 66, 0.85);
  --border-card: rgba(255, 255, 255, 0.08);
  --border-card-hover: rgba(0, 229, 255, 0.35);
  --text-main: #F8FAFC;
  --text-muted: #94A3B8;
  --text-dim: #64748B;
  
  /* Brand Accent Tokens */
  --accent-cyan: #00E5FF;       /* Azure, Cloud Networking */
  --accent-emerald: #00FF66;    /* Security, Checkov/tfsec Passing Gates */
  --accent-purple: #9D4EDD;     /* Terraform, CAF Governance */
  --accent-blue: #0A66C2;       /* LinkedIn, Microsoft Ecosystem */
  --accent-amber: #F59E0B;      /* Warnings, Pre-commit */
  
  --glass-bg: rgba(7, 11, 20, 0.85);
  --glass-border: rgba(255, 255, 255, 0.08);
  --spotlight-glow: rgba(0, 229, 255, 0.07);
}

/* Light Theme */
html.light {
  --bg-primary: #F8FAFC;
  --bg-secondary: #F1F5F9;
  --bg-card: rgba(255, 255, 255, 0.9);
  --bg-card-hover: rgba(241, 245, 249, 1);
  --border-card: rgba(0, 0, 0, 0.08);
  --border-card-hover: rgba(0, 120, 215, 0.4);
  --text-main: #0F172A;
  --text-muted: #475569;
  --text-dim: #64748B;
  
  --accent-cyan: #0078D4;
  --accent-emerald: #059669;
  --accent-purple: #7B2CBF;
  --glass-bg: rgba(248, 250, 252, 0.85);
  --glass-border: rgba(0, 0, 0, 0.08);
  --spotlight-glow: rgba(0, 120, 215, 0.06);
}
```

### 5.2 Typography
- **Primary Interface:** `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`
- **Code & Telemetry Data:** `'JetBrains Mono', 'Fira Code', Menlo, monospace`

### 5.3 Page Structure & Sections
1. **Header & Navigation Bar (Sticky Glassmorphic):**
   - Brand monogram (`MM` with neon pulse dot)
   - Desktop navigation links: `#about`, `#architecture`, `#skills`, `#repositories`, `#experience`
   - Actions: Sound effect mute/unmute toggle, Dark/Light theme toggle, "Resume" PDF link button.
2. **Hero & Professional Identity Section:**
   - Avatar (`profile.jpg`) with active status halo.
   - Status badge: `● OPEN TO CLOUD & DEVSECOPS ROLES`.
   - Name: **Mihir Maurya**
   - Subtitle: **Cloud & DevSecOps Engineer** | *Azure Cloud Architecture, Zero-Trust IaC & Autonomous CI/CD Security*
   - Metric Badges: `13+ Cloud Repositories`, `Azure CAF Compliant`, `Zero-Trust IaC`, `Shift-Left Security`.
   - Call to action buttons: "Contact Mihir" (mailto), "Download Resume", "Inspect Repositories".
   - Social links: GitHub, LinkedIn, Email.
3. **Core Engineering Standards (5 Pillars):**
   - Clean terminal-style card with the 5 principles:
     1. Zero-Trust Identity (Secretless OIDC Federation)
     2. Immutable IaC (Planned, audited, locked state)
     3. Shift-Left Gates (Checkov & Gitleaks PR blocking)
     4. Blast-Radius Isolation (Decoupled state & lease locking)
     5. Predictive FinOps (Infracost & Azure Retail Prices API)
4. **Interactive Architecture Topology:**
   - Responsive vector SVG diagram visualizing the Azure Hub-and-Spoke topology (`Central Hub VNet 10.0.0.0/16`, `Bastion`, `NAT Gateway`, `Key Vault`, `spoke-dev`, `spoke-prod`) flowing into the 4-stage shift-left CI/CD pipeline gate.
   - Interaction model: CSS telemetry pulse animations, node hover state glow with informative tooltip micro-copy, and clickable jump links directly targeting the corresponding repository inspection cards (`#azure-hub-spoke-architecture` and `#master-devsecops-pipeline`).
5. **Categorized Technology & Tooling Matrix:**
   - Rendered as a structured responsive 2x3 grid displaying all 6 core domains:
     - Cloud Architecture (Azure, CAF Landing Zones, Hub-Spoke, Bastion, NAT Gateway, Key Vault)
     - Infrastructure as Code (Terraform, OpenTofu, State Locking, Modular IaC)
     - CI/CD & Automation (GitHub Actions, Azure DevOps, Secretless OIDC, Dynamic Matrix)
     - DevSecOps & Security Governance (Checkov CIS, tfsec, Gitleaks, TruffleHog, Trivy, TFLint)
     - Autonomous AI & SRE (Model Context Protocol / MCP, LangGraph, Automated Alert Triage)
     - Systems, APIs & Scripting (Docker, Ubuntu Linux, Bash, PowerShell, Python, REST APIs)
   - Domain filter pills at the top (`All [6]`, `Cloud`, `IaC`, `CI/CD`, `Security`, `AI/SRE`, `Systems`) allow instant isolation of any single domain or displaying all 6 together.
6. **Filterable Public Repository Explorer:**
   - Real-time instant search input (`Search 13 repositories by name, language, tag...`).
   - Category filter pills with dynamic count badges computed from the dataset:
     - `All [13]`
     - `Flagship Projects [4]` (`azure-hub-spoke-architecture`, `Master_PipeLine`, `master-devsecops-pipeline`, `azure-caf-modular-iac`)
     - `DevSecOps & CI/CD [4]` (`genesis-iac-security-framework`, `azure-devops-iis-automation`, `PipeLine`, `CI-CD`)
     - `Cloud & IaC [2]` (`Terraform`, `axion-enterprise-infra`)
     - `Autonomous AI & SRE [1]` (`agentic-ai-devops`)
     - `Web & APIs [2]` (`FlexZone`, `MihirMaurya-dev.github.io`)
   - Presentation layout: Unified catalog container with a top spotlight tier for the 4 Flagships (spacious cards with architecture highlights, status indicators, verified gate pills, and deep links), followed by a clean grid for the remaining 9 specialized and system repositories. Live search and category filters seamlessly filter across both tiers.
7. **Experience & Education Timeline:**
   - Role: Cloud & DevOps Engineer Intern at DevOps Insiders (Jan 2026 - Present)
   - Education: M.Sc Computer Science at University of Allahabad (2026 - 2028)
   - Education: B.Sc Mathematics & Computer Applications at Ewing Christian College (2023 - 2026)
8. **Footer:**
   - Quick navigation, social connects, and static deployment credit (`Deployed on GitHub Pages`).

### 5.4 Client-Side Interactivity (Vanilla JS)
- **Live Repository Filter & Search:** Real-time filtering by matching text against title, description, and tags, intersecting with active category selection. Updates count badges dynamically.
- **Smooth Theme Switcher:** View Transitions API with circular clip-path reveal when supported; instant CSS class toggle fallback. Persisted to `localStorage`.
- **Mechanical Keyboard Audio:** Synthesized Web Audio API bandpass noise burst; user can toggle sound on/off with persistent state in `localStorage` (default enabled or muted based on preference).
- **Cursor Spotlight Hover:** Dynamic `--mouse-x` and `--mouse-y` CSS variable updates on cards for subtle ambient illumination.

---

## 6. What's Left to the Builder

- Exact CSS keyframe animation curves for search transitions.
- SVG path coordinate tuning for the architecture diagram to guarantee crisp rendering across viewports down to 320px.
- Exact icon class names from FontAwesome 6.5.2.
