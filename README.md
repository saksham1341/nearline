# Nearline

A local, X-style feed for the people physically around you: posts, replies, likes and reposts, filtered by where you are. Every thread fades fifteen minutes after its last activity. Built on Cloudflare Workers, Durable Objects, Queues, Workers KV, D1, H3 and passkeys.

- Live: [nearline.sxm.li](https://nearline.sxm.li)
- How it works, in plain language: [nearline.sxm.li/how-it-works](https://nearline.sxm.li/how-it-works) (source: [`public/how-it-works.html`](./public/how-it-works.html))
- Design: [`docs/superpowers/specs/2026-10-05-local-feed-design.md`](./docs/superpowers/specs/2026-10-05-local-feed-design.md)
- Original v1 specification: [`SPEC.md`](./SPEC.md)

![Posting, liking, changing range, switching to Trending and opening a thread](docs/images/tour.gif)

<sub>Recorded against the UI preview (`npm run preview`), which serves the real web client with a fake in-page API.</sub>

## A look around

### The feed

Posts anchored within your range, newest first. The ring around each avatar is the thread's remaining life. It shortens as the fifteen minutes run out, turns orange in the last three, and refills whenever someone replies, likes or reposts. "reposted here" means someone nearby carried the thread to this spot.

![The Latest feed](docs/images/feed.png)

### Threads

Replies nest to any depth, with a dashed guide for each level. Every branch fades on its own fifteen minutes after its last activity, and the thread lives as long as anything in it does.

![A thread with nested replies beside the feed](docs/images/thread.png)

### How far you listen

Choose Close, Nearby or Wide. Each range is the H3 hexagon you're in at that size plus its six neighbours. The rule is symmetric: if you can see someone's post, they can see yours.

![The range picker](docs/images/range.png)

### Sign-in and themes

Passkeys only: no username or password. The app follows the system theme, and you can switch between light and dark from the account menu.

<p>
  <img src="docs/images/sign-in.png" alt="Passkey sign-in" width="49%">
  <img src="docs/images/light.png" alt="The feed in the light theme" width="49%">
</p>

### The system

A stateless edge Worker in front of one Durable Object per thread, one per map area and 65,536 user-state buckets. Follow-on changes such as like counts, scores and expiries travel through a queue in batches. The full walk-through is on the [how it works](https://nearline.sxm.li/how-it-works) page.

![Architecture: browser, edge Worker, D1, thread stores, cell indexes, user state, queue and edge cache](docs/images/arch.png)

## Local development

Requirements: Node.js 22.5+ (the tests use `node:sqlite`), a WebAuthn-capable browser, and a Cloudflare account.

```bash
npm install
npm test
npm run build
```

### UI preview (no backend)

```bash
npm run preview          # http://localhost:8788
```

Serves the real web client against a fake in-page API (`dev/preview/mock-api.js`) with a fixed location and a signed-in user. Posting, replying, liking, reposting and deleting work in memory. `app.js` rebuilds on every change under `apps/` and `packages/`; reload the page to see HTML and CSS edits. Add `#gate` to the URL for the sign-in screen, `#empty` for an empty feed, `#thread` to open the first thread.

### Full Worker

Running the Worker locally needs a `.dev.vars` file:

```
SESSION_KEY=replace-with-at-least-32-random-characters
RP_ID=localhost
ORIGIN=http://localhost:8787
```

then:

```bash
npx wrangler d1 migrations apply proximity-chat-auth --local
npm run dev
```

## Deploying

One-time setup per environment:

```bash
npx wrangler queues create nearline-feed-events
npx wrangler queues create nearline-feed-events-dlq
npx wrangler kv namespace create PARTITION_MAP        # put the id in wrangler.jsonc
openssl rand -base64 48 | npx wrangler secret put SESSION_KEY
npx wrangler d1 migrations apply proximity-chat-auth --remote
```

Then `npm run deploy`.

## Commands

- `npm test` — unit, store and handler tests (stores run against real SQLite via `node:sqlite`)
- `npm run typecheck` — strict TypeScript for the Worker and the browser app
- `npm run build` — browser bundle plus typecheck
- `npm run dev` — build the browser bundle and start Wrangler
- `npm run preview` — the web client against a fake API, for UI work without deploying

## Structure

- `apps/web` — the browser app: polling, state, rendering
- `packages/geo` — the only module that uses H3
- `packages/feed` — trending scores, reply trees, partitions, feed ordering
- `packages/protocol` — HTTP request and response types and validation
- `packages/shared` — constants, encoding, UUIDv7, access tokens
- `workers/edge` — the Worker: API handlers, stores, Durable Objects, queue consumer, auth
- `migrations/d1` — accounts, passkeys and sessions
