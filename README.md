# AMA PAK Transportation

Website for AMA PAK Transportation — Umrah & Hajj transport in Saudi Arabia:
Jeddah airport pickup, Makkah ⇄ Madinah transfers, hotel transfers, and Makkah / Madinah Ziyarat tours.

## Structure

```
index.html        The whole website (HTML, CSS and JavaScript)
images/           Photos (kaaba-day.jpg is the hero image)
favicon.svg       Browser tab icon
vercel.json       Vercel settings (clean URLs, image caching)
```

It is a static site, so there is no build step.

## Run locally

```
python -m http.server 8080
```

Then open http://localhost:8080

## Deploy on Vercel

1. In Vercel, click **Add New → Project** and import this GitHub repository.
2. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
3. Click **Deploy**.

Every push to `main` redeploys the site automatically.

## Before going live

In `index.html`, replace the placeholders:

- `const WHATSAPP_NUMBER = "9665XXXXXXXX";` (near the bottom) with the real WhatsApp number, digits only with country code
- `+966 5X XXX XXXX` (booking section and footer) with the real phone number
- `info@amapaktransport.com` with the real email address

Author: Muhammad Mehrose
