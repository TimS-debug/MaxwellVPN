# Security Policy

## 1. Purpose

This document describes the security principles and requirements of MaxwellVPN.

Security is a core requirement for authentication, user data, device management, subscription management, Telegram integration, and VPN infrastructure.

MaxwellVPN is under active development. The requirements below describe the intended security design and do not imply that every feature has already been implemented or audited.

## 2. Secrets Management

The following information must never be committed to the repository:

- Telegram Bot tokens.
- API keys.
- Database passwords.
- VPN private keys.
- SSH private keys.
- Payment provider secrets.
- Production environment variables.
- TLS private keys and certificates.

Secrets must be stored in environment variables or an appropriate secrets manager.

The `.env` file must be excluded from Git.

The repository may contain `.env.example` with placeholder values only.

## 3. Authentication

- Passwords must never be stored in plain text.
- Use a modern password hashing algorithm such as Argon2id.
- Access tokens must have limited lifetimes.
- Refresh tokens must be protected and revocable.
- Authentication endpoints must be rate-limited.
- Administrative accounts should use multi-factor authentication.

## 4. Telegram Security

Telegram Bot tokens must remain on the backend.

The Telegram Mini App must not be trusted to authenticate users independently.

The backend must:

- Validate Telegram Mini App `initData` signatures.
- Check the timestamp and reject outdated authentication data.
- Never trust user identity fields supplied separately by the frontend.
- Protect webhook endpoints with a secret.
- Avoid exposing internal administrative methods through the bot.

## 5. Payment Security

Payment notifications must be verified by the backend.

Requirements:

- Verify provider signatures.
- Validate payment amounts and currencies.
- Use idempotency to prevent duplicate processing.
- Do not activate subscriptions based only on frontend messages.
- Never store card numbers, CVV codes, or payment passwords.
- Record payment status changes for auditing.

Real payment processing must be reviewed before production use.

## 6. VPN Infrastructure

- VPN nodes must not be directly controlled by frontend clients.
- VPN Manager must expose only authorized management operations.
- Apply least-privilege access.
- Restrict communication between Backend and VPN Manager.
- Do not expose unrestricted server administration interfaces.
- Keep server credentials and private keys outside the repository.
- Prefer client-side generation and storage of client private keys.

## 7. API Security

- Use HTTPS for production communication.
- Validate all incoming data.
- Apply rate limits to sensitive endpoints.
- Use role-based access control.
- Protect administrative routes.
- Avoid exposing internal errors and infrastructure details.
- Keep dependencies updated.

## 8. Database Security

- Restrict database access to authorized services.
- Use separate credentials for different environments.
- Encrypt backups.
- Restrict access to production backups.
- Avoid storing unnecessary personal information.
- Never include passwords, tokens, or private keys in database logs.

## 9. Logging and Monitoring

Logs must not contain:

- Passwords.
- Authentication tokens.
- Private keys.
- Bot tokens.
- Payment secrets.
- Full payment credentials.

Logging should collect only the operational information required for security, troubleshooting, and service reliability.

Data retention periods must be documented before production deployment.

## 10. Incident Response

If a security incident occurs:

1. Identify the affected component.
2. Restrict compromised access.
3. Revoke exposed tokens and credentials.
4. Review relevant logs.
5. Restore affected services when safe.
6. Document the incident.
7. Apply corrective measures.

## 11. Security Reporting

Security vulnerabilities should be reported privately to the project maintainers.

Do not publish unpatched vulnerabilities containing sensitive technical details.

## 12. Security Status

MaxwellVPN is an early-stage project.

No production security certification or independent security audit is currently claimed.
