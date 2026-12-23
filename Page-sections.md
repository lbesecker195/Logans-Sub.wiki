# Page sections

The page is `views/index.ejs`. The head, header and footer are partials in `views/partials/`.

| Section | What it shows |
| --- | --- |
| [Hero](https://logans-sub.com/) | The headline and a photo that opens monthly checkout, labelled "From $200/mo". The photo plays a camera freeze-frame, with a flash and a viewfinder, when it first appears and each time the mouse moves onto it. |
| [The box](https://logans-sub.com/#the-box) | The six pieces in each parcel: bra, panties, thong bikini, stockings, gift and tattoo stencil. After them come the quarterly plan's special offer items, a piece of leather (a corset) and a piece of latex (a mini dress). It also has the button that opens the lookbook form. |
| [Subscription tiers](https://logans-sub.com/#membership-tiers) | Annual, monthly and quarterly plans, and the onboarding fee. |
| [Loyalty milestones](https://logans-sub.com/#loyalty-milestones) | Tabs for the quarterly bonus and the 1, 5 and 10 year milestones, called "Come Again" in the menus. In the footer, "Free the nip" opens the lookbook form and "just the tip" opens [the 1 year milestone](https://logans-sub.com/#milestone-1yr). |
| [Sub a Friend](https://logans-sub.com/#sub-a-friend) | The referral form. |

## Behavior worth knowing

- **Phones:** below 768px wide, sections marked `.acc-item` become accordions. On larger screens everything is always open.
- **Popup:** the lookbook form is a popup in `index.ejs`. It never opens by itself. Escape or a click on the backdrop closes it.
- **Buy links:** each one opens Stripe checkout. See [[Plans and checkout]].
- **Freeze-frame:** `setUpFreezeFrame` in `public/js/site.js`, styled in `public/css/site.css`. It is skipped for visitors whose device asks for reduced motion.
- **Shared values:** the title, tagline and signup email are in `app.locals.site` in `server.js`.
