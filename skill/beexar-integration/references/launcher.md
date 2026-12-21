# Launching a game

Three calls. Two are signed; one is public. The demo launch may also go out
unsigned (frontend mode), and a demo opens from a plain link with no call at
all. Freespins add three more signed calls on the same endpoint family — see
`freespins.md`.

## Start a real-money session

`POST /api/v1/softswiss/launcher/real`, signed with
`X-REQUEST-SIGN: hex(HMAC-SHA256(raw_body, api_secret))`.

```json
{
  "casino_id": "your-operator-slug",
  "game": "dice",
  "account": { "id": "player_123", "currency": "EUR" },
  "locale": "en"
}
```

Answer: `{ "launch_url": "https://games.beexar.com/dice/your-operator-slug/dice?token=…" }`.

Put that URL in an iframe. Do not proxy the game through your own server, and do
not cache the URL — the token identifies one session.

`account` may also carry `firstname`, `lastname`, `nickname`, `email`,
`country`, `date_of_birth`, `registered_at` and `tags`. `urls.return_url` is
the game's Home (lobby) button and `urls.deposit_url` its Deposit button and
low-balance prompt: any `scheme://host…` (`https://…` or a native app's
`myapp://lobby`); omit one and the game shows no such button.

## Start a demo session

`POST /api/v1/softswiss/launcher/demo` — same shape, `currency` and `balance`
instead of an account, and `urls` takes only `return_url`. Demo play makes
**no wallet callbacks**; the balance is virtual and lives on the platform.

Two modes:

- **Operator mode** — signed like every other call, for a server that holds the
  API secret. The SDKs' demo launch is this mode.
- **Frontend mode** — `X-REQUEST-SIGN` of 64 zero characters, no secret. Any
  website may call it, from its server or straight from a browser: this one
  endpoint answers CORS for any origin. A page with a Content-Security-Policy
  needs `connect-src https://gateway.beexar.com` for the call (and
  `frame-src https://games.beexar.com` for the game iframe). It authenticates
  nothing and starts only an anonymous demo, so a browser never needs the API
  secret.

A demo also opens with **no call at all**, from a link — the way the
beexar.com landing opens its demos. The page creates the demo session itself:

```
https://games.beexar.com/{game_path}/{casino_id}/{game}/demo
```

`{game_path}` is `dice`, `crash`, `rgs/candy-cash` (Candy Cash) or
`rgs/mine-cash` (Mine Cash); `{game}` is the game slug. Optional query:
`currency` (default `USD`), `lang` (default `en`) and `balance` (main units,
above 0 and up to 1 000 000; any other value starts the default balance), e.g.
`https://games.beexar.com/crash/your-casino/crash/demo?currency=EUR&lang=de`.
Opened in an iframe, it needs only `frame-src https://games.beexar.com`.

## Read the catalogue

`GET /api/v1/operator/games?operator=your-slug` — **public, no signature**.
Returns the games enabled for you. A game's `identifier` is the value for
`game` in a launch and for `games[]` in the freespins calls. Each game also
has its RTP (`payout`), `volatility_rating`, `demo_available`, a `thumbnail`
and its `images`, its `currencies`, and a `category`: `rgs` for Candy Cash and
Mine Cash. While the casino is in test mode the list also has the Integration
Test Game (`integration-test`, category `testgame`); production mode removes
it, and it no longer launches.

## Errors

Same envelope as everything else, with one asymmetry worth knowing: a **missing
or bad signature on a launcher call answers HTTP 403**, while a bad signature on
a *wallet callback* must be answered by you with HTTP **400** and api_code `403`.
Branch on `meta.api_code`, and the asymmetry stops mattering.

| api_code | Meaning |
|---|---|
| `403` | missing or invalid request signature |
| `400` | malformed body (`meta.api_message` names the field), a body over 64 KiB, or a real-money launch for a casino without its four wallet callback URLs |
| `404` | `casino_id` unknown or mismatched |
| `405` | game not available to your casino |
| `410` | casino disabled. On a real-money launch: suspended, or not yet activated — a new casino is pending review until Beexar activates it and plays only demos until then. On a demo launch: suspended |
| `420` | endpoint not available for your integration type |
| `154` | currency not allowed, needs a feature subscription, or bet limits missing |
| `500` | platform error — retryable |
