# Projekt: Einkauf (shoppinglist)

## Zweck
Gemeinsame Einkaufsliste als PWA fürs iPhone. Zwei Personen teilen einen Haushalt mit Produktdatenbank und Einkaufszettel, Änderungen erscheinen in Echtzeit beim anderen. Funktioniert offline weiter und gleicht danach ab.

## Technik
- Vanilla JavaScript (ES-Module), kein UI-Framework; Build mit Vite 8
- Backend: Supabase (Postgres 17 mit RLS, Auth per E-Mail/Passwort, Realtime „postgres_changes“), Client `@supabase/supabase-js` 2.x
- PWA: eigener Service Worker (`public/sw.js`), Manifest, Icons
- Tests: Vitest (Kernlogik), pgTAP via `supabase test db` (RLS), Playwright (E2E, zwei Nutzer)
- Ziel: iOS Safari als Home-Bildschirm-App; Desktop-Browser funktionieren ebenfalls

## Befehle
- Starten: `npx supabase start` (Docker), dann `npm run dev`
- Tests: `npm test` · `npm run test:db` · `npm run test:e2e` (in dieser Cloud-Umgebung mit `CHROMIUM_PATH=/opt/pw-browsers/chromium`)
- Build: `npm run build` → `dist/`
- Lokale Env: `.env.local` mit `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` (Werte aus `npx supabase status -o env`)

## Struktur
- `src/core/model.js` – reine Datenlogik: Operationen, Snapshot, Duplikatprüfung, Ansichten, Wochenplan/Zutaten (kein DOM, kein Netz)
- `src/core/sync.js` – SyncStore: Warteschlange in localStorage, Senden mit Backoff, Konfliktbehandlung
- `src/api.js` – Supabase-Anbindung, Fehlereinordnung (vorübergehend/dauerhaft), Realtime-Abo
- `src/main.js` – App-Steuerung, Anmeldung, Haushalt, Event-Delegation
- `src/ui/views.js` – HTML-Vorlagen (immer über `esc()`), `src/ui/dialogs.js` – Sheet/Alert/Toast
- `src/i18n.js` – Übersetzungen (de, en, pt = europäisches Portugiesisch mit „tu“), `t()`, Anzeigenamen der vorgegebenen Kategorien, Startsprache
- `src/ui/gestures.js` – Wischen zum Löschen (mit Widerstand) und Verschieben per Griff, Pointer-Events
- `supabase/migrations/` – Schema + RLS + RPCs; `supabase/tests/` – pgTAP-Tests; `supabase/functions/receipt-scan/` – Edge Function Bon-Scan (Claude)
- `tests/unit/`, `tests/e2e/` – Vitest bzw. Playwright
- `SETUP.md` – Einrichtung und Deployment für Erik
- `.github/workflows/deploy-pages.yml` – baut und veröffentlicht auf GitHub Pages (Secrets `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`)

## Konventionen
- Kommentare und Testnamen auf Deutsch; Bezeichner auf Englisch
- UI-Texte nie fest in den Code schreiben, sondern über `t('schlüssel')` aus `src/i18n.js`; neue Texte in **allen** Sprachen anlegen (Test `tests/unit/i18n.test.js` prüft Vollständigkeit)
- Sprache gilt pro Konto: `user_metadata.lang` in Supabase Auth, Kopie im Gerät unter `pref:lang`
- Jede Datenänderung läuft als Operation über `store.dispatch()`, nie direkt an Supabase (sonst kein Offline-Schutz)
- IDs für Produkte/Listeneinträge erzeugt der Client (UUID), damit Wiederholungen idempotent sind
- Listeneinträge sind im Client nach `product_id` geschlüsselt (in der DB eindeutig)

## Kritische Bereiche
- `normalizeName()` in `model.js` muss zum DB-Index `products_household_name_uq` passen
- `applyOps()` / `remapProductId()` / `mergeDuplicate()`: Konfliktlogik bei Offline-Duplikaten
- RLS-Policies und `my_household_id()` in der Migration: Änderungen nur mit angepasstem pgTAP-Test
- Gesten: Während Wischen/Verschieben pausiert `render()` (`ui.gesture`), sonst ersetzt ein Realtime-Ereignis die Zeile unter dem Finger. Der Griff entscheidet erst nach 6 px: senkrecht verschieben, waagerecht wischen.
- Wochenplan verschieben: `enableDayDrag` (Griff `[data-drag-meal]`, gleiche 6-px-Entscheidung wie auf dem Zettel). Ziel über `dayDropTarget()` aus beim Start gemessener Lage; Zeilen und Tagesköpfe rücken per `transform` (Lücke an der Zielstelle). Operation `movePlan {id, day, position}`.
- Zettel-Reihenfolge: `position` (Kommazahl, Mitte zwischen Nachbarn), gleiche Werte nach `created_at`/`id`; „Einkauf abschließen“ läuft über RPC `finish_shopping` (zählt Käufe)
- Service-Worker-Cache: `ignoreVary` ist nötig (siehe Kommentar in `sw.js`); bei Strategieänderung `CACHE`-Version erhöhen

