<p align="center"><img src="assets/hero.png" alt="VAELORA on three phone screens: Home, Living trail, and Where to go in Arabic" width="100%"></p>

# VAELORA

**Know when to go.** VAELORA is a bilingual (English / Arabic) web app for planning walks, runs and hikes across Jordan. It reads the forecast hour by hour and gives the best window for a 30, 60 or 90-minute outing. Its colours follow the real sky over Jordan at that moment.

**Live app:** https://vaelora-chi.vercel.app (install it from the browser as an app)

> The source code is private. This repository only presents the product. All rights reserved.

## What it does
- **A score for every hour** from temperature, feels-like, wind, rain, UV, dust and air quality, and complete 30, 60 and 90-minute outing windows.
- **Where to go:** the nearest place and the best one, side by side, with distance, time and score. When there is little nearby, the search widens by itself up to 50 km and says how far it looked.
- **Living trail:** five short trails on their real terrain in 3D, under the sun of any hour. It shows which parts are in the sun or in shade, and when to set off to reach the highest point before the sun leaves it.
- **One workout:** no choosing between walking and running before you start. The app reads it from the recorded speed, and you can correct it afterwards.
- **The sun through the day:** the sun's real height for the place, with sunrise, sunset and the best window drawn along it.
- **My usual time:** before work, after work or a weekend morning, so suggestions only fall inside the times you're free. In Ramadan, iftar sets the times instead.
- **Add to calendar:** the window as a calendar file. The app itself sends no notifications.
- **Take along:** water, a cap, a warm layer, a rain jacket, a dust mask or a light, worked out from the window's weather.
- **30 curated places and trails** in 10 governorates, with maps and elevation profiles.
- **GPS tracking**, a recap, GPX export and share cards. The route stays on the phone, and when no position comes through, the screen says what would help.
- **Ask VAELORA**, an assistant that answers from the app's own forecast and place data only.
- **Few words:** a screen answers one question, a place appears once, and the notes behind the figures sit in one closed row.
- **Live Sky design:** plans, places and recordings wear the sky of the moment (dawn, day, gold, dusk, night, dust, rain), over a colour for each screen: violet for Home, blue for Explore, teal for the map. The app opens on its icon's tile, which then wakes into the current sky.

## Screens
| Now | Where to go | Where to go from Zarqa, in Arabic |
|---|---|---|
| <img src="assets/home-now-en.png" width="260" alt="Home in Aqaba: good to go now, the workout length, the weather and how much water to take"> | <img src="assets/where-to-go-en.png" width="260" alt="Where to go from Central Amman: the nearest place at 0.6 km scores 50, the best one now at 4.9 km scores 80"> | <img src="assets/where-to-go-ar.png" width="260" alt="Where to go in Arabic from Zarqa: the nearest place is 21 km away and the best 22 km"> |

| Living trail, last sun | Living trail, afternoon | A trail |
|---|---|---|
| <img src="assets/living-trail-ar.png" width="260" alt="The Rummana trail in Dana at 17:31, part of it in shade, with the times to set off and arrive"> | <img src="assets/living-trail-en.png" width="260" alt="The Ibex Trail in Mujib at 15:09, the whole trail in the sun"> | <img src="assets/trail-en.png" width="260" alt="Shaq al-Reesh Trail in Dana: distance, time, climb, difficulty and the Living trail card"> |

<p align="center"><img src="assets/living-trail-desktop.png" width="800" alt="Living trail on a desktop: Shaq al-Reesh in Dana just before its last sun"></p>

| Later, in Arabic | A dusty day | Night |
|---|---|---|
| <img src="assets/home-later-ar.png" width="260" alt="Arabic Home in Aqaba: the best window starts at 19:00, and at 21:00 for running"> | <img src="assets/home-dust-en.png" width="260" alt="Home in Central Amman under light dust: fair until 09:40, with a warm layer and a mask to take along"> | <img src="assets/home-night-en.png" width="260" alt="Home in Aqaba at night, in dark theme: good until 20:10"> |

| My usual time | Explore | Map, in Arabic |
|---|---|---|
| <img src="assets/usual-time-en.png" width="260" alt="Plan preferences with After work chosen"> | <img src="assets/explore-en.png" width="260" alt="Explore: the three nearest places around Central Amman, then filters for all 30"> | <img src="assets/map-ar.png" width="260" alt="Arabic map of places near Central Amman, in dark theme"> |

| Recap | Share card | Opening the installed app |
|---|---|---|
| <img src="assets/recap-en.png" width="260" alt="Recap of a walk read from its speed, with a switch to change it to running"> | <img src="assets/share-ar.png" width="240" alt="Arabic share card with the route hidden for privacy"> | <img src="assets/opening.gif" width="240" alt="The app opens on its icon, which wakes into the current sky"> |

| The sun, morning | The sun, dusk |
|---|---|
| <img src="assets/sun-en.png" width="380" alt="The day's sun with sunrise, sunset and the best window"> | <img src="assets/sun-ar.png" width="380" alt="The same card in Arabic, near sunset"> |

The Home, Where to go, Explore, map and trail screens use the real Open-Meteo forecast for December 2026. The recap and the share card come from a simulated walk.

## Privacy
- No accounts. Routes, history and photos stay on the device.
- Your exact position stays on the phone. VAELORA's server only sees an area of about 2 km, for the forecast.
- Raw GPS, routes and history are never sent to the AI provider.
- Weather wording says "good", "favourable" or "less suitable", never "safe".

## Built with
Next.js 16, React 19 and TypeScript; an installable PWA with RTL Arabic; Open-Meteo forecast and air quality; MapLibre and OpenStreetMap; a server-side AI assistant restricted to the app's data; hosted on Vercel.

---

# فيلورا (VAELORA)

**اعرف متى تنطلق.** تطبيق ويب بالعربي والإنجليزي لتخطيط المشي والجري والهايكنج بكل الأردن. بيقرأ توقعات الطقس ساعة بساعة وبيعطيك أحسن وقت لطلعة 30 أو 60 أو 90 دقيقة، وألوانه بتمشي مع السما الحقيقية فوق الأردن.

**التطبيق:** https://vaelora-chi.vercel.app

- **وين تطلع؟** أقرب مكان إلك وأحسن مكان، جنب بعض، مع المسافة والوقت والمؤشر. وإذا ما في أماكن كفاية حواليك، البحث بيوسع لحاله لحد 50 كم.
- **المسار الحي:** خمس مسارات قصيرة على تضاريسها الحقيقية ثلاثية الأبعاد، تحت شمس أي ساعة، ومعها متى تنطلق لتوصل أعلى نقطة قبل ما تغيب عنها الشمس.
- **تمرين واحد:** ما في داعي تختار مشي أو جري قبل ما تبدأ. التطبيق بيعرفها من سرعتك، وبتقدر تصححها بعدين.
- **كلام قليل:** كل شاشة بتجاوب على سؤال واحد، والتفاصيل بسطر مسكّر بتفتحه لما بدك.
- **خصوصيتك:** ما في حسابات، ومساراتك وصورك بتضل على جهازك.

> الكود المصدري خاص، وهاد المستودع للعرض بس. جميع الحقوق محفوظة.
