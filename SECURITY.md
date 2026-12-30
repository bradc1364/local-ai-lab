# Security and safe publishing

This project is intended as a local learning environment, not a hardened production service.

## Network exposure

- Do not expose Ollama, Open WebUI or n8n directly to the public internet without a deliberate security design.
- Prefer local access or a properly secured private network/VPN.
- Review VirtualBox port forwarding and firewall rules.
- Keep Ubuntu, Docker images and applications updated.

## Credentials and secrets

- Never commit real `.env` files, passwords, API keys, tokens, encryption keys or credentials.
- Keep n8n encryption keys and credentials private.
- Use `.gitignore` to prevent accidental secret uploads.
- If a secret is accidentally published, revoke or rotate it; deleting the visible file alone may not remove it from Git history.

## Screenshots

Before publishing, inspect every screenshot. Blur or crop:
- passwords and tokens
- email addresses and personal names where unnecessary
- private IP addresses or hostnames if you do not want them public
- browser tabs or notifications containing personal information
- credential fields and environment variables

## Scope

This project is a personal lab. It is not a security certification, penetration test, or guarantee that the services are safe for production use.
