# Node / TypeScript

```bash
npm install @beexar/sdk
```

Zero runtime dependencies. ESM and CommonJS. Node 22+.
Source: https://github.com/beexar-games/beexar-node

## Launcher

```ts
import { Client } from '@beexar/sdk'

const beexar = new Client({
  casinoId: process.env.BEEXAR_CASINO_ID!,
  apiSecret: process.env.BEEXAR_API_SECRET!,
})

const { launch_url } = await beexar.launchReal({
  game: 'dice',
  account: { id: 'player_123', currency: 'EUR' },
  locale: 'en',
})
```

Also `beexar.launchDemo({ game, currency, balance })` and
`beexar.listGames({ active: true })`.

## Wallet callbacks

Implement `WalletHandler`; the SDK does signature, parsing, validation and the
error envelope.

```ts
import { WalletServer, WalletError, Money, type WalletHandler } from '@beexar/sdk'
import { beexarWallet } from '@beexar/sdk/express'

const handler: WalletHandler = {
  async balance(req) { return { balance: await ledger.balanceOf(req.account_id) } },
  async betWin(req)  { /* one DB transaction — see wallet-callbacks.md */ },
  async rollback(req){ /* … */ },
  async finish(req)  { return { balance: await ledger.balanceOf(req.account_id) } },
}

const server = new WalletServer(handler, { apiSecret: process.env.BEEXAR_API_SECRET! })
app.use('/wallet', beexarWallet(server))
```

Request field names are the wire names: `account_id`, `id_provider`,
`round_id_provider`, `bonus_amount`. Amounts arrive as `Money`.

## The raw body — the one thing to get right

| Setup | What to do |
|---|---|
| Express, no body parser | `app.use('/wallet', beexarWallet(server))` |
| Express with `express.json()` | `app.use(express.json({ verify: captureRawBody }))`, then mount as usual |
| Express with `express.raw()` | works unchanged |
| Fastify | `await app.register(fastifyWallet, { server, prefix: '/wallet' })` — swaps the JSON parser **inside its own scope only** |
| `node:http` | `createServer(nodeHttpWallet(server))` |
| Anything else | `server.dispatch(route, rawBodyBytes, signature)` |

`dispatch` refuses a `string` outright: a decode is not always reversible.

## Errors

```ts
throw WalletError.insufficientFunds(currentBalance)  // 400 / api_code 100
throw WalletError.alreadyRolledBack()                // 400 / api_code 409
throw WalletError.invalidPlayer()                    // 400 / api_code 101
```

`insufficientFunds`, `betLimitReached` and `maxBetExceeded` take the balance as
a **required** argument. Anything else you throw becomes an opaque 500, except
a `TypeError`, which the SDK re-throws as a programming error.

## Money

```ts
Money.parse('100.00').sub(Money.parse('0.30')).toString()  // "99.70"
Money.fromMinorUnits(9970n, 2)                             // from an integer ledger
```

`Money` has no `fromNumber`, and `money + 1` throws.

## Freespins (optional)

Read `freespins.md` first.

```ts
const levels = await beexar.betLevels({ games: ['dice'], currencies: ['EUR'] }) // BetLevelData[]
await beexar.issueFreespins({
  issue_id: 'fs-123', games: ['dice'], freespins_quantity: 10, bet_level: 1,
  valid_until: new Date(Date.now() + 7 * 86400e3).toISOString().replace(/\.\d{3}Z$/, 'Z'),
  account: { id: 'player_123', currency: 'EUR' },
})
await beexar.cancelFreespins({ issue_id: 'fs-123' })
```

The callback is the optional `freespinsFinish(req, ctx)` on the same
`WalletHandler`; `req.issue_id` and `req.amount` (a `Money`, possibly zero).
Answer `{ balance }`; refuse with `WalletError.invalidFreespinsIssue()` (610) or
`WalletError.freespinsStateTransition()` (605). Every binding routes
`/freespins/finish`; without the method it answers api_code 404.

## Reference implementation

`examples/inmemory-wallet.ts` in the repository — a complete, correct wallet,
with the dedupe/tombstone/apply order spelled out, and the freespins result
credited once per `issue_id`.

## Build check

`npm run build && npm test`
