# Telegram Stars Bot

Russian-language Telegram bot for ordering Stars for yourself or as a gift, imported from the supplied project archive.

## Run & Operate

- `uv run telegram-stars-bot` — bot command; managed workflow is `artifacts/api-server: Telegram Bot`
- `uv run python -m unittest discover -s tests -v` — run the bot's unit and callback tests
- Required bot secret: `TELEGRAM_BOT_TOKEN`
- Payment methods are CryptoBot/xRocket in USDT plus optional CrystalPay in RUB. Checkout defaults disabled; test mode is the default.
- Crypto conversion uses CryptoBot's rates API plus a 2% buffer. CrystalPay invoices are `purchase` invoices in RUB; test mode must force its enabled `TEST` method and live card payments must force enabled `CARDRUB`. Verify exact provider status (`paid` or CrystalPay `payed`), invoice, amount, and order metadata before confirming.
- xRocket uses the current Pay API at `pay.api.xrocket.exchange`; do not use legacy `/tg-invoices/{id}` routes.
- `BOT_PUBLIC_URL` sets the public bot-server origin for Telegram webhooks. Development can use its development origin; set it explicitly when publishing.
- Telegram delivery uses `TELEGRAM_WEBHOOK_ENABLED=1` and `BOT_POLLING_ENABLED=0`. The authenticated POST endpoint is `/api/telegram/webhook`; startup re-registers it without dropping pending updates. Never run polling alongside this webhook.
- Purchase drafts persist in the existing SQLite file too; restarting the bot must not reset a customer's recipient/selection step. Bot commands and informational links remain available during a purchase.
- A confirmed provider invoice and the order's paid state are persisted transactionally before payment notices or fulfillment are queued.
- Stars fulfillment is preparation-only: `STARS_DELIVERY_MODE=simulate` (default) or `disabled`; `live` is rejected. The user explicitly forbids actual Stars/TON sending for now.
- Delivery tasks are queued atomically with new payment confirmation; old paid orders are not backfilled. Preserve each order's immutable test flag across configuration changes. See docs/stars-delivery.md for the unsigned Fragment adapter and future activation requirements.
- Webhook authentication is derived internally from the bot token; do not print it or put the token in URLs. Completed Telegram updates are deduplicated in SQLite, including after restarts.
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- The supplied bot uses SQLite; the scaffold's PostgreSQL database is not required by the bot.

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `src/telegram_stars_bot/` — original bot, catalog, checkout, storage, and payment callbacks
- `tests/` — bot unit and callback tests
- `assets/` — original product image
- `README.md` — bot setup, configuration, and fulfillment limitations
- `.state/` — ignored local SQLite order history, with an automatic first-run backup from the former artifact-local database
- `artifacts/` and `lib/` — existing TypeScript scaffold, not used by the Python bot

## Architecture decisions

- Preserve the supplied bot rather than replace it with an unrelated web interface.
- Keep the supplied catalog, Russian messages, and contact links. Offer CryptoBot/xRocket in USDT and CrystalPay in RUB when its credentials are configured.
- Stars fulfillment is manual: payment confirmation does not transfer Stars.

## Product

Choose a recipient, select a 50/100/150 Stars package, then choose CryptoBot/xRocket (USDT) or configured CrystalPay (RUB). History (`/orders`) shows current statuses and unpaid orders can be cancelled. The user subsequently cancelled the timer and ten-minute payment limit; keep checkout short with payment/check/cancel buttons only. Verified payments after cancellation or historical expiry are retained and flagged.

## User preferences

Continue the uploaded Telegram Stars Bot project.
- No manual payment-check button and no "return to bot" page/button; payment outcomes must arrive automatically in Telegram.
- The user subsequently requested a profile with their orders/statuses, and order numbers only in history, never in checkout or buyer payment-result messages.

## Gotchas

- Do not start a second polling instance with the same Telegram token.
- Payment status is polled from the selected provider only after the buyer taps the check button; health: `/api/bot-healthz`.
- SQLite order storage is local to one running instance; do not scale or publish with durability guarantees without revisiting storage.
- Keep tokens, merchant passwords, and live order data out of version control.
- One notice worker restores pending deliveries from SQLite after restart using a five-second cycle. Do not expire new orders automatically.
- Never treat a buyer redirect, callback value, or untrusted notification as payment proof; query the selected provider API and verify invoice, exact currency-specific amount, and order identity.
- No confirmation is not proof of a declined payment. Orders, purchase flows and cancellation details must stay in private chats, never groups or inline-message contexts.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
