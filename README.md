# Securing My Cloud Workflow: Secrets Cleanup & Leak Prevention

## The problem
While reviewing my cloud projects, I found sensitive files stored in Google Drive:
a GitHub personal access token, multiple copies of an AWS EC2 SSH key (.pem),
and Terraform state files (which can hold secrets in plain text).
Anyone with access to that folder could have pushed code as me or accessed my servers.

## What I did to fix it
- Revoked the exposed GitHub token and removed it from Drive
- Deleted all .pem copies and old Terraform state files from Drive
- Confirmed the related AWS resources were already destroyed

## How I prevent it now
- **Global .gitignore** blocks *.pem, *.tfstate, .env, tokens, and credentials in every repo
- **gitleaks pre-commit hook** scans every commit and blocks secrets before they leave my machine
  (I tested this with a fake GitHub token: commit was blocked, "leaks found: 1")
- **GitHub push protection** was already enabled as a second safety net
- **2FA** on GitHub (Google Authenticator), recovery codes stored in Bitwarden and offline
- **AWS** root MFA enabled and a budget alert to catch unexpected usage

## What I learned
- Secrets don't belong in synced folders or repos, only on my machine or in a password manager
- Terraform state needs a secure remote backend (encrypted, versioned S3)
- Prevention beats cleanup: automate the check so it doesn't rely on memory

![gitleaks blocking a commit](gitleaks-blocked.png)
