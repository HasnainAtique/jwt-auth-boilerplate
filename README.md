# JWT Auth Boilerplate

Production-ready authentication boilerplate built with **NestJS**, **PostgreSQL**, and **HTTP-only cookies** with refresh token rotation.

## Features

- JWT Access Token (15 min expiry) stored in HTTP-only cookie
- Refresh Token (7 days) with rotation on every use
- Bcrypt password hashing
- Class-validator DTOs
- `@CurrentUser()` custom decorator
- TypeORM + PostgreSQL
- CORS configured for frontend integration

## Tech Stack

- **NestJS** + **TypeScript**
- **PostgreSQL** + **TypeORM**
- **Passport JWT** (dual strategy)
- **cookie-parser**
- **class-validator** / **class-transformer**

## Project Structure

```
src/
├── auth/
│   ├── dto/
│   │   ├── register.dto.ts
│   │   └── login.dto.ts
│   ├── guards/
│   │   ├── jwt-auth.guard.ts
│   │   └── jwt-refresh.guard.ts
│   ├── strategies/
│   │   ├── jwt.strategy.ts
│   │   └── jwt-refresh.strategy.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   └── auth.module.ts
├── users/
│   ├── user.entity.ts
│   ├── users.service.ts
│   └── users.module.ts
├── common/
│   └── decorators/
│       └── current-user.decorator.ts
├── app.module.ts
└── main.ts
```

## Setup

**1. Clone & install**
```bash
git clone https://github.com/your-username/jwt-auth-boilerplate.git
cd jwt-auth-boilerplate
npm install
```

**2. Configure environment**
```bash
cp .env.example .env
# Fill in your database credentials and JWT secrets
```

**3. Run**
```bash
npm run start:dev
```

## API Endpoints

| Method | Endpoint        | Auth Required | Description              |
|--------|-----------------|---------------|--------------------------|
| POST   | /auth/register  | No            | Register new user        |
| POST   | /auth/login     | No            | Login and get tokens     |
| POST   | /auth/logout    | Yes           | Logout and clear cookies |
| POST   | /auth/refresh   | Refresh token | Rotate tokens            |
| GET    | /auth/me        | Yes           | Get current user         |

## How Token Rotation Works

```
Login
  → access_token (15m) + refresh_token (7d) stored in HTTP-only cookies

Access token expires
  → POST /auth/refresh
  → Old refresh token verified
  → New access_token + refresh_token issued
  → Old refresh token invalidated in DB

Logout
  → refresh_token removed from DB
  → Both cookies cleared
```

## Environment Variables

| Variable               | Description                    |
|------------------------|--------------------------------|
| DB_HOST                | PostgreSQL host                |
| DB_PORT                | PostgreSQL port (default 5432) |
| DB_USERNAME            | Database username              |
| DB_PASSWORD            | Database password              |
| DB_NAME                | Database name                  |
| JWT_ACCESS_SECRET      | Secret for access tokens       |
| JWT_REFRESH_SECRET     | Secret for refresh tokens      |
| JWT_ACCESS_EXPIRES_IN  | Access token expiry (e.g. 15m) |
| JWT_REFRESH_EXPIRES_IN | Refresh token expiry (e.g. 7d) |
| PORT                   | App port (default 3000)        |

## License

MIT
