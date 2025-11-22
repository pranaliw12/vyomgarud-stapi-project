# strapi-nextjs-blog (starter)

This archive contains a minimal starter for a blog using **Strapi (cms files)** and **Next.js** frontend.
It is *not* a full runnable Strapi installation (those are large). Instead this includes:
- Strapi content-type schemas and a seed script to add to a Strapi project.
- A fully working Next.js frontend that consumes Strapi REST API.
- README instructions for wiring things together.

## Quick start

1. Backend (Strapi):
   - Create a Strapi project: `npx create-strapi-app@latest strapi-backend --quickstart`
   - Copy the `src/api` folder from this archive into your Strapi project's `src/api/`.
   - Install dependencies and run Strapi (`npm run develop`).
   - In Strapi Admin, enable public permissions for `find` and `findOne` on posts/authors/categories.
   - (Optional) run the seed script in `src/data/seed.js` inside your Strapi project to create sample content.

2. Frontend (Next.js):
   - `cd nextjs-frontend`
   - `npm install`
   - Create `.env.local` with `NEXT_PUBLIC_STRAPI_URL=http://localhost:1337`
   - `npm run dev`

Visit http://localhost:3000

