# Payment Confirmation Builder (Netlify Standard)

Single-page builder with sticky live preview (right) and optional mail sending via a Netlify Function.

## Deploy

1. Push this folder to a GitHub repo.
2. On Netlify: **Add new site → Import from Git** → pick your repo.
3. Build command: _none_  •  Publish directory: `.`
4. Add environment variables (Site settings → Environment variables):

```
SMTP_HOST=mail.privateemail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=no-reply@alibabastore.online
SMTP_PASS=********            # your mailbox password
FROM_EMAIL=no-reply@alibabastore.online
FROM_NAME=WYATT ALIBABA STORE
# optional:
# ALLOW_CUSTOM_SMTP=true      # allow "custom" mode from the browser
```

5. Deploy the site. Visit `/` to use the builder. The page POSTs to `/api/send-email` which is mapped
   to the function in `netlify/functions/send-email.js` by `netlify.toml`.

## Local test (optional)
```bash
npm i -g netlify-cli
netlify dev
```
Then open http://localhost:8888

> For local, you can create `.env` and run `netlify env:import .env` to set env vars for the site.
