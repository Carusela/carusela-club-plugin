# The access check and the checkout links

## Who may in

```
POST $CARUSELA_API_URL/access
Authorization: Bearer $CARUSELA_KEY
Content-Type: application/json

{ "email": "dana@example.com" }        or        { "customer_id": "cus_..." }
```

Exactly one of the two. The email is one the app's own server just verified for its signed-in user, never one a browser sent.

```json
{
  "access": true,
  "customer_id": "cus_4k9v2m7q1x8d3h6t0b5n2r7c9w",
  "revision": 17,
  "rights": [{ "tier_id": "6f1c0b52-2f2e-4c55-9a51-7c0d1a3e9b10", "tier_name": "Pro", "rank": 2, "source": "subscription", "ends_at": null }],
  "plans": [{ "billing_status": "active", "interval": "monthly", "current_period_end": "2027-01-14T10:00:00Z", "cancel_at_period_end": false }],
  "checked_at": "2026-12-14T10:00:03Z"
}
```

- **Decide from `rights`**: any right is access, and `tier_id` says which plan. `plans` is for showing billing details only. A customer whose renewal failed
  can still have access, and a trial or a gift is a right with no payment behind it.
- With no access the answer is `access: false` with nothing else filled in, and it is the same for an address nobody knows.
- **Rely on this check for plans, not for one-time purchases.** A one-time purchase alone answers no access, Bit included, and one made without signing in
  sends no event. A plan sold on a payment page without an account answers no access too, and signing in does not open it.
- **One buyer needs a single sign-in.** A membership accepted as an extra offer right after a one-time purchase answers no access until that buyer signs
  in once on the business's Carusela address, with the email they bought with.
- **Store `customer_id` beside the user** and ask by it from then on. It ends when the customer changes their address: the answer is then no access, so
  drop the id and ask once by the verified email.

```js
export async function readAccess(selector) {
  let response;
  try {
    response = await fetch(process.env.CARUSELA_API_URL + "/access", {
      method: "POST",
      headers: { Authorization: "Bearer " + process.env.CARUSELA_KEY, "Content-Type": "application/json" },
      body: JSON.stringify(selector),
      signal: AbortSignal.timeout(10_000),
    });
    if (response.status === 200) return { state: "known", answer: await response.json() };
  } catch {
    return { state: "unknown" };
  }
  return { state: response.status === 401 || response.status === 403 ? "key_refused" : "unknown" };
}
```

**Unknown is not "no".** On a timeout, 429, 503 or any 5xx keep the last answer until it expires, honour `Retry-After`, and ask the user to try
again. Never delete what the app knows. Cache an answer for up to 60 seconds, 10 seconds for no access, and never past the earliest `ends_at`.

**When to ask by email:** a user's first sign-in, the return from checkout, and a "check my membership" button. Not at every sign-in: a key may ask about 100
addresses with no access a day, and after that every email lookup answers 429 until the next day, a new buyer's too.

## The checkout links

```
GET $CARUSELA_API_URL/offers?limit=50
Authorization: Bearer $CARUSELA_KEY
```

Each offer has `name`, `price_agorot` (9900 is 99.00), `currency`, `interval`, `tier_id` and `checkout_url`. Link the app's buy button to
`checkout_url`. While `next_cursor` is not null, ask again with `cursor`. An offer is listed while the checkout of its Sales page is open. One that leaves the list takes nothing from
those who bought it.

## The customer's account page

Link "manage my subscription" to `/account/billing` on the business's own Carusela address, where the customer signs in with the address they bought with and
changes the card, sees receipts or cancels. `?return=` with the encoded https address of the app adds a link back, when that site is one the business published among its
links. Open the page once before linking to it: it is always open for a subscriptions business, and in other clubs the Carusela team opens it.

## The way back from checkout

The buyer should use the address they sign in to the app with. Say so beside the button. When they come back, ask by their verified email.

**Never turn away a buyer who has just paid.** When someone comes back from checkout and the answer is no access, the payment may still be on its way.
Show "we're confirming your payment", ask again every 10 seconds for two minutes, and keep a "check again" button. A 429 there
is not a "no": a key asks about 30 emails a minute, so wait for `Retry-After` and keep showing the same message. If the answer is still no, ask them to
sign in once on the business's Carusela address with the email they bought with, and then check again.
