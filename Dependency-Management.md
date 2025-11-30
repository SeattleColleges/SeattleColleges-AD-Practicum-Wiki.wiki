# Dependency Management

Managing dependencies is essential for keeping projects stable, secure, and maintainable.  
This page explains **how to safely upgrade packages**, audit for vulnerabilities, track changes, and prevent breaking updates — all without introducing instability into shared repos.

---

## 🔍 Quick Navigation

- [How to Audit Dependencies](#how-to-audit-dependencies)
- [Keeping Libraries Updated](#keeping-libraries-updated)
- [Understanding Vulnerability Alerts](#understanding-vulnerability-alerts)
- [Guidelines for Node + Package Upgrades](#guidelines-for-node--package-upgrades)
- [Upgrade Template](#dependency-upgrade-template)
- [Best Practices](#best-practices)
- [Handling Issues & Compatibility](#handling-issues--compatibility)
- [Updating the Changelog](#updating-change-log)

---

## How to Audit Dependencies

<details>
<summary><strong>Expand Dependency Audit Methods</strong></summary>
<br />

Use dependency audit tools to check for vulnerabilities, outdated libraries, or deprecated packages.

### Recommended Tools & Commands
| Tool | Usage |
|---|---|
| ```npm audit``` | Detect known security vulnerabilities |
| ```npm outdated``` | Lists packages behind latest version |
| ```npm-check-updates (ncu)``` | Displays upgrade options interactively |
| Dependabot Alerts | Built into GitHub repositories |

**Goal:** Identify issues early — before they affect production.

### When to Run Audits
| Frequency | Why |
|---|---|
| Weekly | Stay ahead of security patches |
| Before major feature work | Prevent compounding conflicts |
| Before new release | Ensure production stability |

</details>

---

## Keeping Libraries Updated

<details>
<summary><strong>Expand Upgrade Procedures</strong></summary>
<br />

Keeping dependencies modern prevents security risk + tech debt.  
Updates should be done carefully and **incrementally**.

### Update Workflow
1. Identify outdated packages
2. Upgrade **one at a time** (or a safe related set)
3. Test locally + run full suite
4. Document version changes
5. Fix conflicts before upgrading more

### NEVER bulk-upgrade a full project at once  
You lose traceability — and debugging becomes painful.

</details>

---

## Understanding Vulnerability Alerts

<details>
<summary><strong>Expand Alert Handling & Action Steps</strong></summary>
<br />

GitHub may warn about:
- High-risk dependency CVEs
- Supply chain attacks
- Outdated or abandoned packages
- Licence conflict / compliance issues

### Response Priorities
| Severity | Action |
|---|---|
| Critical | Patch or upgrade immediately |
| High | Upgrade within sprint cycle |
| Medium/Low | Schedule for standard update cycle |

If a vulnerability cannot be resolved → document why and propose path forward.

</details>

---

## Guidelines for Node & Package Upgrades

<details>
<summary><strong>Rollout Strategy for Safe Upgrades</strong></summary>
<br />

Follow this upgrade order **every time**:

1. **Upgrade Node.js first** → Latest stable LTS  
2. Update dependencies gradually — do not rush  
3. Review **major version** release notes before upgrading  
4. If something breaks → revert changes and isolate cause  
5. Test incrementally (unit + integration)

Full breakdown + logic pulled from practicum standards below:

- Always upgrade Node.js first
- Perform incremental updates
- Use the official template to track progress
- Test early + often
- Document all changes
- Track compatibility + release notes

</details>

---

## Dependency Upgrade Template

---

This template is not mandatory, but meant to help guide you on your journey of updating packages. A good reference to use if you are unsure of steps to take or what you are looking for. You can download the Google Doc and fill it out locally or just use it as reference, you’re choice.

<details>
<summary><strong>Click to Expand Template</strong></summary>
<br />

## **Package / Dependency Upgrade Template**
https://docs.google.com/document/d/1COc9Xr2deF32-Mz9V9qaf0S022Z4OP-AjcDft69G4pU/edit?usp=sharing

</details>

---

## Best Practices

<details>
<summary><strong>General Dependency Management Rules</strong></summary>
<br />

### 1. Understanding Version Symbols in `package.json`

When managing packages, these symbols control how much flexibility npm has when installing versions:

| Symbol | Meaning | Example Installs | Use Case |
|---|---|---|---|
| `^` | Allows **minor & patch updates** automatically | `^4.17.0` → `4.18.x`, `4.19.x` | Default for most development — keeps packages modern |
| `~` | Allows **patch updates only**, no minor upgrades | `~4.17.0` → `4.17.1`, `4.17.2` | When you want stability, but still want bugfix releases |
| *(No symbol — pinned version)* | Version is **fully locked** — no updates unless manually changed | `4.17.0` stays **exactly** `4.17.0` | Best for debugging, migrations, high-risk upgrades |

#### Interpretation Summary

| Stability | Flexibility | Symbol |
|---|---|---|
| Most stable — **never auto updates** | Manual upgrades only | **No symbol / pinned** |
| Safe-ish — **only patch fixes** | No new features | `~` |
| Most flexible — **minor + patch auto updates** | Feature updates included | `^` |

#### Recommendation  
Use `^` during normal development.  
Use `~` when risk of breaking changes increases.  
Use *no symbol* when debugging, refactoring, or locking down a production build.

---

### 2. Consistency Across Teams

- All developers must use same Node.js LTS
- Changelogs must reflect version history
- PRs should be clear + upgrade-focused

---

### 3. Communication

- Create **one PR per upgrade or small group upgrade**
- Include summary, changed packages, test results, and expected impact
- Reference relevant release notes

</details>

---

## Handling Issues & Compatibility

<details>
<summary><strong>When Updates Break the Build</strong></summary>
<br />

1. Run tests immediately after each upgrade
2. Check peer-dependency compatibility
3. Revert if unresolved within reasonable timeframe
4. Document fallbacks + retry later with more data

</details>

---

## Updating Change Log

<details>
<summary><strong>Version Tracking & Release Notes</strong></summary>
<br />

1. Document all changes at end of each sprint  
2. Include version jumps, conflicts & resolutions  
3. Use GitHub Release automations when possible  
   https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes

</details>

---
