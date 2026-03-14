# MySMSGate

**[mysmsgate.net](https://mysmsgate.net)** — SMS gateway SaaS that turns your Android phone into an SMS API.

Send and receive SMS programmatically through your own phone number using a simple REST API. No Twilio, no monthly fees — just your Android device and an API key.

## Features

- **REST API** — send SMS via `POST /api/v1/send` with Bearer token auth
- **Multiple devices** — connect several Android phones, each with its own SIM
- **Dual SIM** — choose which SIM slot to send from
- **Inbox sync** — receive incoming SMS via webhook or poll
- **Conversations** — web-based chat UI grouped by phone number
- **Auto-pause** — carrier spam detection pauses device automatically
- **Real-time status** — battery, signal, SIM info via WebSocket heartbeat
- **FCM wake-up** — push notification wakes offline devices to send queued SMS

## Quick Start

1. Sign up at [mysmsgate.net](https://mysmsgate.net/auth/register)
2. Get your API key from the dashboard
3. Install the Android app on your phone
4. Send your first SMS:

```bash
curl -X POST https://mysmsgate.net/api/v1/send \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"to": "+1234567890", "message": "Hello from MySMSGate!"}'
```

## API Documentation

Full API docs: [mysmsgate.net/docs](https://mysmsgate.net/docs)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/send` | POST | Send SMS |
| `/api/v1/history` | GET | SMS history |
| `/api/v1/status` | GET | Account status |
| `/api/v1/balance` | GET | SMS balance |
| `/api/v1/devices` | GET | Connected devices |

## Use Cases

- Appointment reminders
- Two-factor authentication
- Order notifications
- Marketing campaigns
- Customer support
- IoT alerts

## Pricing

No monthly subscription. Pay only for SMS credits:

| Package | SMS | Price |
|---------|-----|-------|
| Small | 100 | $3 |
| Medium | 500 | $12 |
| Large | 1,000 | $20 |

## Blog

Guides, tutorials, and comparisons: [mysmsgate.net/blog](https://mysmsgate.net/blog)

## Links

- Website: [mysmsgate.net](https://mysmsgate.net)
- API Docs: [mysmsgate.net/docs](https://mysmsgate.net/docs)
- Android App: [Google Play](https://play.google.com/store/apps/details?id=us.blizzardtrade.mysmsgateway)
- Privacy Policy: [mysmsgate.net/privacy](https://mysmsgate.net/privacy)

## License

Proprietary. All rights reserved.
