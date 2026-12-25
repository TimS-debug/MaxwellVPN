# MaxwellVPN API Documentation

## 1. Overview

MaxwellVPN Backend provides a REST API for communication between the platform components.

The API supports:
- User authentication.
- Telegram Bot integration.
- Telegram Mini App integration.
- Device management.
- VPN server management.
- Subscription management.
- Order management.
- Payment status processing.

**Base URL:** `/api/v1`

## 2. Authentication

The API supports two authentication methods:

### 2.1 Web Authentication

Used by web clients and other authorized applications.

- User registration.
- User login.
- Access token authentication.
- Token expiration and renewal.

Passwords must be securely hashed.

### 2.2 Telegram Authentication

Used by the Telegram Bot and Telegram Mini App.

The Backend must:
- Validate Telegram Mini App initialization data.
- Verify Telegram authentication signatures on the server.
- Check authentication timestamps.
- Reject invalid or expired authentication data.
- Never trust user IDs supplied without verification.

Telegram authentication must be handled by the Backend, not by the frontend alone.

## 3. Authentication Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register an account |
| POST | `/auth/login` | Login |
| POST | `/auth/refresh` | Refresh access token |
| POST | `/auth/telegram` | Authenticate through Telegram |
| GET | `/users/me` | Get current user |

## 4. Telegram Integration

### 4.1 Telegram Bot

The Telegram Bot is the main communication interface.

Planned features:
- Start command.
- User registration.
- Opening the Mini App.
- Displaying available plans.
- Viewing subscription status.
- Viewing connected devices.
- Customer support.
- Notifications about subscription expiration.

### 4.2 Telegram Mini App

The Mini App provides a graphical user interface inside Telegram.

Planned sections:
- Home dashboard.
- Available subscription plans.
- Orders.
- Payment status.
- Device management.
- VPN connection information.
- Account settings.
- Support.

The Mini App communicates with the Backend through HTTPS.

### 4.3 Telegram Webhook

The Backend receives Telegram Bot updates through a secure webhook.

Endpoint:

`POST /api/v1/telegram/webhook`

Webhook requirements:
- Validate the configured webhook secret.
- Process updates safely.
- Handle repeated updates without creating duplicate operations.
- Avoid exposing bot tokens in logs.
- Return appropriate HTTP responses.

## 5. Device Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/devices` | List user devices |
| POST | `/devices` | Register device |
| GET | `/devices/{id}` | Get device details |
| DELETE | `/devices/{id}` | Remove device |

Device ownership must be checked on every request.

## 6. VPN Server Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/servers` | List available servers |
| GET | `/servers/{id}` | Get server information |
| GET | `/servers/status` | Get server status |

Administrative operations must require additional authorization.

## 7. Subscription Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/plans` | List available plans |
| GET | `/subscriptions` | List user subscriptions |
| GET | `/subscriptions/current` | Get current subscription |

Subscription status must be determined by the Backend.

## 8. Orders

Orders represent user requests to purchase a subscription.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/orders` | Create an order |
| GET | `/orders` | List user orders |
| GET | `/orders/{id}` | Get order details |

Order statuses:
- pending
- awaiting_payment
- paid
- cancelled
- expired
- refunded

The Backend must validate order ownership and prevent duplicate processing.

## 9. Payments

Payment processing is separated from subscription management.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/payments/create` | Create payment request |
| GET | `/payments/{id}` | Get payment status |
| POST | `/payments/webhook` | Receive provider notification |

Requirements:
- Verify payment provider signatures.
- Never trust payment success reported by the frontend.
- Process provider notifications idempotently.
- Never store card numbers or CVV codes.
- Activate subscriptions only after verified payment confirmation.

Payment provider selection and commercial deployment require a separate legal and security review.

## 10. VPN Connection Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/connections` | Request a VPN connection |
| GET | `/connections` | List user connections |
| GET | `/connections/{id}` | Get connection status |
| DELETE | `/connections/{id}` | Revoke a connection |

The Backend communicates with VPN Manager through a restricted internal interface.

VPN configuration and key management must follow the security architecture.

## 11. Error Handling

API responses use standard HTTP status codes.

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Invalid request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not found |
| 409 | Conflict |
| 422 | Validation error |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

## 12. API Versioning

All public API endpoints use version prefixes.

Current version:

`/api/v1`

Future incompatible changes should use a new API version.

## 13. Development Status

**Current stage:** API planning.

Endpoints will be implemented incrementally during Backend development.
