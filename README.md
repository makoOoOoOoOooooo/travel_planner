# Travel Planner – semestrální projekt (Webové aplikace II)
Jednostránková (SPA) webová aplikace pro plánování cest. Uživatel může spravovat své cesty, prohlížet destinace, ukládat vysněné lokality do „bucket listu“ a nastavovat vzhled aplikace (světlý / tmavý motiv).

## Spuštění projektu
```bash
npm install
npm run dev

Aplikace běží na adrese http://localhost:5173 (případně na portu, který Vite vypíše v konzoli).

## Produkční build
npm run build
npm run preview

## Testy
Projekt používá Vitest pro unit testy.

npm run test

## Použité technologie
-React + TypeScript
-Vite
-React Router (SPA routování)
-localStorage (ukládání dat na straně klienta)
-Vitest (unit testy)

## Struktura projektu (zjednodušeně)
-src/App.tsx – hlavní komponenta, definice rout
-src/main.tsx – vstupní bod aplikace
-src/components/Navbar.tsx – horní navigace
-src/features/dashboard/DashboardPage.tsx – úvodní přehled
-src/features/trips/ – seznam cest, detail cesty, formulář pro přidání
-src/features/destinations/ – seznam destinací
-src/features/bucketlist/ – bucket list
-src/features/settings/ – nastavení motivu (light/dark)
-src/types/ – TypeScript typy (Trip, Destination, …)
-src/data/ – mockovaná data
-src/utils/ – pomocné funkce (práce s localStorage, statusy, …)

## Hlavní funkce aplikace
Cesty
-zobrazení seznamu cest
-přidání nové cesty formulářem (validace vstupů)
-uložení cest do localStorage
-detail cesty na routě /trips/:id

Destinace
-zobrazení seznamu mock destinací
-přidání destinace do bucket listu

Bucket list
-zobrazení uložených destinací
-smazání celého bucket listu
-data uložená v localStorage

Nastavení
-přepínání motivu (světlý / tmavý)
-zvolený motiv uložen v localStorage a použit při startu aplikace