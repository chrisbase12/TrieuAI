# TrieuAI

An early-stage AI chat and development interface for students and independent developers. The goal is to make AI-assisted learning and coding more accessible.

## Features

- Chat interface with local conversation history
- Code formatting, selectable modes and streaming responses
- Image and document attachment support
- Cloudflare Workers AI backend, Turnstile verification

TrieuAI is an interface to third-party AI models, not a separately trained model. It is under active development. Provider availability, usage quotas and fees may vary.

## Files

- `index.html` — frontend
- `logo.svg`, `logo-light.svg` — brand assets
- `worker.js` — Cloudflare Worker backend
- `wrangler.toml` — example Worker configuration

## Self-hosting

1. Create your own Cloudflare Pages project and Worker with a Workers AI binding named `AI`.
2. Create a Turnstile widget for your frontend hostname.
3. Replace `YOUR-WORKER.workers.dev` and `YOUR_TURNSTILE_SITE_KEY` in index.html with your own Worker hostname and public Turnstile site key.
4. Set FRONTEND_ORIGIN in wrangler.toml to the frontend origin (without a trailing slash).
5. Set TURNSTILE_SECRET as a Worker secret (never commit it), for example with `npx wrangler secret put TURNSTILE_SECRET`.
6. Deploy the Worker using `npx wrangler deploy`. Deploy the static files index.html, logo.svg and logo-light.svg to Pages.
7. Test your chat, streaming and attachments. Vision requires an available compatible model and any applicable provider setup or terms.

Optional: set CODE_MODEL and REASON_MODEL as Worker variables, and configure a CHAT_LIMITER binding for rate limiting. Configure rate limiting before offering a public instance. The optional TRIEUAI_ACCESS_KEY is an administrator secret and should only be set if needed; never place it in the frontend.

The public source contains placeholder deployment settings. Do not publish private secrets. Keep dependencies and model settings up to date; this initial package has not been validated against a live deployment.

## Contributing

Issues and pull requests are welcome. Describe the problem, steps to reproduce, and how a proposed change was tested. Never include private chat data, credentials, or competition materials.

## License

MIT (see LICENSE in the GitHub repository).
