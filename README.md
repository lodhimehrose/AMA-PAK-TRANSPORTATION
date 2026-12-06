# AMA PAK Transportation

Website for AMA PAK Transportation — Umrah & Hajj transport in Saudi Arabia:
Jeddah airport pickup, Makkah ⇄ Madinah transfers, hotel transfers, and Makkah / Madinah Ziyarat tours.

## Structure

```
index.html        The whole website (HTML, CSS and JavaScript)
images/           Photos (see the Images section below)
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

## Contact settings

Set near the bottom of `index.html`:

- `WHATSAPP_NUMBER`: Saudi Arabia main bookings, +966 56 180 3464
- `US_WHATSAPP_NUMBER`: USA local support, +1 646-476-0245 (booking requests from "USA" go here)

Email: info@amapaktransportation.com

## Images

All photos are WebP in two sizes; the browser picks the right one for the screen.

```
images/kaaba-page-480/760.webp      Hero book, left page (Makkah)
images/madinah-dome-480/760.webp    Hero book, right page (Madinah)
images/kaaba-day-640/1100.webp      Makkah Ziyarat section
images/madinah-nabawi-640/1100.webp Madinah Ziyarat section
images/camry-760.webp, gmc-760.webp, staria-640.webp   Fleet cards (transparent background)
images/og-image.jpg                 Preview image when the link is shared (WhatsApp, Facebook)
```

Author: Muhammad Mehrose
