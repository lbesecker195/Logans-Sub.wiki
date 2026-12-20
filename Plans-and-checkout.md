# Plans and checkout

Subscriptions are paid by mail, with cash or a check. There is no online payment, and nothing about a subscription is sent to the server.

| Plan | Price | Lengths offered |
| --- | --- | --- |
| Annual Devotion | $1,200 a year ($100 a month) | 1 to 3 years |
| Monthly Submission | $200 a month | 1 to 12 months |
| Quarterly Couture | $900 every 3 months ($300 a month) | 1 to 4 quarters |

New members also pay a one-time $150 onboarding fee.

## How the total is worked out

The subscribe popup multiplies the plan's price by the length chosen, then adds the onboarding fee. Two years of the annual plan come to 2 × $1,200 + $150 = $2,550.

## Changing a price

A price is written in three places. Change them together:

1. `SUBSCRIBE_TIERS` and `ONBOARDING_FEE` in `public/js/site.js`
2. The plan cards and the onboarding banner in `views/index.ejs`
3. The plan list in the subscribe popup, also in `views/index.ejs`

See the [lingerie subscription plans](https://logans-sub.com/#membership-tiers) on the live page.
