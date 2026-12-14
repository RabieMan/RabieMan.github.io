# RabieMan.github.io

אתר הבית של RabieMan Labs עבר ב-4.12.2026 ל-https://rabiemanlabs.com (ריפו `rabiemanlabs-site`).

- `index.html` ו-`accessibility.html` הם דפי הפניה לכתובות החדשות (שומרים `?lang` ו-`#`).
- **לא לגעת ב-`.well-known/`**: `assetlinks.json` ו-`apple-app-site-association` פותחים קישורי TabuMap באפליקציה. שומר הלילה ב-RabieMan-Index מתריע אם הם מפסיקים לענות ישירות.
- **לא לחבר לריפו הזה דומיין**: דומיין כאן מעביר להפניה גם את `rabieman.github.io/<app>-site/` ואת `.well-known`, ו-`.well-known` חייב לענות ישירות לקישורי TabuMap. (`rabieman.github.io/tabumap-site/` עצמו מפנה מאז 14.12.2026 ל-`tabumap.rabiemanlabs.com`, דרך הדומיין של ריפו `tabumap-site`.)
- `robots.txt` ו-`sitemap.xml` חלים גם על אתרי האפליקציות שעדיין בכתובות `rabieman.github.io/<app>-site/`. אתר שעבר ל-`<app>.rabiemanlabs.com` יוצא מכאן ונכנס ל-sitemap של rabiemanlabs-site (RechevLab: 6.12.2026; TabuMap ו-NominaCode: 14.12.2026 – ה-sitemap כאן ריק מאתרי אפליקציות).
- `fonts/` ו-`img/` נשארים, כי קישורי שיתוף ישנים מצביעים עליהם.
