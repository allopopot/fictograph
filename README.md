# Fictograph

Fictograph lets you pick two or three fictitious books and generate a single piece of
crossover artwork that blends their worlds together. Search real books on Open Library,
select up to three titles, and Fictograph generates an image with AI, writes a title and
description for it, and saves it to your private gallery.

## How it works

1. **Sign in** with email and password (Better Auth).
2. **Search books** on the Create page. Search queries Open Library
   (`subject:fictitious title:<query>`) and shows covers from `covers.openlibrary.org`.
3. **Select 2–3 books** for the crossover (maximum 3; generation is enabled with 2+).
4. **Generate** — the server sends a crossover prompt (not photorealistic, 16:9) to
   OpenRouter's image model `google/gemini-3.1-flash-image`.
5. **Describe** — a second OpenRouter model, `google/gemma-4-26b-a4b-it`, receives the
   generated image and returns a JSON `{ title, description }`.
6. **Save** — the image is uploaded to S3-compatible storage, and the image row plus its
   source-book rows are stored in PostgreSQL.
7. **Browse, download, or delete** it from your gallery or its detail page.

All gallery content is per-user: you only see, download, and delete your own images.

## Features

- Email/password sign-up and sign-in, with the app area protected by a server-side redirect
- Book search via the Open Library API, with cover thumbnails
- AI crossover generation (image + AI-written title and description) via OpenRouter
- Private gallery with cursor-based "Load more" pagination (9 images per page)
- Image detail page showing the prompt, creation date, and "Inspired by" source books
- Download the generated image, or delete it (removes both the database rows and the stored file)
- Dark/light theme that follows `prefers-color-scheme` on first visit, persists in
  `localStorage`, is applied before first paint to avoid flashing, and switches the favicon
- Responsive layouts and per-page SEO metadata

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | SvelteKit 2 / Svelte 5 (runes mode forced for app code in `vite.config.ts`) |
| UI | Tailwind CSS 4, shadcn-svelte (vega style, neutral palette), Bits UI, Lucide icons, Inter Variable |
| Auth | Better Auth (email & password, Drizzle adapter, SvelteKit cookie plugin) |
| Database | PostgreSQL on Neon via Drizzle ORM (`drizzle-orm/neon-http`) |
| Storage | Any S3-compatible bucket via the AWS SDK for JavaScript v3, served with 1-hour pre-signed URLs |
| AI | OpenRouter — `google/gemini-3.1-flash-image` for images, `google/gemma-4-26b-a4b-it` for title/description |
| Book data | Open Library Search API and cover service |
| Deployment | Cloudflare Workers (`@sveltejs/adapter-cloudflare`, Wrangler) |
| Validation | Zod (auth form schemas) |
| Package manager | pnpm |

## Routes

| Route | Description |
| --- | --- |
| `/auth/signup` | Create an account |
| `/auth/signin` | Sign in; unauthenticated visitors to the app area are redirected here |
| `/` | Your gallery (latest first, load-more pagination) |
| `GET /?last_id=<id>` | JSON endpoint returning the next page of your images |
| `/create` | Search Open Library and select 2–3 books |
| `/generate` | Shows generation progress while `POST /generate` runs; redirects to the new image on success |
| `/image/[id]` | Image detail: title, description, prompt, source books, download, delete |
| `/image/[id]/download` | Streams the stored image back as an attachment named after its title |

## Project structure

```
src/
  hooks.server.ts          Better Auth session handling; populates event.locals.user/session
  lib/
    api/books.ts           Open Library search client and response types
    server/
      auth.ts              Better Auth configuration (email & password)
      db/
        schema.ts          image and book tables
        auth.schema.ts     user, session, account, verification tables
        index.ts           Neon/Drizzle client
      s3/index.ts          S3 upload, delete, and pre-signed URL helpers
    components/            Logo, SEOHead, DotField, and ui/ primitives (button, card, input, …)
    theme.svelte.ts        Dark/light theme state
  routes/
    (auth)/                Sign-in / sign-up pages and layout
    (main)/                Protected app: gallery (/), /create, /generate, /image/[id]
    layout.css             Tailwind 4 theme tokens (light and dark)
static/                    Favicons (dark/light), og-image.svg, robots.txt
drizzle/                   Generated migrations
```

## Getting started

### Prerequisites

- Node.js (current LTS) and pnpm
- A Neon PostgreSQL database (or any Postgres reachable via `DATABASE_URL`)
- An S3-compatible bucket and credentials (AWS S3, Cloudflare R2, MinIO, …)
- An OpenRouter API key

### 1. Install dependencies

```sh
pnpm install
```

### 2. Configure environment variables

Copy the example file and fill in your values:

```sh
cp .env.example .env
```

