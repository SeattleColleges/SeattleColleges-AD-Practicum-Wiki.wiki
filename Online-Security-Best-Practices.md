
This page provides personal and professional security guidelines for practicum students, engineers, and PMs.  
Unlike the *API Keys & Secrets* and *Dependency Management* pages, this document focuses on **human-focused security behavior**, workstation safety, identity protection, and safe collaboration habits.

These expectations apply to anyone contributing to repositories, project docs, or shared infrastructure.

---

## 🔐 Password Security & Identity Protection

<details>
<summary><strong>View Password & Account Guidelines</strong></summary>
<br />

### Requirements
- Use **strong, unique passwords** for every account (no reuse)
- Store passwords in a **password manager**
- Enable **MFA** with an authentication app, not SMS

### Recommended Resources
- Password Managers  
  1Password | Bitwarden | LastPass  
- Password Strength Tool  
  https://www.security.org/how-secure-is-my-password/  
- Breach Check  
  https://haveibeenpwned.com/

</details>

---

## 📲 Multi-Factor Authentication (MFA)

<details>
<summary><strong>See MFA Best Practices</strong></summary>
<br />

- MFA is required wherever available  
- Use **Authy** or **Okta Verify** instead of SMS

Reasoning:  
SMS can be intercepted or spoofed — authentication apps are safer.

</details>

---

## 📶 Safe Browsing & Internet Usage

<details>
<summary><strong>Expand Security While Browsing</strong></summary>
<br />

### Online Safety
- Check for **https://** + lock icon before logging in
- Avoid unknown links or email attachments
- Verify sender identity if a message feels urgent or suspicious

### Safer Browsers
- Brave  
- Firefox  

### Public Wi-Fi Rules
| Activity | Allowed? |
|---|---|
| Logging into GitHub / Firebase | ❌ No |
| Reading documentation | ✔ Yes |
| Sensitive work | ⚠ Only with VPN |

If public network must be used → connect through **NordVPN** or **ProtonVPN**

</details>

---

## 🛑 Phishing, Scam & Social Engineering Awareness

<details>
<summary><strong>Recognizing Attacks Before You Click</strong></summary>
<br />

- Be skeptical of urgent messages requesting account access or payment
- Confirm sender identity separately (Slack/Discord message works!)
- Never reveal passwords, 2FA codes, or private information via email

The most successful attacks are **confidence-based**, not technical.

</details>

---

## 🧰 Device & Workstation Security

<details>
<summary><strong>Protect Your Personal Development Machine</strong></summary>
<br />

### Machine Requirements
- Keep operating system updated
- Enable firewall & auto-patching
- Install antivirus (Bitdefender or Malwarebytes recommended)
- Use screen lock when away from your workstation

### Storage/Credential Safety
- Do not store `.env` or secrets in shared drive folders
- Avoid downloading dev tools from unverifiable websites
- Remove unused software or plugins

</details>

---

# 💻 Secure Software Development Behavior  

## 🔑 Secure Coding Practices

<details>
<summary><strong>Expand Developer Behavior Standards</strong></summary>
<br />

- Follow **OWASP Top 10** security patterns
- Validate and sanitize all external input
- Use parameterized queries to prevent SQL injection
- Prevent XSS by encoding/escaping user-provided content
- Hash sensitive values (bcrypt/Argon2) — never store plain text

Reference: https://owasp.org/www-project-top-ten/

</details>

---

## 🔒 Repository Hygiene

<details>
<summary><strong>Expand Version Control Security</strong></summary>
<br />

- Use **SSH keys** for secure Git authentication
- Sign commits with **GPG** when possible (especially PM/LE roles)
- Run secret scanning tools before PR submission *(See API page for secret handling)*

GPG Setup Guides:  
Mac — https://alexnorell.com/post/set-up-gpg/  
Linux — https://www.linuxbabe.com/security/a-practical-guide-to-gpg-part-1-generate-your-keypair  
Windows — https://www.git-tower.com/blog/setting-up-gpg-windows/  

</details>

---

# 🔭 Security for Project Managers / Leads

<details>
<summary><strong>View PM Security Responsibilities</strong></summary>
<br />

### RBAC / Access Expectations
- Give minimum required permissions — **least privilege**
- Remove access when a student leaves
- Audit access quarterly or at new term start

### Secure Collaboration
| Allowed | Not Allowed |
|---|---|
| Wiki pages, diagrams, onboarding docs | `.env`, tokens, passwords |
| Feature docs & schedules | User credentials or private financial info |

Encrypted Communication = Signal / Slack w/ MFA / ProtonMail

</details>

---

# 🔧 Tools & Resources (Non-overlapping content only)

<details>
<summary><strong>Security Tools You May Need</strong></summary>
<br />

### Browsers & VPNs
- Brave | Firefox
- NordVPN | ProtonVPN

### Antivirus
- Bitdefender  
- Malwarebytes  

### Security Training
- Cybrary — https://cybrary.it  
- Udemy Security Courses — https://udemy.com  
- NIST Cybersecurity Framework — https://nist.gov/cyberframework  

</details>

---

## 📜 Acronym Reference

| Term | Meaning |
|---|---|
| MFA | Multi-Factor Authentication |
| VPN | Virtual Private Network |
| GPG | Commit signing encryption |
| OWASP | Open Web App Security Project |
| RBAC | Role-Based Access Control |
| DLP | Data Loss Prevention (handled elsewhere) |

---

