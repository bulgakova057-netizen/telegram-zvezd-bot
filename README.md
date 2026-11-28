# Telegram Stars Bot

## Подготовка автовыдачи

Добавлены постоянная очередь и симуляция выдачи после подтверждённой оплаты.
По умолчанию `STARS_DELIVERY_MODE=simulate`: TON и Stars не отправляются,
Fragment не вызывается. Для live-режима Fragment готовит запрос, отдельный
V5R1-подписант отправляет одну транзакцию, а Toncenter проверяет её в сети.
В текущей конфигурации live-выдача ограничена 10 TON в сутки, 2.5 TON на заказ
и 10 заказами в сутки. Реальная оплаченная покупка до конца — от платежа до
получения Stars — ещё не проверена.
Инструкция и необходимые данные: [docs/stars-delivery.md](docs/stars-delivery.md).

## CryptoBot, xRocket и CrystalPay

CryptoBot и xRocket выставляют счета в USDT. Сумма рассчитывается по курсу
CryptoBot RUB/USDT с запасом 2% и округляется вверх до цента. CrystalPay создаёт
счёт в RUB и фиксирует способ оплаты из `CRYSTALPAY_METHOD`; запасного перехода
на другой способ нет. Текущая конфигурация использует CrystalPAY B2B, который
может перенаправлять покупателя в Telegram CrystalPay.

Доступность карты и СБП определяется уровнем кассы CrystalPay. Значение
`in.enabled=true` в API не означает, что уровень кассы уже достаточен для
проведения платежа. Перед включением нового способа проверяйте его на
покупательской странице.

Кнопка проверки запрашивает статус у выбранного API. Для CryptoBot/xRocket
проверяется точный статус `paid`; для CrystalPay — `payed`. Во всех случаях
сверяются ID счёта, сумма и данные заказа. Повторная проверка не создаёт повторную выдачу.

Подключение выключено по умолчанию. Для теста добавьте токены от CryptoBot Testnet
и xRocket Testnet в Replit Secrets, затем задайте `PAYMENTS_ENABLED=1` и
`PAYMENTS_MODE=test`. Тестовые платежи не покупают реальные Stars; обработка
выдачи остаётся в режиме `simulate`. CrystalPay в этом режиме запрашивает метод
`TEST`; перед тестом включите тестовые платежи и метод `TEST` в настройках своей кассы.
В live-режиме CrystalPay использует значение `CRYSTALPAY_METHOD` и перед
созданием счёта проверяет, что этот метод включён в кассе. Карта и СБП не
подставляются автоматически, если выбранный метод недоступен.

xRocket использует текущий Pay API (`pay.api.xrocket.exchange`) и маршрут
`GET /api/v1/invoice?invoiceId=...`; прежний `/tg-invoices/{id}` относится к
устаревшему API.

## История и отмена оплаты

- «История заказов» в главном меню или `/orders` — только заказы текущего покупателя.
- Список показывает по пять последних заказов со страницами и актуальными статусами.
- История показывает получателя, пакет, сумму и дату. Новая карточка оплаты
  короткая: необходимые сведения о покупке и две
  кнопки — оплатить / отменить. История остаётся в главном меню.
- По более позднему уточнению пользователя таймер и ограничение в десять минут
  отключены. `ExpirationDate` не передаётся, новые заказы не истекают автоматически.
- Кнопка оплаты открывает счёт выбранного провайдера; подтверждение проверяется сервером бота.
- Неоплаченный заказ можно отменить кнопкой или командой `/cancel <номер>`.
- Статусы: ожидает оплаты, оплата не завершена, оплачен, отменён. Прежние записи
  со статусом «срок оплаты истёк» сохраняются для совместимости.
- Фоновая задача восстанавливает недоставленные уведомления каждые пять секунд.
- Подтверждённый платёж после отмены/срока не теряется: заказ становится оплаченным
  с отметкой о позднем подтверждении; покупатель и настроенный продавец уведомляются.
  Уже открытый счёт CryptoBot или xRocket может быть оплачен после отмены, поэтому
  такая отметка требует ручной проверки продавцом в реальном режиме.

Telegram bot for selecting a recipient and viewing Stars packages, with CryptoBot/xRocket USDT and optional CrystalPay RUB checkout.

## Run

Install dependencies and start the service:

```sh
uv sync
uv run telegram-stars-bot
```

Run the local tests:

```sh
uv run python -m unittest discover -s tests
```

## Required Replit Secret

Add the Telegram bot token through the Replit Secrets interface:

- `TELEGRAM_BOT_TOKEN`

Do not paste the token into chat or commit it to the repository. With only this secret, the bot starts and responds in Telegram; checkout remains unavailable.

## Configure test payments

