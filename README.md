# /ARGUMENT

**BOROVY is a workforce platform for rotational-shift hiring.**

Workers discover vacancies and track applications. Managers register referrals with promo codes and follow the hiring pipeline. Administrators oversee users, vacancies, permissions and activity. The project is currently paused.

![BOROVY workforce platform interface](https://github.com/user-attachments/assets/50456e01-5eee-47ae-8ffe-9e61116a92d4)

## Engineering scope

| Area | Implementation |
| --- | --- |
| Product workflows | Authentication, vacancies, applications, promo codes, and administration |
| Roles | Worker, manager, and administrator |
| Data model | Six relational models: users, enterprises, jobs, applications, promo codes, and promo registrations |
| Backend | NestJS 10, TypeScript, PostgreSQL, Prisma, JWT, Swagger, and Nodemailer |
| Frontend | Next.js 15, React 19, TypeScript, and Tailwind CSS |

The [Prisma schema](backend/prisma/schema.prisma) defines the relationships and application states. The [NestJS module](backend/src/app.module.ts) shows how the API is composed. Delivery also covered database migrations and deployment configuration.

## Local development

Use Node.js 22, npm, and a dedicated local PostgreSQL database. In `backend/.env`, set:

```dotenv
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/argument
JWT_SECRET=replace-with-a-random-secret
PORT=3001
```

From the repository root:

```bash
cd backend
npm ci
npm run prisma:generate
npx prisma migrate deploy
npm run start:dev
```

The API listens on [localhost:3001](http://localhost:3001). Open [Swagger](http://localhost:3001/api/docs) for the route reference. See the [frontend README](frontend/README.md) to start the web application in a second terminal.

<details>
<summary>More interface screenshots</summary>

![BOROVY interface screenshot 2](https://github.com/user-attachments/assets/cbef87d7-9198-4165-a77c-f6a733ff615e)
![BOROVY interface screenshot 3](https://github.com/user-attachments/assets/54bdb493-e7ea-4af0-81cb-27e369d22c0e)

</details>

