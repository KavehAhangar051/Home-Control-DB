# Home-Control-DB

[![CodSpeed](https://img.shields.io/endpoint?url=https://codspeed.io/badge.json)](https://app.codspeed.io/KavehAhangar051/Home-Control-DB?utm_source=badge)

Cloudflare Worker backend of Home-Control: Durable Objects for pin state and authentication,
dashboard configuration storage, ESP32 configuration generation and automation rules.

## Commands

| Command             | Purpose                                         |
| ------------------- | ----------------------------------------------- |
| `npm run dev`       | Run the local Node.js server                    |
| `npm run typecheck` | Type-check the Worker                           |
| `npm test`          | Run the tests                                   |
| `npm run bench`     | Run the benchmarks in `bench/` (Vitest)         |
| `npm run deploy`    | Deploy to Cloudflare with Wrangler              |

## Benchmarks

The benchmarks in `bench/` cover the Worker's hot paths: ESP_CFG_V2 config generation,
RBAC config sanitizing and pin authorization, Valibot validation of HTTP bodies and ESP
WebSocket frames, automation scheduling and segment condition evaluation.
They run on every pull request with [CodSpeed](https://codspeed.io) (`.github/workflows/codspeed.yml`).
Run them locally with `npm run bench`.

See [AGENTS.md](AGENTS.md) for the project rules.
