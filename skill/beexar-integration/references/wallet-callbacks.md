# The four callbacks

Read this before writing a handler. Everything here is about money, and all of
it is testable.

## The endpoints

| Route | What it does | Body carries |
|---|---|---|
| `POST /balance` | read the player's balance | `account_id`, `currency`, `game_id` |
| `POST /betwin` | debit and/or credit, atomically | `round_id`, `transactions[]` of `{id_provider, type: bet\|win, amount}` |
| `POST /rollback` | reverse earlier transactions | `round_id_provider`, `transactions[]` of `{id_provider, original_id_provider}` |
| `POST /finish` | close the round | `round_id` — no `game_id` |
| `POST /freespins/finish` | *optional* — credit what a freespins issue won | `issue_id`, `amount` (may be zero) |

The fifth one exists only for an operator that issues freespins; see
`freespins.md`. It goes to its own URL, and the SDKs route `/freespins/finish`
before `/finish` although both end the same way.

Two naming traps, both worth a test:

- rollback uses **`round_id_provider`**; betwin and finish use **`round_id`**.
- `/finish` has **no `game_id`** at all.

When the launch carried a `session_payload` (a Beexar extension, up to 4096
characters), `/balance`, `/betwin`, `/rollback` and `/finish` carry it back
unchanged as an optional `session_payload`. `/freespins/finish` never does: an issue outlives any one
session.

**Ignore fields you do not know** and answer as if they were not there — a
request may carry optional fields your handler does not model. The signature
covers them, so verify it over the raw body before parsing.

## Money

Every amount and balance is a **decimal string in the currency's main unit**.
`"0.90"` is ninety cents. Not cents-as-integer, not a JSON number.

- Keep them in the SDK's `Money` type end to end.
- If your ledger stores integer minor units, convert at the boundary with
  `fromMinorUnits` / `from_minor_units` / `MoneyFromMinorUnits`.
- `bonus_amount` is **required in every `/betwin` response transaction**. Send
  `"0.00"` when no bonus balance moved; the SDKs default it for you.

## Idempotency — the rule everything else rests on

`id_provider` is the platform's transaction id and its idempotency key. The
platform retries, so the same `id_provider` will arrive twice, and the second
time must be invisible.

**A repeat returns what you stored the first time** — your transaction id and
the balance you reported then. Not today's balance. Not a fresh id.

```
lookup(id_provider)  ──found──▶  return stored id + stored balance, change nothing
      │
   not found
      ▼
tombstone(id_provider)?  ──yes──▶  api_code 409, change nothing
      │
      no
      ▼
apply, record {id_provider → your id, balance after}
```

The lookup and the balance update **must be in one database transaction**, with
`id_provider` under a unique index. Two transactions is a race that looks
correct in development and double-credits in production. This is why no Beexar
SDK offers to do idempotency for you: it cannot join your transaction, so it
could only pretend to.

## Atomicity

`/betwin` can carry several transactions. Apply them **in the order given**, and
**all or none**. If the third cannot be paid, the first two must not have
happened — and the `insufficient funds` answer reports the balance as it was
*before* the batch, because nothing moved.

## Tombstones and out-of-order delivery

A rollback can arrive **before** the transaction it reverses. That is normal,
not an error.

- On `/rollback`, record a tombstone for `original_id_provider` **whether or not
  you have ever seen it**. If you have, reverse it too.
- On `/betwin`, check the tombstone after the dedupe check. A transaction whose
  `id_provider` is tombstoned must be **refused with api_code `409`**, never
  applied.
- Reversing a win can only take back what is there — clamp the result at zero
  rather than letting a player go negative on your bookkeeping.
- Answer `200` on a rollback even when there was nothing to reverse, with an
  empty `id` for that transaction. Any other answer makes the platform retry
  forever.

## `finished`

`/betwin` may carry `finished: true`, which closes the round then and there.
When it does not, `/finish` arrives separately. Both must be idempotent;
`/finish` simply answers the current balance. A `/rollback` closes its round
too: it always carries `finished: false`, and no `/finish` follows it.

## `/freespins/finish`

Idempotent on `issue_id`, with the same discipline as `id_provider`: credit
`amount` once, store the balance you answered, and answer a repeat with that
stored balance. Zero is a valid amount (`"0.00"`, or `"0"` in a currency
without decimals). An unknown `issue_id` is api_code
`610`, an issue whose cancel Beexar accepted `605` — Beexar never sends a
Finish for one, so a `605` to a Finish you did receive is retried like any
refusal. Details in `freespins.md`.

## Errors

See `error-codes.md`. The short version: two HTTP statuses (400 and 500), two
`code` values, and all meaning in `meta.api_code`. Codes `100`, `105` and `106`
must carry `meta.balance`.

## Time

See `timings.md`. The short version: answer fast, and expect 5xx and timeouts to
be retried with the same `id_provider`. `/balance` is never retried; on
`/betwin`, insufficient funds, bet limits and bad signatures are not retried.
`/rollback` and `/finish` are retried on any answer other than `200`, a refusal
or a signature error included.

## Proving it

Launch the Integration Test Game against your live callbacks with
`game: "integration-test"` while the casino is in test mode and get 29 of 29. Every
rule on this page is one of those tests, except `/freespins/finish`, which has
a test of its own. https://docs.beexar.com/guides/testing/
