# Architecture

## Status

This document describes the planned architecture. It is not a production deployment specification.

## High-level components

- **Frontend** — React web dashboard. Communicates only with the Backend API.
- **Backend API** — Python/FastAPI service responsible for authentication, users, devices, plans, and orchestration requests.
- **Database** — PostgreSQL stores application records and operational metadata.
- **VPN Manager** — a narrowly scoped service responsible for applying approved peer changes on VPN nodes.
- **VPN Nodes** — Debian-based hosts running WireGuard.
- **Monitoring** — health checks, service metrics, and operational alerts.

## Request flow

1. A user signs in through the Frontend.
2. The Frontend sends authenticated requests to the Backend API over HTTPS.
3. The Backend validates permissions and records the requested operation.
4. For VPN changes, the Backend sends a limited, authenticated request to the VPN Manager.
5. The VPN Manager validates the request and applies the permitted change on its local node.
6. Status is returned to the Backend and shown in the dashboard.

## Trust boundaries

- The browser must never receive server administration credentials.
- The Backend must not expose arbitrary shell execution.
- VPN Manager must accept only authenticated, narrowly defined operations.
- VPN nodes should not expose management interfaces publicly.
- Secrets must be supplied through secure runtime configuration, not committed to Git.

## Initial deployment shape

Development begins with local services and a single test VPN node. Multi-region orchestration, billing, and high availability are later milestones.
