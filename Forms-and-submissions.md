# Forms and submissions

| Form | Endpoint | Collects |
| --- | --- | --- |
| [Sub a Friend](https://logans-sub.com/#sub-a-friend) | `POST /api/leads/referral` (JSON) | A friend's email and phone number |
| Lookbook, opened from [the box section](https://logans-sub.com/#the-box) | `POST /api/leads/lookbook` (multipart) | Email, an 18+ confirmation and one photo |

Each submission is saved as one line of JSON in a file on the server. The app does not send any email or text message.

## Checks

- Each visitor address can submit 20 times in 10 minutes.
- A hidden field catches bots. They are told the submission worked, but nothing is saved.
- Photos can be up to 15 MB: JPEG, PNG, WebP, GIF, HEIC or AVIF. The type is read from the file's own bytes, not its name.

## Privacy

- Photos get random names and are never served over the web.
- Submissions and photos are readable only by the app's own user on the server.
- `data/`, where photos are copied on a developer's machine, is ignored by git. Never commit anything from it.
