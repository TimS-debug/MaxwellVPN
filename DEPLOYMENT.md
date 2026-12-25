# Deployment Guide

## 1. Purpose

This document describes the planned deployment architecture for MaxwellVPN.

Production deployment is not yet implemented.

## 2. Infrastructure Components

The planned deployment consists of:

- Backend API.
- PostgreSQL database.
- Telegram Bot.
- Telegram Mini App frontend.
- VPN Manager.
- One or more WireGuard nodes.
- HTTPS reverse proxy.
- Monitoring services.

## 3. Environment Separation

MaxwellVPN should use separate environments:

| Environment | Purpose |
|---|---|
| Development | Local development and testing |
| Staging | Pre-production testing |
| Production | Public service |

Credentials must never be shared between environments.

## 4. Server Requirements

Infrastructure selection should consider:

- Supported Linux distribution.
- Administrative access.
- Available memory and storage.
- Network bandwidth.
- Public IP availability.
- Firewall configuration.
- Provider policies.
- Backup capabilities.

Actual requirements depend on the number of users and enabled services.

## 5. Network Architecture

The intended communication model:

```text
Telegram Users
      |
      v
Telegram Bot / Mini App
      |
      v
HTTPS Reverse Proxy
      |
      v
Backend API
      |
      +------ PostgreSQL
      |
      +------ VPN Manager
                   |
                   v
             WireGuard Nodes
```

The database and internal management interfaces must not be publicly exposed.

## 6. HTTPS

Production web services must use HTTPS.

TLS certificates must be stored securely and renewed automatically where supported.

Private certificate keys must never be committed to Git.

## 7. Database

Production database deployment must include:

- Restricted network access.
- Strong credentials.
- Automated backups.
- Backup encryption.
- Restore testing.
- Database migration management.

## 8. VPN Nodes

WireGuard nodes must be managed through authorized infrastructure operations.

VPN Manager must validate requests and restrict operations to explicitly permitted actions.

## 9. Monitoring

Planned monitoring areas:

- API availability.
- Database availability.
- VPN node availability.
- Resource usage.
- Application errors.
- Background job failures.

## 10. Deployment Checklist

- [ ] Review environment variables.
- [ ] Verify network restrictions.
- [ ] Configure HTTPS.
- [ ] Configure database backups.
- [ ] Configure monitoring.
- [ ] Review service permissions.
- [ ] Test recovery procedures.
- [ ] Verify that no development credentials are used.

## 11. Deployment Status

Production deployment instructions will be expanded after the first working version of the backend and VPN Manager is implemented.
