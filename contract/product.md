# Product

What the product does for whom, and where behaviour is checked.

## Behaviour spec

<!-- fill: the document that is the source of truth for behaviour — screens, buttons, texts, endpoints — e.g.
`docs/bot-design.md`. It is changed before the code. -->

## Actors

<!-- fill: who uses the product, one line each: the term from `CONTEXT.md` and the name in code, e.g.
«Покупатель (`Buyer`) — buys in the bot», «продавец (seller) — runs the Django admin». -->

The skills say «an actor» and mean these.

## Checks

- A check is written as `<screen> → <action> → <expected result>`.
- <!-- fill: what only a manual check shows, e.g. what the real Telegram chat renders, a real payment, the admin. -->
- <!-- fill: the E2E actor and what drives it, e.g. «`buyer` plays the Покупатель through the real dispatcher», or
  «E2E scenarios: none». -->
- Test data: <!-- fill: the users and data a local or production check uses, one line each, e.g. «local user `1` —
  the main test account, by default», «production user `179` — the developer's own account». The agent picks the
  record by a query, never asks. | none -->
- External actions: <!-- fill: which actions on outside systems a local check may take freely and which need the
  user's yes before each one, e.g. «Shopify — free; a payment provider — ask first». | none -->
