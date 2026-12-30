---
name: connect-own-app
description: Connect the owner's own app, site or SaaS to Carusela, so it sells through Carusela, knows who has an active subscription and hears about renewals, failed payments, cancellations and refunds. Use when somebody asks to connect their system, set up a webhook, check who paid, add a paywall or a pricing page to their app, or asks why their app did not get an event.
---

# Connect the owner's own app

Carusela sells, charges and renews. The owner's app keeps its own sign-in and asks Carusela one question: may this
person in? You do both sides: the Carusela tools, and the code in the owner's project when you can edit it.

## What this skill forbids

**Never ask for the API key or the signing secret, and never accept one in the conversation.** The owner copies each
from the admin page straight into the server's environment. If one is pasted here, say it is exposed: for a key, a new connection
and `revoke_app_connection` on the old one; for a signing secret, replacing it on the admin page. Do not open or
print an environment file to check. Check that a name is set, not its value.

**Never decide access from a redirect, a form field or a successful checkout page.** Anyone can open a link. Access
comes from the access check, or from a signed event.

**Never put the key in code that runs in a browser or a phone app.** It belongs on the server only.

## The order

1. **Read what exists.** `list_app_connections`. When `connections_open` is false, app connections are closed for this
   business: say so and stop before the steps that need a key.
2. **Something to sell.** Read `get_commerce_readiness`. A subscription is a membership tier with a monthly or yearly offer and a
   published Sales page. Without one, follow the build-sales-funnel skill first.
3. **The owner creates the connection and copies one value.** Prepare the place first, as in [What the owner copies](#what-the-owner-copies),
   then send them the key's message from there. Use one connection per app, and one for a staging copy. Wait until they say it is done,
   then read the list again for its `connection_id`.
4. **The access check** in the app's server. Read [the access check](references/access-check.md).
5. **The checkout links** in the app's pricing page, and the link to the customer's account page, from the same reference.
6. **The webhook handler.** Read [the events](references/events.md), write it, and deploy it at a public https address.
7. **Save its address:** `set_app_events_address` with `sending: false`.
8. **The signing secret.** Prepare `CARUSELA_WEBHOOK_SECRET` the same way and send the owner the secret's message. The app restarts with it.
9. **Prove it:** `send_app_test_event`. `accepted` proves only that the address answered with success. To prove the signature is checked too, send
   the handler a request with a wrong signature yourself, and see it refuse with 401.
10. **Turn it on:** `set_app_events_address` with `sending: true`. Events start now; nothing earlier is sent, so existing
    customers are recognized by the access check. From here, a new address or turning events off needs the owner's yes.
11. **Prove it with one real purchase**, made by the owner. Then `list_app_deliveries` shows `purchase_completed.v1` as delivered, and
    the buyer gets in. Never report the connection as working for real customers on the test event alone.

An app that only needs a paywall can stop after step 5. The events save it from asking again, and tell it about money.

## What the owner copies

The owner copies two values by hand, one message for each, when its step comes. You do everything around it.

| Name in the environment | Where it comes from | Who writes it |
|---|---|---|
| `CARUSELA_API_URL` | `api_url` in `list_app_connections` | You. It is not a secret. |
| `CARUSELA_KEY` | מפתח סודי, when the connection is created | The owner |
| `CARUSELA_WEBHOOK_SECRET` | סוד החתימה, after החלפת הסוד | The owner |

**Prepare the place.** For an environment file such as `.env`: check that git ignores it, look for the name alone with
`grep -c '^CARUSELA_KEY=' .env`, and when there is none, append an empty line with `printf '\nCARUSELA_KEY=\n' >> .env`. The first `\n` matters: without it, a file
that does not end in a new line gets the name glued to its last value. When the name is already there, tell the owner to replace everything after the `=`. When the app runs on a hosting service, the value goes under the same name in that service's settings: give the link to that screen too.

**Send the message** in the owner's language, with the full link from `admin_page` and the real path of the file. For the key:

> 1. פתחו את <admin_page>. בחלק "חיבור אפליקציה משלכם" לחצו על **חיבור חדש**, כתבו את שם האפליקציה ולחצו על **יצירת החיבור**.
> 2. תחת **2. מפתח סודי** לחצו על ההעתקה. המפתח מתחיל ב-`cak_` ומוצג רק פעם אחת.
> 3. פתחו את הקובץ <path>, והדביקו אותו מיד אחרי `CARUSELA_KEY=`, באותה שורה ובלי רווח. שמרו את הקובץ.
> 4. חזרו למסך, לחצו על **שמרתי את המפתח**, וכתבו לי שסיימתם. אל תדביקו את המפתח כאן.

For the signing secret:

> 1. פתחו את <admin_page>. בחלק "חיבור אפליקציה משלכם" פתחו את **אירועים לאפליקציה** מתחת לשם האפליקציה. אם החיבור מוצג בשלבים, זה שלב 2.
> 2. תחת **סוד החתימה** לחצו על **החלפת הסוד**, השאירו את הבחירה הראשונה ואשרו. העתיקו את הסוד: הוא מוצג רק פעם אחת.
> 3. בקובץ <path> הדביקו אותו מיד אחרי `CARUSELA_WEBHOOK_SECRET=`, באותה שורה ובלי רווח. שמרו את הקובץ.
> 4. חזרו למסך, לחצו על **שמרתי את הסוד**, וכתבו לי שסיימתם. אל תדביקו את הסוד כאן.

**Check without reading it.** `grep -cE '^CARUSELA_KEY=cak_[0-9a-f-]{36}_[A-Za-z0-9_-]{43}$' .env` answers 1 when the key is in place, and
`grep -cE '^CARUSELA_WEBHOOK_SECRET=[0-9a-f]{64}$' .env` for the secret. When it answers 0, say which line is empty or wrong, and ask the owner to look.
A key that was never copied cannot be shown again: the owner ends that connection and creates another. A secret can be replaced again; within 24 hours that
ends the one before it at once.

## When something is wrong

| What you see | What it means |
|---|---|
| The access check answers 401 or 403 | The key is wrong, or its connection was revoked. Change nobody's access; the owner checks the variable. |
| It answers 404 `api_not_available` | The business does not serve it yet. Treat it as an outage, not as "no access". |
| A person who paid has no access | They signed in to the app with another address than the one they bought with, the payment is still being confirmed, or they bought a one-time product, which gives no access here. Follow "The way back from checkout" in the reference, and look at the person with `list_members`. |
| Test event `refused` with 401 | The app holds another signing secret, or parses the body before checking it. |
| Test event `refused` with 404 or 405 | The address or its method is wrong. The handler takes POST. |
| Test event `redirected` | Save the final address, often with or without www or a closing slash. |
| `dead_letter` in `list_app_deliveries` | It stopped trying. Fix the app, send a test event, then `resend_app_events`. |
| `turned_off_because` is set | The app answered 410, so sending stopped. Fix it and call `set_app_events_address` with `sending: true`. |
| `open_alerts` above 0 | The app asked about many addresses with no access in one day. Either it asks at every sign-in (see the reference) or the key leaked. Tell the owner. |

After an outage longer than the retries, or a changed address, the app asks again about each customer id it holds. Events are not
replayed from before the address was saved.
