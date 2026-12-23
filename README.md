# DukaanPage

A ready website for your shop, in two minutes. Type your shop name and a few details and get a clean one-page site with a WhatsApp order button.

**Live:** https://dukaanpage.jobscout.workers.dev

## What it does

- A one-page shop site that builds live in the browser as you type
- WhatsApp order button in the hero, on every item, and as a floating button, with the message already filled in
- A shareable link that packs the whole site into the URL, so it opens as a finished website on any phone with no backend
- Download the site as a single HTML file you can host anywhere
- Six colour themes, a light and dark builder, and a phone or wide preview

## How it works

Everything runs in the browser. No server, no database, no sign up. The shareable link base64-encodes the shop details into the URL hash, and opening that link renders the finished site. The same happens for the downloaded file, which carries its own data inside it.

## Run it locally

Open `public/index.html` in a browser, or serve the `public` folder with any static server:

```
python -m http.server 8777 --directory public
```

## Deploy

Cloudflare Workers static assets:

```
npx wrangler deploy
```

## Built for

Embarko Student Challenge by Team DOT.
