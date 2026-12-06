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

```
images/kaaba-page.jpg              Hero book, left page (Makkah)
images/madinah-dome.jpg            Hero book, right page (Madinah)
images/kaaba-day.jpg               Makkah Ziyarat section
images/madinah-masjid-nabawi.jpg   Madinah Ziyarat section
images/camry.webp, gmc.webp, staria.webp   Fleet cards (transparent background)
```

Author: Muhammad Mehrose
