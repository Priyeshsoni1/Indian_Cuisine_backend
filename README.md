# Indian Cuisine API

A REST API for exploring Indian dishes: browse, search, get suggestions while typing, and find out what you can cook with the ingredients you have.

**Stack:** TypeScript, Node.js, Express 5, Prisma, PostgreSQL (Neon)

## API

| Endpoint | Purpose |
| --- | --- |
| `GET /api/dishes?pageIndex=0&pageSize=10` | List dishes, page by page |
| `GET /api/dishes/suggest?q=dosa` | Search suggestions |
| `GET /api/dishes/:id` | One dish |
| `POST /api/dishes/possible` | Dishes you can make from a list of ingredients |
| `POST /api/dishes/create` | Add a dish |

The full contract is in [openapi.yaml](openapi.yaml).

## Structure

Requests go through `routes`, then `controllers` (HTTP only), then `services` (logic and Prisma queries). The data model is in [prisma/schema.prisma](prisma/schema.prisma), and the seed script loads the dishes from a CSV file.

## Run it locally

```bash
npm install
npx prisma db push    # needs DATABASE_URL in .env
npm run seed
npm run dev           # http://localhost:4000/api/dishes
```
