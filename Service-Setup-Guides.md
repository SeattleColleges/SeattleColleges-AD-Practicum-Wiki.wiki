# Service Setup Guides

This page provides step-by-step guides for setting up external services and integrations used in our projects. Each guide includes detailed instructions with screenshots to help you configure these services correctly.

---

## 📦 Amazon S3 Bucket Setup & Environment Configuration

Amazon S3 (Simple Storage Service) is used for cloud storage of files, assets, and backups in our applications.

### What This Guide Covers:
- Creating an S3 bucket in AWS
- Configuring bucket permissions and policies
- Setting up environment variables for your application
- Security best practices for S3 access

### Setup Instructions:

> **PDF Version:** [S3 Bucket Setup & env Config.pdf](./docs/S3%20Bucket%20Setup%20&%20env%20Config.pdf)

---

## 📧 SendGrid Email Service Setup

SendGrid is our email delivery service for sending transactional emails, notifications, and other automated communications.

### What This Guide Covers:
- Creating a SendGrid account
- Generating and managing API keys
- Configuring sender authentication
- Integrating SendGrid with your application
- Testing email delivery

### Setup Instructions:

> **PDF Version:** [SendGrid Setup.pdf](./docs/SendGrid%20Setup.pdf)

---

## 🔐 Security Reminders

When working with these services, remember:

- **Never commit API keys or credentials** to your repository
- Store all secrets in `.env` files (and add `.env` to `.gitignore`)
- Use environment variables for all sensitive configuration
- Rotate API keys regularly and when team members leave
- Follow the principle of least privilege when setting permissions

For more information on managing secrets securely, see the **[API Keys & Secrets](api-keys-and-secrets)** guide.

---

## ❓ Need Help?

If you encounter issues during setup:
1. Check the specific guide's troubleshooting section
2. Ask in the team Slack channel
3. Reach out to your PM or peer engineers
4. Check the **[FAQ](FAQ)** for common questions
