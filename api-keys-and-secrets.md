# API Keys & Secrets

Proper management of API keys, tokens, and other sensitive credentials is critical for maintaining the security of our applications and preventing unauthorized access to services.

---

## 🚨 Golden Rules

**NEVER** commit secrets to any repository. This includes:
- API keys and tokens
- Database passwords
- OAuth client secrets
- Private keys
- Environment-specific credentials
- Service account tokens

---

## 🔐 How to Manage Secrets Securely

### 1. Use Environment Variables

Store all sensitive configuration in environment variables, not in your code.

**Example:**
```javascript
// ❌ BAD - Never do this
const apiKey = "sk_live_51J3K2L4M5N6O7P8Q9R0S1T2";

// ✅ GOOD - Use environment variables
const apiKey = process.env.SENDGRID_API_KEY;
```

### 2. Use `.env` Files Locally

Create a `.env` file in your project root to store environment variables during development.

**Example `.env` file:**
```
SENDGRID_API_KEY=your_api_key_here
AWS_ACCESS_KEY_ID=your_access_key_here
AWS_SECRET_ACCESS_KEY=your_secret_key_here
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
```

**Important:** Always add `.env` to your `.gitignore` file!

```gitignore
# .gitignore
.env
.env.local
.env.*.local
```

### 3. Provide a `.env.example` Template

Create a `.env.example` file (without actual secrets) to document required environment variables.

**Example `.env.example` file:**
```
SENDGRID_API_KEY=your_sendgrid_api_key
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
```

Commit this file to the repository so other developers know what variables are needed.

---

## 🔄 Rotating API Keys

API keys should be rotated regularly and immediately when:
- A team member with access leaves the team
- A key may have been exposed or committed to a repository
- You suspect unauthorized access
- As part of regular security maintenance (quarterly recommended)

### How to Rotate a Key:
1. Generate a new key in the service provider's dashboard
2. Update the key in all environments (development, staging, production)
3. Test to ensure the new key works
4. Revoke/delete the old key
5. Notify team members of the change

---

## 📦 Service-Specific Setup Guides

For detailed instructions on obtaining and configuring API keys for specific services:

➡️ **[Service Setup Guides](Service-Setup-Guides)**

Available guides include:
- **SendGrid** – Email service API key generation and configuration
- **Amazon S3** – AWS credentials and bucket configuration

---

## 🛡️ Production Secrets

For production environments, secrets should be stored in:
- **GitHub Secrets** (for GitHub Actions)
- **Cloud provider secret managers** (e.g., AWS Secrets Manager, Azure Key Vault)
- **Platform-specific environment variables** (e.g., Heroku Config Vars, Vercel Environment Variables)

Never store production secrets in `.env` files or in any location that could be committed to version control.

---

## ⚠️ What to Do If You Accidentally Commit a Secret

If you accidentally commit an API key or secret to a repository:

1. **Immediately rotate the key** – Generate a new one and revoke the old one
2. **Remove the secret from Git history** – Use tools like `git filter-branch` or BFG Repo-Cleaner
3. **Notify your team and PM** – Inform relevant stakeholders of the incident
4. **Audit access logs** – Check if the exposed key was used unauthorizedly

**Important:** Simply deleting the secret in a new commit is not enough – it remains in Git history.

---

## 📚 Additional Resources

- [GitHub: Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [OWASP: Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [Security Guidelines](Security-Guidelines) – General security best practices
