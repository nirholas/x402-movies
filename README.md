# x402-movies

x402-movies is a TypeScript Express service that sells movie lookups (title search, a full detail bundle, and ranked recommendations) over HTTP at $0.001 to $0.002 per call, paid in USDC on Solana or Base through the x402 protocol, with no API key for the buyer.

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

```bash
git clone https://github.com/nirholas/x402-movies
cd x402-movies
npm install
npm run dev            # http://localhost:4024, boots with no configuration
```

Requires Node `^22.20.0 || >=24.5.0`. Without a TMDB key the service answers from a deterministic fixture catalogue and says so in every response (`source: "fixture"`); see [Real backend or fixtures](#real-backend-or-fixtures).

See the price with no wallet at all:

```bash
curl -s "http://localhost:4024/search?q=blade%20runner" | jq '.accepts[] | {network, amount, payTo, asset}'
# HTTP 402 with two accepts: USDC on Base Sepolia and USDC on Solana
```

Then buy it from a script. The bundled client pays on the Base rail only, and needs a key holding Base Sepolia test USDC (https://faucet.circle.com):

```bash
PRIVATE_KEY=0xYourTestKey npm run client
```

The Solana rail works with any x402 client that can sign an SPL `transferChecked` (see [docs/agents.md](docs/agents.md)). Without `PRIVATE_KEY` the client prints the 402 and stops.

## Which network is live

Every 402 advertises both rails and the client picks. Both rails default to testnets, and the Solana rail follows the Base rail:

| Rail | Default network | Asset | Switch with |
|------|-----------------|-------|-------------|
| Base | `eip155:84532` (Base Sepolia) | USDC | `NETWORK=base` (or `eip155:8453`) for Base mainnet, `PAY_TO_ADDRESS` |
| Solana | follows `NETWORK`: `solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1` (Devnet) with Base Sepolia, `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` (mainnet) with Base | USDC | `SOLANA_NETWORK=devnet` or `mainnet-beta` (or a CAIP-2 id), `SOLANA_PAY_TO_ADDRESS` |

One facilitator, `FACILITATOR_URL`, settles both rails. It defaults to `https://x402.org/facilitator` when both rails are testnets (it settles only Base Sepolia and Solana Devnet) and to `https://facilitator.payai.network` otherwise (free, no key, settles Base and Solana mainnet). At startup the server reads the facilitator's `/supported` list and leaves out any rail it cannot settle, with a log line.

With the shipped defaults, both rails take test USDC, sent to the x402 Suite's public receive addresses `0x40252CFDF8B20Ed757D61ff157719F33Ec332402` and `WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW`. Set `NETWORK=base` for real USDC on Base and Solana mainnet, and set both `*_PAY_TO_ADDRESS` variables to be paid yourself. The server logs the facilitator and addresses it uses at startup, and `GET /.well-known/x402` lists the rails it accepts.

On Solana the `extra.feePayer` in the 402 is the facilitator's fee payer, read from its `/supported` list, so the payer needs USDC and no SOL.

## API

| Route | Price | What you get back |
|-------|-------|-------------------|
| `GET /search?q=&year=&page=` | **$0.001** | Matching titles with year, rating, vote count, overview and artwork URLs. `q` is required (1 to 200 characters), `year` 1870 to 2100, `page` 1 to 500. |
| `GET /movie/:id` | **$0.001** | Metadata, tagline, runtime, budget and revenue, genres, up to 15 cast and 12 crew, streaming and rental providers by country, and release dates with certifications. `id` is a positive integer of up to 9 digits. |
| `GET /recommendations/:id?limit=` | **$0.002** | Related titles re-ranked by this service, each with a 0 to 1 `score` and the `reasons` behind it: rating, vote confidence, era proximity, language match, popularity. `limit` 1 to 20, default 10. |
| `GET /` | free | Service metadata, prices, active rails, backend status. JSON, or an HTML page for browsers. |
| `GET /health` | free | Liveness probe |
| `GET /.well-known/x402` | free | Machine-readable discovery manifest |

Full reference: [docs/api.md](docs/api.md) and [openapi.json](openapi.json).

### Errors are not charged

The paywall verifies the payment before the route handler runs and settles it only if the handler answers below 400. A paid request that fails (`404 not_found` for an unknown movie id, `400` for a bad parameter, `502 upstream_error` when TMDB is unreachable) moves no USDC and carries no `PAYMENT-RESPONSE`. If settlement itself fails, you get a 402 instead of the result.

## How x402 works here

1. **402**: the service speaks x402 v2. A route called without payment replies HTTP 402 with the `PaymentRequired` object in the `PAYMENT-REQUIRED` header (base64) and as the JSON body. Its `accepts` array holds both rails, each with scheme `exact`, a CAIP-2 network id, the exact price in USDC atomic units in `amount` (`$0.001` is `1000`), the USDC asset and `payTo`.
2. **Sign**: on Solana the client signs an SPL `transferChecked` whose fee payer is the facilitator's fee payer. On Base it signs an EIP-3009 USDC authorization, so the payer needs no gas.
3. **Verify**: the client retries with the payload in `PAYMENT-SIGNATURE`. The server verifies it with the facilitator, then runs the handler.
4. **Settle, then 200**: the payment is settled only if the handler answered below 400. The body carries the result and the `PAYMENT-RESPONSE` header carries the facilitator's settlement result (`success`, `transaction`, `network`, `payer`).

The paywall is `src/payments.ts` on top of `src/x402.ts` (the official `@x402/core`, `@x402/evm`, `@x402/svm` and `@x402/extensions` packages), so one 402 can offer two rails. A rail whose address is invalid, or that the facilitator cannot settle, is left out of `accepts`; if both are, paid routes return 503.

Walkthroughs: [examples/curl.md](examples/curl.md), [examples/agent-client.ts](examples/agent-client.ts), [docs/tutorial.md](docs/tutorial.md).

## Real backend or fixtures

| Env | Effect |
|-----|--------|
| `TMDB_API_KEY` or `TMDB_ACCESS_TOKEN` | Live [TMDB](https://www.themoviedb.org/settings/api) catalogue (`source: "tmdb"`). `TMDB_API_KEY` is the v3 key, `TMDB_ACCESS_TOKEN` the v4 bearer token (it wins when both are set). Free from TMDB. `TMDB_BASE_URL` and `TMDB_TIMEOUT_MS` (default 20000) are optional. |
| (unset) | Deterministic fixture catalogue, labelled `source: "fixture"`. The same query returns the same synthetic titles, and only fixture ids from 100000 to 999999 resolve on `/movie/:id` and `/recommendations/:id`. It is demo data, not real films. |

`GET /` reports which backend is active. Live responses carry TMDB attribution: "This product uses the TMDB API but is not endorsed or certified by TMDB." Check TMDB's terms before reselling its data commercially. All variables are in [.env.example](.env.example).

## FAQ

### What is x402-movies?
A small Express service (`x402-movies` 0.2.0, Apache-2.0) with three paid routes over a movie catalogue: search, a detail bundle and ranked recommendations. Each request is paid for individually in USDC through x402, so a client needs a wallet and no account.

### How much does it cost?
`GET /search` and `GET /movie/:id` are $0.001 each, `GET /recommendations/:id` is $0.002. `GET /`, `/health` and `/.well-known/x402` are free.

### Which chains and wallets work?
USDC on Base (Base Sepolia by default) and USDC on Solana (Devnet by default; mainnet when `NETWORK=base`), through one facilitator. Any client that speaks x402 v2 `exact` can pay, for example `@x402/fetch`, which the bundled example uses on Base. v1 clients (`x402-fetch` 1.x) are refused with a 402 that asks for `PAYMENT-SIGNATURE`.

### Is the movie data real?
Only when you set `TMDB_API_KEY` or `TMDB_ACCESS_TOKEN`. Without one, every response is synthetic fixture data and says `source: "fixture"`. The upstream is [TMDB](https://www.themoviedb.org).

### What happens if I pay for an id that does not exist?
You do not pay. The payment is settled only if the route answers below 400, so a 404, a 400 or a 502 from TMDB is not charged.

### How are recommendations ranked?
The service fetches TMDB's related titles (or fixture ones), then scores each as 0.40 x rating (weighted by vote confidence, full trust at 1000 votes) + 0.25 x era proximity (zero at 25 years apart) + 0.15 x same original language + 0.20 x popularity (capped at 100). The `reasons` array lists what applied.

### Can I run it on devnet and testnet only?
Yes, that is the default: `NETWORK=base-sepolia` (Base Sepolia) and the Solana rail follows it onto Devnet. `NETWORK=base` moves both rails to mainnet.

### How do I receive the payments myself?
Set `PAY_TO_ADDRESS` (an EVM address) and `SOLANA_PAY_TO_ADDRESS` (a base58 address). The defaults are the Suite's public addresses, and the server prints a notice at startup while they are in use.

### Are there tests?
No test suite ships in this repository. `npm run build` runs `tsc`, which typechecks.

## For AI agents

- [skill.md](skill.md): agent-facing contract with endpoints, prices, schemas and both payment rails.
- `GET /.well-known/x402`: discovery manifest listing every resource and network, committed at `public/.well-known/x402`.
- [examples/mcp-tool.md](examples/mcp-tool.md): exposes the routes as Claude MCP tools with per-wallet spend caps.
- More: [docs/agents.md](docs/agents.md).

## Docs

- Landing: https://nirholas.github.io/x402-movies/
- [Tutorial](docs/tutorial.md), [API reference](docs/api.md), [For AI agents](docs/agents.md)

## Support

Questions, bugs, or a listing request: **nichxbt@gmail.com** or [open an issue](https://github.com/nirholas/x402-movies/issues).

## License

Apache-2.0. Part of the [x402 Suite](https://github.com/nirholas/x402-suite).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/x402-movies&type=Date)](https://www.star-history.com/#nirholas/x402-movies&Date)

<!-- three.ws:growth -->
## Support the project

If x402-movies saves you time, **[star it on GitHub](https://github.com/nirholas/x402-movies)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=x402-movies%3A%20Movie%20catalog%20concierge%20over%20TMDB%3A%20search%2C%20details%2C%20and%20recommendations%20per%20query%2C%20paid%20in%20USDC%20on&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-movies) · [Share on Bluesky](https://bsky.app/intent/compose?text=x402-movies%3A%20Movie%20catalog%20concierge%20over%20TMDB%3A%20search%2C%20details%2C%20and%20recommendations%20per%20query%2C%20paid%20in%20USDC%20on%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-movies) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-movies) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-movies&t=x402-movies%3A%20Movie%20catalog%20concierge%20over%20TMDB%3A%20search%2C%20details%2C%20and%20recommendations%20per%20query%2C%20paid%20in%20USDC%20on) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-movies&title=x402-movies%3A%20Movie%20catalog%20concierge%20over%20TMDB%3A%20search%2C%20details%2C%20and%20recommendations%20per%20query%2C%20paid%20in%20USDC%20on)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/x402-movies` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/x402-movies/issues) or [start a discussion](https://github.com/nirholas/x402-movies/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/x402-movies)](https://github.com/nirholas/x402-movies/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
