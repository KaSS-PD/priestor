# KaSS – pracovný priestor (WordPress plugin)

Interná aplikácia Kultúrneho a spoločenského strediska Prievidza na prípravu podujatí: podklady s pripomienkami, marketing, úlohy, tím a e-mailové upozornenia.

## Inštalácia

1. Stiahni zip pluginu (priečinok `kass-priestor`) a vo WordPresse daj **Pluginy → Pridať nový → Nahrať plugin**.
2. Aktivuj. Vytvorí sa tabuľka `wp_kassp_docs`, rola **Tím KaSS** a adresa `/priestor/`.
3. Kolegom nastav rolu **Tím KaSS** (Používatelia → upraviť → Rola). Administrátori majú prístup automaticky.
4. Otvor `https://kasspd.sk/priestor/`.

Ak by adresa `/priestor/` hlásila „Stránka sa nenašla“, stačí raz uložiť **Nastavenia → Trvalé odkazy**.

## Čo treba vedieť

- Dáta sú v databáze WordPressu, nahrané súbory v `wp-content/uploads/kassp/` (chránené – vidia ich len prihlásení z tímu).
- E-maily posiela WordPress (`wp_mail`). Ak neprichádzajú, treba na webe nastaviť odosielanie pošty (napr. plugin na SMTP).
- Technický opis je v `CLAUDE.md`.
