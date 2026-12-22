# Plans and checkout

Members pay online with Stripe. Each buy link on [Logans-Sub.com](https://logans-sub.com/) opens `/checkout/<plan>`, which starts a Stripe Checkout subscription and sends the buyer there. Cards are entered on Stripe's page and never reach our server.

| Plan | First payment | Then |
| --- | --- | --- |
| Annual Devotion | $1,350 | $1,200 every year |
| Quarterly Couture | $1,050 | $900 every 3 months |
| Monthly Submission | $350 | $200 every month |

The first payment is the plan's price plus the one-time $150 onboarding fee. Renewals are the plan's price alone, until the member cancels.

Quarterly Couture has a special offer: a piece of leather and a piece of latex added to the parcel every month, at no extra charge.

## Which plan a link opens

- The three [subscription tiers](https://logans-sub.com/#membership-tiers) open their own plans.
- Every other buy link opens the monthly plan: the hero photo, both logos, the header's "Sub, Buy Now" button and the footer's "Sub, Subscribe" link. This is `checkout.any` in `server.js`.

Checkout takes shipping addresses in every country Stripe supports. No shipping charge is added.

## Cancelling

"Manage or Cancel Subscription" in the footer opens `/manage`, Stripe's customer portal. Members enter their email, get a sign-in link, and can cancel, change their card or address, and see receipts. Cancelling stops the next renewal; the period already paid for runs to its end.

The site turns the portal on in the Stripe account the first time `/manage` is opened, so there is nothing to set up in Stripe's dashboard.

## When checkout is unavailable

Without a Stripe key, or if Stripe refuses one, buy links bring visitors back to the page with a "checkout unavailable" message. See [[Running and deploying]] for connecting a key.

## Changing a price

Change `PLANS` and `ONBOARDING_FEE` in `server.js`, and the plan cards in `views/index.ejs`, together.
