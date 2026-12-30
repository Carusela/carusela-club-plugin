# The events

Carusela sends a POST with a JSON body to the saved address, usually within minutes. It can arrive more than once and out of order.

| Header | Holds |
|---|---|
| `X-Carusela-Timestamp` | Unix seconds, part of what is signed |
| `X-Carusela-Signature` | `v1=<hex>`, or two separated by a comma for 24 hours after the secret is replaced |
| `X-Carusela-Connection` | The connection's id |
| `X-Carusela-Event-Id`, `X-Carusela-Event-Type` | The same as `event_id` and `type` in the body |

The signature is HMAC-SHA256 over the timestamp, a dot and the body exactly as received, with the secret used as plain text (not decoded from hex).
Read the raw body before any JSON parser: in Express `express.raw({ type: "application/json" })`, in a Next.js route `await request.text()`.
The sample takes the headers of either: a `Headers` object, or Node's and Express's `req.headers`.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyCaruselaEvent(rawBody, headers, secret) {
  const header = (name) => String((typeof headers.get === "function" ? headers.get(name) : headers[name]) ?? "");
  const timestamp = header("x-carusela-timestamp");
  if (!secret || !/^\d+$/.test(timestamp) || Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
  const expected = createHmac("sha256", secret).update(timestamp + "." + rawBody).digest();
  return header("x-carusela-signature").split(",").some((entry) => {
    const [version, hex] = entry.trim().split("=");
    const given = Buffer.from(hex ?? "", "hex");
    return version === "v1" && given.length === expected.length && timingSafeEqual(given, expected);
  });
}

export async function receiveCaruselaEvent(rawBody, headers, { secret, saveOnce }) {
  if (!verifyCaruselaEvent(rawBody, headers, secret)) return 401;
  const event = JSON.parse(rawBody);
  if (event.is_test) return 200;
  await saveOnce(event);
  return 200;
}
```

`saveOnce` is the app's own, in one database transaction:

1. Insert `event_id` into a table where it is unique. If it is already there, stop: it was handled.
2. Update the customer's row for `customer_id` with `access` and `revision`, only when `revision` is higher than the stored one.
3. Record a payment or a refund even when its `revision` is not higher.
4. For a `customer_id` the app does not know, keep the event. The buyer is matched when they sign in and the access check by email returns the same id.
   Events hold no name, address or phone.

If it throws, answer 500 and the event is sent again.

| The app answers | What Carusela does |
|---|---|
| 2xx | Done |
| 408, 429, 5xx, or nothing in ten seconds | Tries again later, then stops |
| Any other 4xx, or a redirect | Stops; `resend_app_events` sends it again after a fix |
| 410 | Turns sending off |

## The body

```json
{
  "event_id": "3e9a6c1d-7b42-4f0e-a8d5-1c2b3a4d5e6f",
  "type": "subscription_renewed.v1",
  "occurred_at": "2026-12-14T10:00:00Z",
  "is_test": false,
  "recovered": false,
  "customer_id": "cus_4k9v2m7q1x8d3h6t0b5n2r7c9w",
  "revision": 18,
  "access": { "access": true, "rights": [], "plans": [] },
  "data": { "subscription_id": "0b7e4a8e-91d2-4c33-8f0e-2a5d6c7b8e91", "charge_id": "5a6b7c8d-1234-4abc-8def-1234567890ab", "amount_agorot": 9900, "currency": "ILS" }
}
```

`access` has the shape of the access check's answer, so one function in the app can apply both.

| `type` | When | Worth reading in `data` |
|---|---|---|
| `purchase_completed.v1` | A membership was bought, a trial started, or a signed-in customer paid a one-time order | `offer_id`, `amount_agorot`, `is_trial` |
| `subscription_renewed.v1` | A renewal was charged | `amount_agorot`, `charge_id` |
| `payment_failed.v1` | A renewal charge failed | `attempt_number`, `grace_ends_at` |
| `cancel_scheduled.v1` | The plan will end when its paid period does | `access_ends_at` |
| `subscription_cancel_withdrawn.v1` | That cancellation was taken back | |
| `subscription_updated.v1` | The plan changed, or a change is scheduled | `plan_id`, `effective_at` |
| `refunded.v1` | A refund went through | `amount_agorot`, `refund_id` |
| `access_ended.v1` | The customer's last right is gone | `reason` |
| `access_changed.v1` | Access changed for another reason, such as a gift | `reason` |

**Take access away only by `access`**, never by the event's name: after `payment_failed.v1`, `cancel_scheduled.v1` or a refund the customer may still have it.
With `access_changed.v1` and reason `binding_ended` the id is over: clear it and ask by email at the next sign-in. Ignore types and fields the app does not know.
**Before closing access at an end date an event gave** (`ends_at`, `access_ends_at` or `grace_ends_at`), ask the access check by `customer_id` once and apply
its answer: it holds the current right, also after a trial or a grace period. If that answer is no access, close it even when the last event said otherwise. A
later event with a higher `revision` applies as usual.
On any other doubt, ask it too.
