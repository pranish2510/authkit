# AuthKit

**AuthKit** is a multi-tenant authentication service built with **Node.js, Express, and MongoDB**. It provides reusable authentication infrastructure that applications can integrate with, including password-based authentication, email verification and account recovery, refresh-session management, application-scoped identities, API keys, role-based access control, and audit logging.

The project was built to explore how authentication systems work beyond a basic email-and-password check, with a focus on secure token handling, session lifecycle management, and practical backend engineering.

## Features

### Authentication and account security

- User registration and password-based login
- Password hashing with bcrypt
- Email verification and account recovery flows
- Short-lived JWT access tokens
- Refresh-token rotation and session management
- Logout, logout-all, and session revocation
- Refresh-token reuse detection and token-family revocation
- Role-based access control (RBAC)

### Multi-tenant platform

- Application-scoped user identities
- Hashed application API keys
- Tenant-aware authentication flows
- Audit records for security-relevant activity

### Developer experience

- REST API built with Express
- MongoDB persistence with Mongoose
- Request validation and centralized error handling
- OpenAPI documentation
- Docker packaging with Docker Compose
- Automated checks through CI

## Authentication flow

The diagram below gives a high-level view of the login process, token issuance, refresh-token rotation, session management, and key security controls.

![AuthKit authentication flow](docs/authkit-authentication-flow.png)

## Architecture

```mermaid
flowchart LR
  Client[Browser / API Client] -->|Bearer access token| API[Express API]
  Client -->|HttpOnly refresh cookie + CSRF protection| API
  API --> Users[(Users)]
  API --> Sessions[(Refresh sessions)]
  API --> Apps[(Applications / API keys)]
  API --> Audit[(Audit logs)]
```

## Quick start

### Prerequisites

- Node.js and npm
- A MongoDB database (local MongoDB or MongoDB Atlas)

### Setup

1. Clone the repository and move into the project directory.
2. Copy `.env.example` to `.env`.
3. Set the required environment variables, including `MONGO_URI` and a long, random `JWT_ACCESS_SECRET`.
4. Install dependencies:

   ```bash
   npm install
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

6. Open the API documentation at [http://localhost:5000/api/docs](http://localhost:5000/api/docs).

> Use the actual scripts and environment-variable names in `.env.example` as the source of truth if they differ from these defaults.

## Security notes

- Passwords and application secrets are not stored in plaintext.
- Refresh tokens are SHA-256 hashed before persistence.
- Refresh tokens are atomically consumed and rotated; reuse detection revokes the associated token family.
- Access tokens are short-lived JWTs.
- Password changes invalidate refresh sessions.
- Refresh cookies use the `HttpOnly` attribute. Production deployments should use HTTPS and secure cookie settings.
- `DEV_EXPOSE_EMAIL_TOKENS=true` is intended only for local testing and must never be enabled in production.
- If an existing database still has the old unique `email_1` index, that index must be deliberately migrated before application-scoped duplicate email addresses are supported. Back up the database before changing indexes.

## Run with Docker

Build and start the services locally:

```bash
docker compose up --build
```

## Deployment

For a Render or Railway deployment:

1. Configure the service to run `npm start`.
2. Set the environment variables documented in `.env.example`.
3. Configure `CLIENT_URL` to match the deployed frontend origin.
4. Use HTTPS so refresh cookies can be sent with secure settings.
5. Keep development-only settings, especially `DEV_EXPOSE_EMAIL_TOKENS`, disabled in production.

## Project status

AuthKit is an evolving project. The repository includes backend authentication and session functionality, platform-level features, API documentation, container packaging, and CI checks. The browser client and deployment setup may continue to evolve as the project develops.

## Tech stack

- **Runtime:** Node.js
- **Backend:** Express.js
- **Database:** MongoDB, Mongoose
- **Authentication:** JWT, bcrypt, refresh-token rotation
- **API documentation:** OpenAPI
- **Testing:** automated checks and Postman-based manual API testing
- **Containerization:** Docker, Docker Compose

---

Built as a hands-on project to understand and implement authentication infrastructure from the ground up.

Google OAuth configuration is documented in [docs/google-oauth.md](docs/google-oauth.md).
