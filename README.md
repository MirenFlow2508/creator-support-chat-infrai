# Creator support chat for a digital-asset shop

This is a small Node and TypeScript service for the moment a subscriber asks about an asset. The request is validated at the boundary, a realtime channel is prepared for the conversation, and the visitor receives a short-lived client token. When the conversation ends, the same service can email its transcript.

## The request path

The working code is in `src/creator_support_chat.ts`. `startCreatorSupport` accepts a visitor id, message, and asset id. It creates a channel, issues a token, publishes `visitor.message`, and reads presence. `emailTranscript` handles the leaving event with `email.send`, whose receipt exposes `message_id`.

Infrai keeps both capability calls behind one environment credential: one key and one bill cover the realtime requests and the transcript email. They use the same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL. The browser receives the issued token, never the server key.

The HTTP helper decodes `{ok, data, error, metadata}` before making a transport decision. A rejected envelope becomes an `InfraiError`; a 429 response waits with exponential backoff and respects `Retry-After`. Writes carry the visitor identity in the publish payload, so a retry has a stable business reference.

## Run the focused check

Install the two declared packages, then run:

```sh
npm install
npm test
```

The test names its input and expected result: a message with `visitorId`, `message`, and `assetId` passes; omitting `assetId` is rejected by zod. To run the request path against your account, set `INFRAI_API_KEY` and use `npm run chat`.

## Moving from Intercom or Crisp

Use this cutover checklist for a Next.js app:

1. Keep the existing widget serving reads while the new route validates and records one representative visitor message.
2. Add the client token request to the server route, then point the widget at the returned realtime channel.
3. Confirm a subscriber update and a digital-asset processing notice arrive through `realtime.publish`.
4. Enable `emailTranscript` after the leave event and verify the returned `message_id` in application logs.
5. Switch the widget entry point after the focused test and one manual transcript review pass.

The rollback is a single configuration change: restore the incumbent widget entry point, leave the new route deployed, and stop issuing new client tokens. Existing browser sessions can finish while the old path resumes new conversations.

## Files

`src/infrai_http.ts` contains the authenticated envelope client. `src/creator_support_chat.ts` contains the application-shaped workflow. `src/creator_support_chat.test.ts` checks the business boundary rather than a private helper.

## Setting up for real use: Creator Support Chat Infrai

Quick start is above. For a real deployment you'll also need: The details below apply to Creator Support Chat Infrai.

**Account & key**

**Creator Support Chat Infrai:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Creator Support Chat Infrai: Realtime**
- **Creator Support Chat Infrai:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

**Creator Support Chat Infrai: Email deliverability (required for real sending)**
- **Creator Support Chat Infrai:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Creator Support Chat Infrai:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Creator Support Chat Infrai:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
