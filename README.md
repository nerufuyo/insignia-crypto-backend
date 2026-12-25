<img src=".github/banner.jpg" alt="Insignia Crypto API: a ledger page listing its seven routes, two of which move money" width="100%">

# Insignia Crypto API

A small wallet API: register, top up, send money to another user and see who moves the most. It has seven routes, and two of them change a balance:

| Route | Your balance | Notes |
|---|---:|---|
| `POST /register` | starts at 0 | `username` and `password` in, token out |
| `POST /login` | | The same token again |
| `GET /balance` | | |
| `POST /balance/topup` | **+ amount** | At most 10,000,000 at a time |
| `POST /transfer` | **- amount** | `to_username` gets it. Not to yourself |
| `GET /transactions/user/top` | | Your 10 largest transfers, outgoing ones negative |
| `GET /transactions/top-users` | | The 10 users who sent the most |

Everything below the first two wants `Authorization: Bearer <token>`. Swagger UI is at `/api`.

It is NestJS with Prisma and PostgreSQL. Balances are simulated, with no blockchain and no real currency, so don't put real money behind it. The web app is [insignia-crypto-frontend](https://github.com/nerufuyo/insignia-crypto-frontend).

## Opening the books

Node 20 and PostgreSQL, then:

```sh
npm install
cp .env.example .env                  # set DATABASE_URL
npx prisma migrate dev --name init    # creates the tables
npm run start:dev                     # http://localhost:3000
```

- A fresh clone has no migrations because `prisma/migrations` is git-ignored. The third line makes one
- The frontend expects port 3001, so set `PORT=3001` if you run both
- With Docker: `docker compose up -d --build`, then once `docker compose exec app npx prisma db push`

`npm test` runs the unit tests. `npm run test:e2e` needs the database.

## Before you build on it

- Amounts are stored as floats
- The balance is checked before the transfer transaction starts, so two transfers at the same moment can overdraw
- Tokens never expire

Longer reading: [ARCHITECTURE.md](ARCHITECTURE.md), [SECURITY.md](SECURITY.md), [documentation/DEPLOYMENT.md](documentation/DEPLOYMENT.md).

This project is MIT licensed.
