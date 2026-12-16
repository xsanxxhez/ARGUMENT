# /ARGUMENT frontend

The Next.js 15 and React 19 web client for [BOROVY](../README.md), a hiring platform for rotational-shift workers. It presents role-specific workflows for vacancies, applications, promo-code referrals, and administration.

## Run locally

Start the [NestJS backend](../README.md#local-development) first. Then, from the `frontend` directory with Node.js 22 and npm:

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The [API client](src/lib/api.ts) defaults to `http://localhost:3001`. For a different backend, set `NEXT_PUBLIC_API_URL` in `frontend/.env.local` before starting Next.js.

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:3001
```

Run `npm run build` for a production build and `npm start` to serve it locally.