- Gerichte: Zutaten sind Produkt-ids (`meals.product_ids uuid[]`, Reihenfolge = Reihenfolge des Hinzufügens). Gelöschte Produkte bleiben als id stehen und werden über `mealIngredients()` ausgeblendet. Bei Duplikat-Zusammenführung biegt `remapProductId` auch `upsertMeal`-Operationen um; `switch_household_for` bildet die ids über `product_map` ab. „Zutaten auf den Zettel“ nimmt nur heute und spätere Tage (`upcomingDays()`), sowohl für den Knopf als auch für die Liste im Sheet.
- Haushaltswechsel (`switch_household_for`) muss alle Haushaltsdaten mitnehmen. Neue Tabellen mit `household_id` dort ergänzen (zuletzt geändert in `20261127000000_quantity.sql`), sonst gehen sie beim Wechsel verloren. Neue Produktspalten dort beim Kopieren und Zusammenführen ergänzen.
- Neue Tabellen in eigenem Realtime-Kanal und in `fetchAll` mit `{ optional: true }` laden: Fehlt eine Tabelle (Migration noch nicht eingespielt), lehnt Supabase sonst das ganze Abo ab bzw. der ganze Abgleich scheitert (beides getestet).
- Sticky-Kopf/-Fuß in Sheets brauchen `z-index` > 1, weil `.row-inner` `z-index: 1` hat.

- Kategorie umbenennen = Operation `renameCategory {from, to}` (eine UPDATE-Anweisung für alle Produkte der Kategorie). Zielname über `resolveCategoryName()`: Eingabe gleich einer vorhandenen/vorgegebenen Kategorie (auch deren übersetzter Anzeigename) → deren gespeicherter Name, dann Zusammenführen nach Rückfrage.
- Eingeklappte Kategorien: nur Anzeige, pro Gerät unter `pref:collapsed`; während einer Suche ist alles aufgeklappt.
- Kopfbereich (`.topbar`) wird nur bei anderem Tab/Ansicht/Sprache neu erzeugt (`shell.dataset.key`), damit Suchfelder beim Tippen den Fokus behalten. Darum liegen Produktsuche, Umschalter „Woche | Gerichte“ und Gerichtesuche dort, nicht in `#content`.
- Ausgaben: Tabelle `expenses` (Betrag in Cent, `spent_on`, optionale Notiz; kein Zahler), Operationen `upsertExpense`/`deleteExpense`, eigener Realtime-Kanal, `fetchAll` optional. Betrag einlesen nur über `parseAmount()`, anzeigen über `formatMoney()` (Euro). Statistik `expenseStats()`: Woche Mo–So, Kalendermonat.
- Ladebildschirm `#splash` steht samt CSS inline in `index.html` (erscheint vor App-Code und styles.css). `hideSplash()` in `main.js` blendet ihn aus, sobald die erste echte Ansicht steht (Anmeldung, Einrichtung, `render()`, Fehler). Neue Einstiegs-Ansichten müssen `hideSplash()` aufrufen, sonst bleibt er stehen. Farben dort von Hand wie in `:root` gehalten. Achtung: `styles.css` setzt bei `prefers-reduced-motion` für alle Elemente `animation: none !important` – was nur per Animation sichtbar wird, dort ausdrücklich sichtbar machen.
- Preise: `products.price_cents` (Stückpreis, null = unbekannt) und `products.receipt_names` (gelernte Bon-Namen) über Operation `setPrice {productId, priceCents, receiptNames?}`; Ops nur über `priceOps()` erzeugen (sendet nur Änderungen). Ohne die Spalten (Migration fehlt) lädt `fetchAll` die alten Produktspalten (42703 → Fallback), Schreiben meldet `err.pricesNotSetUp`.
- „Einkauf abschließen“ ist das Sheet `openFinishSheet()` (auch Modus `receipt` aus „Ausgaben“): Betrag (leer = keine Ausgabe), Preise der gekauften Produkte, Bon-Scan.
- Bon-Scan: Edge Function `supabase/functions/receipt-scan` (Logik in `handler.js`/`receipt.js`, ohne Deno testbar; `index.ts` verdrahtet nur). Reihenfolge: Eingabe prüfen → `claim_receipt_scan()` (Tageslimit, scheitert ohne Anmeldung) → Produkte per RLS → Claude. `verify_jwt = false`, weil die Funktion selbst prüft. Antwort immer über `cleanResult()` und im Client `matchReceiptLines()` (gelernte Namen vor KI, nur vorhandene Produkt-ids).
- Mengen: `list_items.quantity` (1–99, Standard 1), Operation `setQuantity {productId, quantity}` mit absolutem Wert; immer über `clampQuantity()`. Neue Einträge starten bei 1. Fehlt die Spalte, lädt `fetchAll` ohne sie (Fallback wie bei Preisen). Schätzung = Preis × Menge, als Karte am Ende des Zettels (`listEstimate()`: total/open/cart). Gerichtspreis = `mealCost()` (Summe der Zutatenpreise, ohne Mengen), Wochensumme = `weekCost()` (alle Planeinträge der Woche).
- Kategorien werden auf Deutsch gespeichert (auch die vorgegebenen) und nur in der Anzeige übersetzt (`categoryLabel`); gespeicherte Namen nicht übersetzen, sonst sehen beide Personen unterschiedliche Daten

## Nicht anfassen
- Bereits eingespielte Migrationen nicht ändern. Schemaänderungen immer als neue Migrationsdatei, sonst laufen bestehende Datenbanken auseinander.
