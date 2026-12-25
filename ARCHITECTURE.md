# MaxwellVPN Architecture

## 1. Overview

MaxwellVPN is a modular VPN platform designed to manage users, devices, VPN servers and connections through a centralized management system.

The platform consists of several independent components communicating through secure APIs.

## 2. System Components

### Frontend
- User registration and login.
- User dashboard.
- Device management.
- Subscription information.
- Connection status.

**Technology:** React.

### Backend
- User authentication and authorization.
- Device registration.
- VPN server management.
- Subscription management.
- API endpoints.
- Communication with VPN Manager.

**Technology:** Python, FastAPI.

### VPN Manager
- VPN node administration.
- WireGuard peer management.
- Device connection configuration.
- VPN node status monitoring.

The VPN Manager must expose only restricted management operations.

### Database
Stores:
- Users.
- Devices.
- VPN servers.
- VPN peers.
- Subscription records.
- Audit logs.

**Technology:** PostgreSQL.

### Infrastructure
- Debian-based servers.
- WireGuard VPN nodes.
- Docker services.
- HTTPS configuration.
- Monitoring.

## 3. Architecture Diagram

```text
              USER
               |
               v
          REACT FRONTEND
               |
             HTTPS
               |
               v
          FASTAPI BACKEND
               |
       +-------+-------+
       |               |
       v               v
  POSTGRESQL       VPN MANAGER
                       |
                       v
                 WIREGUARD NODES
                  /     |     \
                 v      v      v
              NODE 1 NODE 2 NODE 3
```

## 4. Communication

- Frontend communicates with Backend through HTTPS APIs.
- Backend communicates with PostgreSQL.
- Backend communicates with VPN Manager through a restricted management interface.
- VPN Manager controls authorized WireGuard operations.
- VPN nodes provide VPN connectivity to registered devices.

## 5. Security Principles

- HTTPS for external API communication.
- Secure password hashing.
- Role-based access control.
- Private keys must not be stored in the public repository.
- Backend must validate every management request.
- VPN Manager must not expose unrestricted administrative access.
- Sensitive configuration must be stored outside source control.

## 6. Scalability

The architecture is designed to support multiple VPN nodes.

Additional nodes can be registered without changing the frontend architecture.

The backend acts as the central management layer.

## 7. Development Status

**Current stage:** Architecture planning.

Production deployment and public service availability are not yet implemented.
