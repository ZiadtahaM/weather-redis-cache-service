# Weather cache service

A 48-line Express server that streams weather for a city and caches the upstream answer in Redis, so repeated requests do not hit the third-party API again.

## What is in here

- `server.ts` - the whole service: one `/weather/stream` endpoint, an `ioredis` client, and an `axios` call upstream.
- `index.html`, `showcase.html` - a small terminal-style page for looking at the stream by hand.
- `package.json` - `express`, `ioredis`, `axios`, `cors`, `dotenv`.

## What it does

On a request, it reads `weather:<city>` from Redis; on a miss it calls the upstream weather API and writes the answer back with a 10-minute TTL (`setex`). The response is streamed and marked `Cache-Control: no-cache`.

## What it is not

- Not a deployed service and not benchmarked: there are no tests, no CI, and no measured latency figures. The earlier README claimed "sub-millisecond response times"; nothing here measures that, so the claim is gone.
- No rate limiting, no auth, and no fallback when Redis is unreachable.

## Running it

`npm install`, set `REDIS_URL` (defaults to `redis://localhost:6379`), then `npm start`.
