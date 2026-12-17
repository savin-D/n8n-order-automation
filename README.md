# WhatsApp Order Automation with n8n

An order-processing starter project that connects the WhatsApp Business Cloud API to a Node.js/Express service, a local SQLite database, and an optional n8n workflow.

**Repository owner and maintainer:** [@savin-D](https://github.com/savin-D)

**Original project source:** [mubashir-786/n8n-whatsapp-automation](https://github.com/mubashir-786/n8n-whatsapp-automation), republished with permission.

## How it works

1. Meta sends webhook verification requests and incoming WhatsApp messages to the Express server at `/webhook/whatsapp`.
2. The server verifies the configured webhook token, records incoming messages in SQLite, and passes supported text commands to the order processor.
3. Customers can request the seeded menu, ask for help, track their latest order, or submit an order such as `1x2, 3x1`.
4. The bot returns an order summary. `CONFIRM` or `YES` saves the order and sends a confirmation; `CANCEL` or `NO` clears the pending order.
5. After processing a message, the server also attempts to forward its details to the n8n webhook at `/webhook/whatsapp-message`. This integration is optional; the server logs a warning if n8n is unavailable.

Pending order confirmations are held in memory and are lost if the server restarts before confirmation. Confirmed orders, products, customers created by the message processor, and messages are stored in SQLite.

## Requirements

- Node.js 16 or newer
- WhatsApp Business Cloud API credentials for live WhatsApp messaging
- n8n is optional and only needed to use the included workflow export

## Run locally

1. Install the project dependencies:

   ```sh
   npm install
   ```

2. Copy `.env.example` to `.env` (PowerShell users can run `Copy-Item .env.example .env`).
3. Set the values in `.env`. At minimum, configure the WhatsApp access token, phone number ID, webhook verification token, and business name.
4. Start the server:

   ```sh
   npm start
   ```

5. Open `http://localhost:3000` for the setup page. Check `http://localhost:3000/health` to verify that the server is responding.

The database is initialized automatically at `database/orders.db` (or at the path specified by `DB_PATH`). The application seeds four example products on startup.

## WhatsApp webhook setup

1. Make the Node.js server reachable over HTTPS; Meta cannot deliver production webhooks to `localhost`.
2. In your Meta developer app, configure the callback URL as `https://<your-host>/webhook/whatsapp`.
3. Enter the same value for `WHATSAPP_WEBHOOK_VERIFY_TOKEN` in `.env` and in the Meta webhook configuration.
4. Subscribe the app to WhatsApp message events and send a test message to the business number.

The server uses these customer commands:

| Message | Action |
| --- | --- |
| `MENU` or `START` | Show available products |
| `HELP` | Show ordering instructions |
| `TRACK` | Show the latest order status |
| `1x2, 3x1` | Request quantities of product IDs |
| `CONFIRM` or `YES` | Confirm the pending order |
| `CANCEL` or `NO` | Cancel the pending order |

Product IDs are database IDs; check the menu response before placing an order.

## Optional n8n workflow

To run n8n locally, install it and start it in a separate terminal:

```sh
npm install --global n8n
n8n start
```

Import `n8n-workflows/whatsapp-order-automation.json` from the n8n interface at `http://localhost:5678`. Configure `N8N_PROTOCOL`, `N8N_HOST`, and `N8N_PORT` in `.env` so the Express server can reach the n8n webhook. Review and adjust the workflow's URLs for your environment before activating it.

## HTTP endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Server health response |
| `GET` | `/webhook/whatsapp` | Verify the Meta webhook |
| `POST` | `/webhook/whatsapp` | Receive WhatsApp messages |
| `GET` | `/api/orders` | List orders |
| `GET` | `/api/orders/:id` | Retrieve an order |
| `POST` | `/api/orders` | Create an order |
| `PATCH` | `/api/orders/:id/status` | Update an order status |

The customer API route is not included in this published copy. Customer records used by the WhatsApp order processor are still created internally when needed.

## Configuration

See `.env.example` for the available settings:

- `WHATSAPP_API_URL`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, and `WHATSAPP_WEBHOOK_VERIFY_TOKEN`
- `PORT` for the Express server port
- `DB_PATH` for the SQLite database location
- `N8N_PROTOCOL`, `N8N_HOST`, and `N8N_PORT` for the optional n8n integration
- `BUSINESS_NAME`, `BUSINESS_PHONE`, and `BUSINESS_EMAIL` for customer-facing messages

Never commit `.env` or real API credentials. The example environment file contains placeholders only.

## Notes

- This is a starter project, not a production-hardened ordering platform. Protect the HTTP API, configure HTTPS, and review data retention and logging before deploying it publicly.
- There is no `LICENSE` file in this repository; ask the repository owner about reuse terms.
