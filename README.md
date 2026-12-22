<p align="center"><img src="assets/hero.png" alt="VAELORA on three phone screens" width="100%"></p>

# VAELORA

**Know when to go.** VAELORA is a bilingual (English / Arabic) web app for planning walks, runs and hikes across Jordan. It reads the forecast hour by hour and gives the best window for a 30, 60 or 90-minute outing. Its colours follow the real sky over Jordan at that moment.

**Live app:** https://vaelora-chi.vercel.app (install it from the browser as an app)

> The source code is private. This repository only presents the product. All rights reserved.

## What it does
- **A score for every hour** from temperature, feels-like, wind, rain, UV, dust and air quality, and complete 30, 60 and 90-minute outing windows.
- **The sun through the day:** the sun's real height for the place, with sunrise, sunset and the best window drawn along it.
- **My usual time:** before work, after work or a weekend morning, so suggestions only fall inside the times you're free. In Ramadan, iftar sets the times instead.
- **Add to calendar:** the window as a calendar file. The app itself sends no notifications.
- **Take along:** water, a cap, a warm layer, a rain jacket, a dust mask or a light, worked out from the window's weather.
- **30 curated places and trails** in 10 governorates, with maps and elevation profiles.
- **GPS tracking** of walks and runs, a recap, GPX export and share cards. The route stays on the phone.
- **Ask VAELORA**, an assistant that answers from the app's own forecast and place data only.
- **Live Sky design:** every screen wears the sky of the moment (dawn, day, gold, dusk, night, dust, rain). The app opens on its icon's tile, which then wakes into the current sky.

## Screens
| Now | Later, in Arabic | A dusty day |
|---|---|---|
| <img src="assets/home-now-en.png" width="260"> | <img src="assets/home-later-ar.png" width="260"> | <img src="assets/home-dust-en.png" width="260"> |

| Night | My usual time | Explore |
|---|---|---|
| <img src="assets/home-night-en.png" width="260"> | <img src="assets/usual-time-en.png" width="260"> | <img src="assets/explore-en.png" width="260"> |

| Map (Arabic) | Trail | Recap |
|---|---|---|
| <img src="assets/map-ar.png" width="260"> | <img src="assets/trail-en.png" width="260"> | <img src="assets/recap-en.png" width="260"> |

| Opening the installed app | The sun | Share card |
|---|---|---|
| <img src="assets/opening.gif" width="240"> | <img src="assets/sun-en.png" width="300"><br><img src="assets/sun-ar.png" width="300"> | <img src="assets/share-ar.png" width="240"> |

The Home, Explore and map screens use the real Open-Meteo forecast for Amman and Aqaba in December 2026. The trail, recap and share card come from a test walk.

## Privacy
- No accounts. Routes, history and photos stay on the device.
- Raw GPS, routes and history are never sent to the AI provider.
- Weather wording says "good", "favourable" or "less suitable", never "safe".

## Built with
Next.js 16, React 19 and TypeScript; an installable PWA with RTL Arabic; Open-Meteo forecast and air quality; MapLibre and OpenStreetMap; a server-side AI assistant restricted to the app's data; hosted on Vercel.

---

# فيلورا (VAELORA)

**اعرف متى تنطلق.** تطبيق ويب بالعربي والإنجليزي لتخطيط المشي والجري والهايكنج بكل الأردن. بيقرأ توقعات الطقس ساعة بساعة وبيعطيك أحسن وقت لطلعة 30 أو 60 أو 90 دقيقة، وألوانه بتمشي مع السما الحقيقية فوق الأردن.

**التطبيق:** https://vaelora-chi.vercel.app

> الكود المصدري خاص، وهاد المستودع للعرض بس. جميع الحقوق محفوظة.
