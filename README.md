# Task Management System

A REST API for personal task management, built with NestJS, TypeORM, and PostgreSQL. Each user signs in with JWT and works only with their own tasks.

A Vue.js client for this API lives in [Task-Management-Frontend](https://github.com/hebaskhail/Task-Management-Frontend).

## Features

- JWT authentication with a global guard; routes are private unless marked `@Public()`
- Task CRUD scoped to the signed-in user
- Pagination and filtering by status on the task list
- Task priority (`Low`, `Medium`, `High`) and status (`Pending`, `Completed`)
- Request validation with `class-validator`
- Global exception filter and response transform interceptor for a consistent response shape

## Tech stack

NestJS, TypeScript, TypeORM, PostgreSQL, JWT, bcrypt, Jest

## Getting started

### Prerequisites

- Node.js 18 or later
- A running PostgreSQL instance

### Installation

```bash
npm install
```

### Environment variables

Create a `.env` file in the project root:

| Variable | Description |
| --- | --- |
| `PORT` | Port the API listens on (default `3000`) |
| `NODE_ENV` | Set to `development` to let TypeORM synchronize the schema |
| `DB_HOST` | PostgreSQL host |
| `DB_PORT` | PostgreSQL port |
| `DB_USERNAME` | Database user |
| `DB_PASSWORD` | Database password |
| `DB_NAME` | Database name |
| `DB_SSL` | Set to `true` to connect over SSL |
| `JWT_SECRET` | Secret used to sign access tokens |
| `JWT_EXPIRES_IN` | Token lifetime, for example `1d` |

### Running

```bash
# development with watch mode
npm run start:dev

# production
npm run build
npm run start:prod
```

## API overview

All routes are prefixed with `/api` and require a `Bearer` token unless noted.

| Method | Route | Description |
| --- | --- | --- |
| POST | `/auth/register` | Create an account (public) |
| POST | `/auth/login` | Log in and receive a token (public) |
| GET | `/users/profile` | Get the signed-in user's profile |
| POST | `/tasks` | Create a task |
| GET | `/tasks` | List tasks; supports `page`, `limit` (max 50), and `status` |
| GET | `/tasks/:id` | Get one task |
| PUT | `/tasks/:id` | Update a task |
| PUT | `/tasks/mark-completed/:id` | Mark a task as completed |
| DELETE | `/tasks/:id` | Delete a task |

## Project structure

```
src/
├── auth/      registration and login
├── tasks/     task entity, DTOs, controller, service
├── users/     user entity, DTOs, controller, service
├── common/    guards, decorators, filters, interceptors, base entity
└── config/    database configuration
```

## Tests

```bash
npm run test       # unit tests
npm run test:e2e   # end-to-end tests
```