| Variable | Required for | Notes |
| --- | --- | --- |
| `DATABASE_URL` | Database, Drizzle Kit | Postgres connection string, e.g. `postgres://user:password@host:port/db-name` |
| `ORIGIN` | Better Auth | Base URL of the app, e.g. `http://localhost:5173` in development |
| `BETTER_AUTH_SECRET` | Better Auth | High-entropy secret, at least 32 characters in production |
| `AWS_ENDPOINT_URL_S3` | Image storage | Endpoint URL of your S3-compatible provider |
| `AWS_ACCESS_KEY_ID` | Image storage | Access key for the bucket |
| `AWS_SECRET_ACCESS_KEY` | Image storage | Secret key for the bucket |
| `AWS_REGION` | Image storage | Region of the bucket |
| `AWS_S3_BUCKET` | Image storage | Bucket name. **Note:** this is required by the code but is missing from `.env.example` — add it yourself |
| `OPENROUTER_KEY` | AI generation | OpenRouter API key used for both image generation and metadata |

For Cloudflare deployments, set these as Worker secrets/variables instead of (or in
addition to) a local `.env`. Run `pnpm gen` after changing them to regenerate
`worker-configuration.d.ts`.

### 3. Set up the database

```sh
pnpm db:push        # push the schema directly (quickest for local development)
# or
pnpm db:generate    # create a migration in drizzle/
pnpm db:migrate     # apply migrations
```

Useful extras:

```sh
pnpm db:studio      # open Drizzle Studio
pnpm auth:schema    # regenerate src/lib/server/db/auth.schema.ts from the auth config
```

### 4. Run the development server

```sh
pnpm dev
```

Open the URL Vite prints (by default `http://localhost:5173`), create an account, and
you are redirected to your (initially empty) gallery.

### 5. Build, preview, and deploy

```sh
pnpm build          # wrangler types --check && vite build
pnpm preview        # serve the built Worker locally on port 4173
pnpm exec wrangler deploy   # deploy to Cloudflare Workers (see wrangler.jsonc)
```

`wrangler.jsonc` is configured for the `fictograph` Worker with the `nodejs_als`
compatibility flag, `workers_dev` enabled, and preview URLs enabled.

## Scripts

| Script | Description |
| --- | --- |
| `pnpm dev` | Start the Vite development server |
| `pnpm build` | Check Wrangler types, then build for Cloudflare |
| `pnpm preview` | Run the built Worker locally with Wrangler on port 4173 |
| `pnpm check` | Sync types and run `svelte-check` |
| `pnpm check:watch` | Run `svelte-check` in watch mode |
| `pnpm gen` | Regenerate `worker-configuration.d.ts` with Wrangler |
| `pnpm db:push` | Push the Drizzle schema to the database |
| `pnpm db:generate` | Generate a migration from the schema |
| `pnpm db:migrate` | Apply migrations |
| `pnpm db:studio` | Open Drizzle Studio |
| `pnpm auth:schema` | Regenerate the Better Auth schema tables |

## Data model

Defined in `src/lib/server/db/schema.ts` and `src/lib/server/db/auth.schema.ts`:

- **`user`, `session`, `account`, `verification`** — Better Auth tables (`id`, `name`,
  `email`, `emailVerified`, plus session tokens and account credentials).
- **`image`** — one generated crossover: storage key (`image_key`), `title`,
  `description`, `ai_prompt`, timestamps, and the owning `user_id`
  (cascade-deletes with the user).
- **`book`** — one source book linked to an image (`image_id`, cascade-deletes with it):
  Open Library `key`, `title`, and cover `image_url`.

## Generation pipeline details

`POST /generate` (`src/routes/(main)/generate/+server.ts`) accepts the selected
Open Library documents as JSON and, for the signed-in user:

1. Builds the image prompt from the book titles:

   > Take the best parts from these books and create a crossover image.
   > … Not photorealistic. Aspect Ratio 16:9.

2. Calls `https://openrouter.ai/api/v1/images` with `google/gemini-3.1-flash-image`
   and receives a base64 JPEG.
3. Calls `https://openrouter.ai/api/v1/chat/completions` with
   `google/gemma-4-26b-a4b-it`, sending the image as a data URI and asking for a
   title and description as JSON, which is extracted defensively from the reply.
4. Uploads the image bytes to the S3 bucket as `<timestamp>.jpg`, inserts the
   `image` row and one `book` row per source book, and returns `{ id }`.
5. The client then navigates to `/image/<id>`.

## Notes

- **Selection lives in memory.** The chosen books are held in client-side Svelte state
  (`src/routes/(main)/books.svelte.ts`), so refreshing `/generate` sends you back to
  `/create`, and returning to `/create` clears the previous selection.
- **Images are private by URL expiry.** Stored files are served through pre-signed S3
  URLs valid for one hour; the gallery and detail pages re-sign them on each load, and
  the download route streams the object directly instead.
- **Generation costs credits.** Every generation makes two paid OpenRouter calls, so
  protect your `OPENROUTER_KEY` and consider usage limits before exposing the app publicly.
- **Open Library search is title-focused.** Queries are sent as
  `subject:fictitious title:<your text>`, so very obscure titles may return few results.

## License

Private project (`"private": true` in `package.json`); no license file is included.
