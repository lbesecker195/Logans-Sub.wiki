# Running and deploying

## Run it locally

Needs Node.js 20 or later.

```bash
npm install
npm run dev
```

Then open http://127.0.0.1:4080/. The server restarts when `server.js` changes.

## Deploy

```bash
npm run deploy
```

`deploy/deploy.sh` does this:

1. Installs the systemd unit and the nginx site. If nginx rejects the new site file, the previous one is put back and the deploy stops.
2. Copies the app to the server and installs its production packages.
3. Restarts the service and waits up to 15 seconds for [the health check](https://logans-sub.com/health) to answer.

There is no automatic rollback of the app itself. To undo a release, check out the earlier commit and deploy again.

## Connect Stripe

```bash
npm run stripe
```

Paste a Stripe secret key when it asks. `deploy/stripe.sh` saves it on the server in `/etc/logans-sub.env`, readable by root only, restarts the site, turns on the customer portal, and checks that checkout and the portal both open. The key is never printed or saved on your machine.

Run it again to change the key, for example to move from a test key to a live one. A restricted key works if it can write Checkout Sessions and the Customer portal.

Style, script and image links carry a hash of their contents, so visitors to [Logans-Sub.com](https://logans-sub.com/) never get a new page with old files.

## Making a change

1. File an issue.
2. Work on a new branch and open a pull request.
3. Merge, deploy, and update this wiki if what it says has changed.
