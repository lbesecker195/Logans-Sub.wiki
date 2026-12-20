# Analytics

`public/js/analytics.js` sends events from the [landing page](https://logans-sub.com/) to Google Analytics 4 and to [Seriously Simple Analytics](https://seriouslysimpleanalytics.com/).

| Event | When it is sent | Where |
| --- | --- | --- |
| `scroll_depth` | At every 10% of the page, from 10 to 100 | Google Analytics |
| `time_on_page` | Every second for the first minute, then every 5 seconds for an hour | Google Analytics |
| `click_<name>` | On every click of a link, button or other control | Both |

- Each scroll and time mark is sent at most once per page view.
- Time counts only while the tab is showing and its window has focus.
- What people type into the forms is sent to neither.

## Naming clicks

A click is named after the element's `data-track` value. The annual plan's button sends `click_tier_annual`, and the hero photo sends `click_hero_photo`. Without a `data-track` value, the name is the section's id plus the element's text. Names are cut at 40 characters.

## Seriously Simple Analytics

The site uses our shared account, `acct_ssl8gfuynd`, which tells our sites apart by itself. The script loads on the live site only, so local testing stays out of the reports. Set `SSA_ACCOUNT` to try it locally.

Its tag in `views/partials/head.ejs` must keep `data-forms="false"`. Without it, the friends' emails and phone numbers typed into [Sub a Friend](https://logans-sub.com/#sub-a-friend) would be recorded.

## Advertising tags

The Meta Pixel and the TrafficJunky tag are in `views/partials/head.ejs`. The TrafficJunky tag must appear only once per page, and the Meta Pixel has to stay last in the head.
