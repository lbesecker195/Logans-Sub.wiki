# Analytics

`public/js/analytics.js` sends three kinds of event to Google Analytics 4 from the [landing page](https://logans-sub.com/).

| Event | When it is sent |
| --- | --- |
| `scroll_depth` | At every 10% of the page, from 10 to 100 |
| `time_on_page` | Every second for the first minute, then every 5 seconds for an hour |
| `click_<name>` | On every click of a link, button or other control |

- Each scroll and time mark is sent at most once per page view.
- Time counts only while the tab is showing and its window has focus.
- What people type into the forms is never sent.

## Naming clicks

A click is named after the element's `data-track` value. The annual plan's button, for example, sends `click_tier_annual`. Without a `data-track` value, the name is the section's id plus the element's text. Names are cut at 40 characters.

## Advertising tags

The Meta Pixel and the TrafficJunky tag are in `views/partials/head.ejs`. The TrafficJunky tag must appear only once per page, and the Meta Pixel has to stay last in the head.
