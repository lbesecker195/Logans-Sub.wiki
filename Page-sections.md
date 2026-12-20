# Page sections

The page is `views/index.ejs`. The head, header and footer are partials in `views/partials/`.

| Section | What it shows |
| --- | --- |
| [The box](https://logans-sub.com/#the-box) | The five pieces in each parcel: bra, panties, thong bikini, gift and tattoo stencil. It also has the button that opens the lookbook form. |
| [Subscription tiers](https://logans-sub.com/#membership-tiers) | Annual, monthly and quarterly plans, and the onboarding fee. |
| [Loyalty milestones](https://logans-sub.com/#loyalty-milestones) | Tabs for the quarterly bonus and the 1, 5 and 10 year milestones. |
| [Sub a Friend](https://logans-sub.com/#sub-a-friend) | The referral form. |

## Behavior worth knowing

- **Phones:** below 768px wide, sections marked `.acc-item` become accordions. On larger screens everything is always open.
- **Popups:** the lookbook form and the subscribe instructions are popups in `index.ejs`. Neither opens by itself. Escape or a click on the backdrop closes them.
- **Subscribe links:** any link to `#subscribe` opens the subscribe popup. A `data-tier` on the link picks the plan.
- **Shared values:** the title, tagline and signup email are in `app.locals.site` in `server.js`.
