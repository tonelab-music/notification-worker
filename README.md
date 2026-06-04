# notification-worker

Multi-channel notification delivery for Tonelab Music. Dispatches push notifications, SMS, and in-app alerts based on user preferences.

## Stack

- **Runtime**: Node.js 20 (TypeScript)
- **Push**: Firebase Cloud Messaging (FCM)
- **SMS**: Twilio
- **Queue**: AWS SQS
- **CI/CD**: GitHub Actions → AWS Lambda

## Notification types

| Type | Channels | Trigger |
|---|---|---|
| `order_shipped` | Push, SMS, In-app | Carrier scan |
| `drop_live` | Push, In-app | New Tone Box drop goes live |
| `back_in_stock` | Push, Email | Waitlisted item restocked |
| `subscription_renewal` | Push, SMS | 3 days before renewal |
| `price_drop` | Push, In-app | Wishlist item price reduced |

## Respecting preferences

Each notification type checks `user-api` for the user's channel preferences before dispatching. Users can opt out per-channel and per-type.

## Local development

```bash
npm install
cp .env.example .env
npm run dev
```

## Environment variables

| Variable | Description |
|---|---|
| `FIREBASE_CREDENTIALS` | Base64-encoded Firebase service account JSON |
| `TWILIO_ACCOUNT_SID` | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | Twilio auth token |
| `TWILIO_FROM_NUMBER` | Sender phone number |
| `NOTIFICATION_QUEUE_URL` | SQS queue URL |
| `USER_API_URL` | URL for preference lookups |

## Project structure

```
src/
  providers/
    push/         # FCM integration
    sms/          # Twilio integration
    email/        # Passthrough to email-service
  templates/      # Notification copy (title + body per type)
  queues/         # SQS consumer
  types/          # Shared types
tests/
  test_dispatch.ts
  test_preferences.ts
```