Add test credentials in Replit Secrets:

- `CRYPTOBOT_TOKEN` from Crypto Pay Testnet.
- `XROCKET_TOKEN` from an xRocket testnet Pay API app.
- Optional `CRYSTALPAY_LOGIN` and `CRYSTALPAY_SECRET` for a CrystalPay cashier.
- Keep `CRYSTALPAY_ENABLED=0` until the intended live method has been verified
  from a buyer's browser; an enabled API method alone does not guarantee checkout access.
- `CRYSTALPAY_METHOD` selects the RUB method (the example defaults to `SBP`;
  `CRYSTALPAY` selects the account's CrystalPAY B2B route).

For CrystalPay, enable its test payment method `TEST` in the cashier; in test mode
the bot forces that method and refuses invoice creation if it is disabled. In live
mode it requires the configured `CRYSTALPAY_METHOD`, so checkout cannot silently
switch to another payment type.
Then set `PAYMENTS_ENABLED=1` and keep `PAYMENTS_MODE=test`. Test payments do not
purchase real Stars; delivery remains in `simulate`.

## Ограничение Telegram для цифровых товаров

Официальная документация Telegram требует использовать Telegram Stars для оплаты
цифровых товаров и услуг, продаваемых внутри ботов и мини-приложений. Внешняя
оплата CrystalPay, CryptoBot или xRocket за цифровой товар внутри Telegram может
привести к ограничениям показа бота в мобильных клиентах. Текущую схему продажи
Telegram Stars через внешние платёжные сервисы нужно отдельно согласовать с
Telegram и CrystalPay; код не может гарантировать одобрение.

Источник: https://core.telegram.org/bots/payments-stars

Optional settings:

- `ADMIN_CHAT_ID` — receive a Telegram message for each paid order.
- `WEB_SERVER_HOST` — defaults to `0.0.0.0`.
- `WEB_SERVER_PORT` — defaults to `PORT`, or `8008` if `PORT` is not set.
- `BOT_DATABASE_PATH` — defaults to `.state/orders.sqlite3` under the project root,
  independent of the workflow's working directory. Relative overrides are project-root relative.
- `BOT_PUBLIC_URL` — absolute public bot-server origin, without a trailing path,
  e.g. `https://<your-domain>`. Development defaults to the workspace's development
  origin. Set this explicitly for a published installation; do not use a development
  URL there.
- `BOT_POLLING_ENABLED=0` — callback-only mode for an isolated test instance.
  Use `0` with `TELEGRAM_WEBHOOK_ENABLED=1` for the current bot. Never poll the same bot
  token concurrently from the main project and a task/testing fork.

## Payment status checks

Payment status is checked only when the buyer presses **Проверить оплату**. The
bot queries the corresponding provider API and checks the stored invoice mapping,
currency-specific amount, and order identity before recording payment. No provider webhook or
browser return is trusted as proof. `/healthz` is available for a basic health check.

## Telegram message delivery

For webhook delivery, use `TELEGRAM_WEBHOOK_ENABLED=1` with `BOT_POLLING_ENABLED=0`.
`BOT_PUBLIC_URL` must be a publicly reachable HTTPS origin; the development domain
is used automatically for the current temporary test setup. The managed Telegram
Bot service routes authenticated POST requests at `/api/telegram/webhook`.

The process registers the webhook on startup without dropping pending messages.
Requests require Telegram's secret header, derived internally from the bot token.
Do not expose that secret or include the bot token in the URL. Completed update
IDs and order-creation request IDs are stored in SQLite to protect retries.
Failed handlers return an error so Telegram can retry. The webhook is deliberately
left registered on shutdown so Telegram can queue messages while the workspace sleeps.
This does not make the development workspace an always-on paid server.

To deliberately switch back, set `TELEGRAM_WEBHOOK_ENABLED=0` and
`BOT_POLLING_ENABLED=1`, then restart the managed bot workflow. Startup removes
the webhook without dropping queued messages before polling begins.

## Fulfillment and storage

The bot records the paid order and sends a photo confirmation to the buyer. If `ADMIN_CHAT_ID` is configured, it also notifies the seller. The actual Stars transfer is not automated by this bot and must be completed by the seller.

SQLite is suitable for a single running instance. On the first start with the new
default path, existing data is backed up from the former artifact-local database
into `.state/orders.sqlite3`; the original is not changed or deleted. The order
schema is migrated transactionally, preserving invoice numbers and notice markers.
This is not a change to a different database provider.

Before running multiple replicas or relying on durable production history, arrange
persistent storage and backups with the user's approval. Never commit `.state/` or
SQLite runtime files. Historical tracked database files remain unchanged by this
work and require a separate, backed-up removal from version control.
