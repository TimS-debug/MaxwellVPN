# MaxwellVPN Database Design

## 1. Overview

MaxwellVPN uses PostgreSQL as its primary relational database.

The database stores information about users, devices, VPN servers, connections, subscriptions and administrative actions.

## 2. Database Tables

### 2.1 users

Stores registered user accounts.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| email | VARCHAR(255) | Unique email |
| password_hash | TEXT | Hashed password |
| status | VARCHAR(20) | Account status |
| created_at | TIMESTAMPTZ | Registration date |
| updated_at | TIMESTAMPTZ | Last update |

Possible statuses:
- active
- suspended
- deleted

### 2.2 devices

Stores devices registered by users.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Owner |
| name | VARCHAR(100) | Device name |
| public_key | TEXT | WireGuard public key |
| status | VARCHAR(20) | Device status |
| created_at | TIMESTAMPTZ | Registration date |
| last_seen_at | TIMESTAMPTZ | Last activity |

Each device belongs to one user.

Private keys must remain on the client device and must never be stored in this database.

### 2.3 servers

Stores VPN server information.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(100) | Server name |
| location | VARCHAR(100) | Server location |
| endpoint | VARCHAR(255) | Public endpoint |
| status | VARCHAR(20) | Server status |
| created_at | TIMESTAMPTZ | Registration date |

Possible statuses:
- online
- offline
- maintenance

Server credentials and private keys must not be stored in ordinary database records.

### 2.4 vpn_peers

Connects registered devices to VPN servers.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| device_id | UUID | Device reference |
| server_id | UUID | Server reference |
| assigned_ip | INET | Assigned VPN address |
| status | VARCHAR(20) | Peer status |
| created_at | TIMESTAMPTZ | Creation date |

A device can have connections to multiple servers.

Each peer belongs to one device and one server.

### 2.5 plans

Stores available subscription plans.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(100) | Plan name |
| duration_days | INTEGER | Duration |
| device_limit | INTEGER | Maximum devices |
| is_active | BOOLEAN | Availability |

### 2.6 subscriptions

Stores user subscription records.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | User reference |
| plan_id | UUID | Plan reference |
| starts_at | TIMESTAMPTZ | Start date |
| expires_at | TIMESTAMPTZ | Expiration date |
| status | VARCHAR(20) | Subscription status |

Possible statuses:
- pending
- active
- expired
- cancelled

### 2.7 payments

Stores payment transaction metadata.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | User reference |
| amount_minor | BIGINT | Amount in minor currency units |
| currency | CHAR(3) | ISO currency code |
| provider | VARCHAR(50) | Payment provider |
| provider_reference | VARCHAR(255) | External transaction ID |
| status | VARCHAR(20) | Payment status |
| created_at | TIMESTAMPTZ | Creation date |

Do not store bank card numbers, CVV codes or payment passwords.

Payment processing will be implemented only after selecting a suitable provider and reviewing applicable legal requirements.

### 2.8 audit_logs

Stores important administrative and security events.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| actor_id | UUID | User or administrator |
| action | VARCHAR(100) | Event name |
| details | JSONB | Non-sensitive event metadata |
| created_at | TIMESTAMPTZ | Event date |

Do not store passwords, private keys or authentication tokens in audit logs.

## 3. Relationships

- One user can own multiple devices.
- One device can have multiple VPN peers.
- One server can host multiple VPN peers.
- One user can have multiple subscription records.
- One plan can be associated with multiple subscriptions.
- One user can have multiple payment records.

## 4. Database Requirements

- Use UUID primary keys.
- Use foreign key constraints.
- Add indexes to frequently queried columns.
- Use unique constraints for email addresses and server peer identifiers.
- Use transactions for operations that modify related records.
- Store timestamps in UTC using TIMESTAMPTZ.
- Validate all input in the Backend.

## 5. Security

- Never store plaintext passwords.
- Store password hashes using a modern password hashing algorithm.
- Never store client private keys.
- Restrict database access to authorized services.
- Keep database credentials outside the repository.
- Back up the database securely.
- Define a retention policy for audit records.

## 6. Development Status

**Current stage:** Database schema planning.

The final PostgreSQL migrations and constraints will be implemented during backend development.
