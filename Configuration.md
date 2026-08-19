# Configuration

Read from `.env` by compose. See `.env.example` in the repository. Everything optional is genuinely
optional: a clone with an empty `.env` boots, serves, and simply lacks the features it was not
given.

## Server settings

| Variable | Default | What it does |
|---|---|---|
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | yds / yds_dev_pw / yds120 | local development only; production requires a real password |
| `JWT_SECRET` | dev-secret-change-me | signs the session cookie. **Change it for anything but local use**: `openssl rand -base64 48`. Changing it logs everybody out, which is the point |
| `CORS_ORIGIN` | http://localhost:3000 | only used for direct calls to the API's own hostname. The normal path is same-origin through the web server's `/api/*` proxy, where CORS never applies |
| `COOKIE_SECURE` | false | production sets `true`, so the session cookie is only ever sent over HTTPS |
| `WEB_PUBLIC_URL` | empty | your public origin. Allowlisted by the API, and used for canonical URLs, the sitemap and the link preview card |
| `ADMIN_EMAIL` | empty | the account that may manage other accounts. Empty means no admin exists |
| `GA_MEASUREMENT_ID` | empty | Google Analytics 4 id. Empty means **no analytics tag is served at all**, which is what a clone gets |
| `CLOUDFLARE_TUNNEL_TOKEN` | none | production only, from the Cloudflare dashboard |
| `YDS_EMAIL` / `YDS_PASSWORD` | empty | the account the MCP server logs in as |

## A trap worth knowing

Anything named `NEXT_PUBLIC_*` is **substituted into the browser bundle when the image is built**,
not read when the container starts. Setting it at runtime leaves the value that was compiled in,
which is usually an empty string. In production these arrive as Docker build arguments, and the
same is true of the API proxy destination, which `next build` bakes into the output.

The symptom is always the same: it works in development and vanishes in production.

## In the browser

Preferences that are yours rather than the server's, on the **Settings** page:

- **Language**: English, French, Vietnamese, Dutch, Spanish
- **Note names**: letters (C D E F G A B) or solfege (do re mi fa sol la si). The fingering chart,
  the trainer and the staff all follow it. Each language starts on the naming it actually uses, and
  you can change it either way
- **Course dates**: your own start and target end, stored with your account rather than in the
  browser, so the twenty weeks are spread across the time you actually have
