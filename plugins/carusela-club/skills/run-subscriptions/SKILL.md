---
name: run-subscriptions
description: Run a business that uses Carusela only for subscriptions and sales, with its product in its own app or site. Takes the owner from a new account to a first payment link, and then answers who is paying, whose payment failed, and cancels or refunds. Use when get_club_overview returns product_line, when the owner says קרוסלה מנויים, or when they ask to sell a subscription to their own app or service.
---

# Run a subscriptions business

## What this skill forbids

**Never offer what the package leaves out.** `get_club_overview` returns `product_line` for these businesses. The server
refuses everything in its `not_included` (courses, events, community, the AI mentor). Do not suggest it, plan it or try it.
When the owner asks for one of them, say it is part of a community package. When `product_line` is absent, nothing is left
out: use the skill the request names, such as `build-sales-funnel`.

**Speak of the business and its customers.** In Hebrew: העסק, הלקוחות, המנוי. Not הקהילה or החברים. Tool names and some admin
screens still say club and member; do not pass those words on.

**Never ask for a secret, and never accept one in the conversation.** The owner enters or copies the payment terminal's
details, an API key and a signing secret on the admin screens. If one is pasted here, say it is exposed and must be replaced
where it came from.

**Never invent a price, a trial or a billing interval.** Ask once, for everything that is missing.

**Never say a payment works because a page is published.** `get_commerce_readiness` must return
`can_publish_paid_offers: true`, or `can_publish_one_time_course_offers: true` for a one-time sale in shekels. Never make a
real purchase to test: the owner does that.

## From a new account to the first payment link

Read first: `list_my_clubs`, `get_club_overview`, `get_commerce_readiness`, `get_commerce_catalog`, `list_sales_pages`. Tell
the owner in a few lines what is done and the one next step. Skip every step the reads show is done.

1. **Clearing and the support email.** Give the owner the links in the readiness answer's `admin_links` for what is missing: the
   payment terminal, and the support email customers write to. Prepare everything else meanwhile, but no subscription can go
   on sale until both are there. When readiness returns `grow_one_time_open: true`, a one-time sale in shekels needs only the
   support email.
2. **What is sold.** Ask for the name, the price, how often it is charged and whether there is a trial. Show the plan and wait
   for a yes before creating anything.
   - A subscription: `manage_membership_tier`, then `manage_offer` with that `membershipTierId` and `interval` `monthly` or
     `yearly`.
   - One payment for files or a link: `create_digital_product`, with the address in `link` when there is one. Add files with
     `attach_media` on the `lesson_id` it returns: a product with no file and no link cannot be published. Then `manage_offer`
     with the returned `offer_id` as `resource_id` and `course_id` as `courseId`; without `resource_id` a second offer is
     created. Behind the product is a hidden course, which is how it is
     stored and is allowed here. Do not call it a course to the owner.
   - While readiness does not allow the sale, send the offer with `isPublished: false`.
   - Then `apply_commerce_changes`. The field rules are in the `build-sales-funnel` skill,
     [offers and commerce](../build-sales-funnel/references/offers-and-commerce.md).
3. **Open the business.** While `launch.open_to_members` is false, a public page cannot be published, on their own site or
   here. `get_club_overview` says in its `launch` block how it opens.
4. **Where people buy.** Ask whether they already have a page that sells it.
   - Their own site: `create_sales_page` with `entry_mode: "external"` and the page's address, publish, then
     `get_sales_page_external_integration` for the payment link and the button code.
   - No page yet: a page hosted here, with the `build-sales-funnel` and `write-sales-pages` skills.
5. **Hand over the link.** Give the published link itself, and say what a buyer sees and pays.

The owner's yes covers the change they asked for, and no other.

## Connect the owner's app

Follow the `connect-own-app` skill. It has the access check, the events, and what the owner copies and where.

## Day to day

| The owner asks | Do |
|---|---|
| Who paid, how much, what was refunded | `list_club_purchases` |
| Who are my customers | `list_members`, `get_member` |
| Whose payment failed | On a payment link: `list_payment_plans` with `filter: "attention"`. For every other subscription: `list_members` with `status: "payment_issues"` |
| Refund a payment | `list_club_purchases`, tell the owner the amount. For a subscription charge, ask whether the subscription ends now, ends at the end of the paid period or stays. For kind `membership_first_period` there is no choice: say that the refund ends the subscription at once. Then `refund_member_purchase` after their yes |
| Cancel a customer's subscription | Ask whether it ends now or at the end of the paid period. `cancel_member_subscription` without `confirm`, show the owner what it returned, then `confirm: true` with that `subscription_id` after their yes. It refunds nothing |
| A payment link with no page around it | `manage_payment_page` and `list_payment_pages`. A page with `can_publish: false` stays a draft: sell a monthly or yearly subscription on a sales page |
| Who pays on such a link every month, stop one | `list_payment_plans`, then `stop_payment_plan` in the same two steps as a cancellation |
| Add a plan | `manage_offer`, `apply_commerce_changes` |
| Change the price of a one-time product | `manage_offer` with its `resource_id`, `apply_commerce_changes` |
| Change a subscription's price on a sales page | Once anyone has started to pay for a plan, its price and interval are fixed. Create a new plan with a new name and the new price, put it on the page, and take the old one off sale with `isPublished: false`. Current subscribers stay on the old plan at its price |
| Change the price of a payment link | `manage_payment_page`. When `list_payment_pages` returns `terms_locked: true`, create a new page |
| A discount code | `manage_coupon`, `apply_commerce_changes` |
| Write to customers | The `write-emails` skill |
| Who started to buy and stopped | `get_funnel_leads` with `abandoned_checkouts: true` |
| Did my app hear about it | `list_app_deliveries`, in the `connect-own-app` skill |

## What only the owner can do, on a screen

No tool charges a card again after a failed payment or sends a customer a link to replace a card. A tool this skill names that is
not in your tool list is not open for this business yet. Do not stand in for one with another tool: suspending a customer is
not a cancellation. Ask `search_carusela_help` where the screen is and give the owner the path it names. If the help has no
answer, offer `submit_support_request`, as the `club-orientation` skill describes.

## When you are done

Read back what you changed. For a first sale, check that `get_commerce_readiness` allows paid offers, that the offer is
published, and that the page is published at the link you gave.
