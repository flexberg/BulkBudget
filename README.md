# Budget

Enkel månadsbudget som PWA. All data sparas lokalt i telefonens webbläsare (localStorage, nyckel `budgetapp.v1`).

## Deploya
1. Lägg filerna i roten av ett nytt repo, t.ex. `budget`.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Öppna `https://<användarnamn>.github.io/budget/` i Safari → Dela → Lägg till på hemskärmen.

## Uppdatera appen utan att tappa data
1. Gör ändringen.
2. Höj `CACHE` i `sw.js` (och `APP_VERSION` i `index.html`).
3. Pusha. Datan ligger kvar så länge repo-namnet (URL:en) och `KEY` är samma.
4. Ändrar du datastrukturen: höj `SCHEMA` och lägg till ett steg i `migrate()`.

Ta alltid en backup (Inställningar → Exportera backup-fil) innan större uppdateringar.
