# PLATO — מעקב בריא בהישג יד

Static PWA (vanilla JS, no build). Hebrew RTL, iPhone-first.

## Run locally
    cd /workspace/plato/app
    python3 -m http.server 8781 --bind 127.0.0.1
    # open http://127.0.0.1:8781/

## Test (Playwright, 390x844)
    python3 test/e2e.py http://127.0.0.1:8781/
    python3 test/fixes_ios.py http://127.0.0.1:8781/   # WebKit / iPhone 13 regression test for שיפוצים (needs: python3 -m playwright install webkit)
    python3 test/v5.py http://127.0.0.1:8781/          # v5 features: tips, goals, teaspoon, save effect, DB edit, day view
    python3 test/v7.py http://127.0.0.1:8781/          # v7: edit items while building, מסקנות מהיום, frequent-only list, dish photos (+ WebKit)
    python3 test/v8.py http://127.0.0.1:8781/          # v8/v9: email + 6-digit code login, merge + sync with a mocked Supabase (no network)
    python3 test/v10.py http://127.0.0.1:8781/         # v10 (v11: floating 🧠 removed): insights for past days, ★ tab, green save, saved-dish edit/delete/swipe + undo
    python3 test/v10_day.py http://127.0.0.1:8781/     # v10.2: day view (option C): numbers vs goal, meals table with what he ate, מסקנות card, compact add
    python3 test/v12.py http://127.0.0.1:8781/         # v12: 'הוספה' in the values-DB header, chosen items light-brown, saved-dish detail sheet
    python3 test/v11.py http://127.0.0.1:8781/         # v11: no 🧠, weekly kcal per bar, targeted tips, ★ dishes in the values DB, label scan (needs deno)
    python3 test/v13.py http://127.0.0.1:8781/         # v13: one account = its own data (two users on one browser, sign-out clears the phone, old local data never uploaded), welcome flow (+ WebKit)
    python3 test/v14.py http://127.0.0.1:8781/         # v14: delete/rename/photo in the values DB, meal photo on home, colored header, weekly bars green/red
    python3 test/v15.py http://127.0.0.1:8781/         # v15: kcal ≤ goal is green for every goal type, pastel bars on home / strong on weekly, edit a logged meal from home
    python3 test/v16.py http://127.0.0.1:8781/         # v16: own-values ingredient entry, +/− toggle on list items, water FAB (cup sizes + glasses grid)
    python3 test/v17.py http://127.0.0.1:8781/         # v17: water FAB glass emoji, fireworks when a cup is logged
    python3 test/v18.py http://127.0.0.1:8781/         # v18: sauces category, cup-size save, hide water FAB in builder, DB title-row add, move to bottom
    python3 test/v19.py http://127.0.0.1:8781/         # v19: drop הכל in the values DB; רטבים before ירקות/פירות
    python3 test/v20.py http://127.0.0.1:8781/         # v20: move an ingredient to another category from עריכת ערכים
    python3 test/v21.py http://127.0.0.1:8781/         # v21: 📷 סרוק תווית in the add AND edit sheets (real function code via deno + fake Gemini)
    python3 test/v22.py http://127.0.0.1:8781/         # v22: floating button opens מאגר ערכים; water tracker hidden (data kept)
    python3 test/v24.py http://127.0.0.1:8781/         # v24: meal from a plate photo: split 📷/✏️ emoji buttons, view-only summary + ✏️ עריכה, question popup, Q&A, not-in-DB item, editable summary, errors (real function via deno + fake Gemini; + WebKit)
    python3 test/v25.py http://127.0.0.1:8781/         # v25: one-off restaurant meal in the builder + add from weekly/day for a past day
    python3 test/v26.py http://127.0.0.1:8781/         # v26: משקאות category (before אחר) and built-in USDA drinks
    python3 test/v27.py http://127.0.0.1:8781/         # v27: mark a past day as חסר מידע (partial days too; weekly averages skip marked days)
    (cd supabase/functions/plato-label && deno test --allow-net --allow-env label_test.ts)   # plato-label function unit tests (fake Gemini + fake auth)
    (cd supabase/functions/plato-plate && deno test --allow-net --allow-env plate_test.ts)   # plato-plate function unit tests (fake Gemini + fake auth)
    PLATO_E2E_FILE=creds.json python3 test/v8_real.py  # real Supabase e2e with a throwaway, pre-confirmed account (OTP calls stubbed, no mail sent; delete it afterwards)
Screenshots go to `shots/`.

## Files
- `index.html` — shell, APP_VERSION, SW registration (printer pattern: network-first HTML, `?v=` assets, skipWaiting, reload to `?sw=N`).
- `sw.js` — bump `APP_VERSION` here and in index.html (`?v=` too) on every release.
- `js/ingredients.js` — generated from `/workspace/plato/ingredients.json` (Aki's DB, 137 items).
- `js/store.js` — data layer (`window.Store`), localStorage key `plato-v1`, `userId` + `schema` fields; swap `LocalAdapter` for a remote adapter later.
- `js/app.js` — UI (home / new-meal sheet / build / settings).
- `css/style.css`, `fonts/` (Assistant, Frank Ruhl Libre), `icons/` (from the real logo).

Regenerate the DB file after Aki updates the JSON:

    python3 -c "import json;d=json.load(open('/workspace/plato/ingredients.json'));keep=['id','name_he','category','brand','is_roei_product','per_100g','units','source','flagged'];out={'daily_target':d['daily_target'],'ingredients':[{**{k:i.get(k) for k in keep},**({'icon':i['icon']} if i.get('icon') else {})} for i in d['ingredients']]};open('js/ingredients.js','w').write('window.PLATO_DB='+json.dumps(out,ensure_ascii=False)+';\n')"

## Label scan (v11)
`supabase/functions/plato-label/` is the Edge Function in the CASA project (PLATO-only, name `plato-label`, `verify_jwt=false` because it checks the user's JWT itself against `/auth/v1/user`).
It reads the Gemini key from the secret `PLATO_GEMINI_KEY` (optional `PLATO_GEMINI_MODEL`, default `gemini-3.8-flash`, falls back to `gemini-3.5-flash-lite`).
Without the secret it answers `503 {"error":"not_configured"}` and the app says "סריקת תוויות עוד לא הופעלה". This folder is not copied to GitHub Pages.
If the default model (`gemini-3.8-flash`) is missing (404) or temporarily unavailable (503 high demand, 5xx, 429), the function retries once with `gemini-3.5-flash-lite`. Both down with 503 → `busy`. This fallback must be deployed with the Edge Function (it is not in the live v1/v2 function yet).



## Accounts & welcome flow (v13)
- Every email has its own data. Logging in with an account that is not the one this phone's data belongs to starts from an empty state and takes that account's cloud copy as is; whatever was on the phone is never merged into or uploaded to it (a non-empty previous state is kept only as an on-device backup, `plato-v1-backup-<owner|local>`, never shown or synced).
- Sign-out removes the account's data from the phone (local state, sync state, dish photos in IndexedDB) and reloads at the login screen; the data stays in the cloud.
- No personal defaults any more: empty profile, no starter dishes. A new account (or a new phone in local mode) goes through `#/welcome`: name, sex, age, height (cm), weight, workouts per week → goal type (lose / maintain / gain) with calories from Mifflin-St Jeor × activity (−450 / 0 / +250), protein 2 g/kg (1.8 when maintaining), fat 0.8 g/kg, carbs the rest; all editable → home.
- An account that already set its goals or profile (stamps) skips the flow.


## Colored header & weekly goal colors (v14)
- Screen title bars (home, settings, values DB, weekly, weight, day, insights, meal builder) use a single CSS variable `--hd-bg`. The default is olive (`#C9D4A3`, Roei's pick). Alternatives that fit the cream palette: warm brown `#E2C79A`, terracotta `#E5B494`.
- Weekly bars: a logged day is **green** when calories are at or under the goal (`kcal ≤ goal`), **red** only when over the goal. Same rule for every goal type. Empty days stay the faint tick. Home mini-bars use muted pastel green/red; the full מעקב שבועי screen uses stronger, saturated colors.
- Saved dishes can be deleted from the values DB (confirm tap, then the usual undo toast). The dish editor there already lets you rename and add/change a photo (camera or gallery, compressed).
- A logged meal shows a thumbnail on the home list when it was built from a saved dish that has a photo (or matches one exactly).


## Water & own-value ingredients (v16)
- Adding a custom ingredient has two tabs: **לפי 100 גרם** (the existing product + grams flow, including label scan) and **ערכים משלי** (name + kcal / protein / carbs / fat for the portion you ate — not per 100 g). From the meal builder, own-values items are added straight to the meal.
- In ingredient lists, the ＋ button becomes − after the item is added; tapping − removes it.
- The floating tip button is replaced by a water FAB (🥛 glass emoji, with a progress ring). Tapping it opens a sheet with cup sizes (200/250/330/500 + custom) and a grid of glasses for the daily goal; tap a glass to fill or remove. Cup size is asked the first time and can be changed (or long-press the FAB). Daily goal defaults to 35 ml per kg of body weight (or 2,500 ml if weight is unknown). Logging a cup plays a short (~1 s) blue-and-gold fireworks burst (skipped when `prefers-reduced-motion` is on).


## Sauces, cup size, and the values DB (v18)
- A new **רטבים** category appears in the meal builder tabs and in מאגר ערכים. Existing condiments were moved into it (ketchup, soy sauce, mustard, tomato/marinara sauces, sweet chili, mayonnaise). Spreads such as tahini and hummus stay under שומן.
- Cup size now saves clearly: tapping 200/250/330/500 stores the size immediately (and a toast confirms it). A custom size is entered on the size sheet and saved with **שמירת הגודל**. Changing size from the water tracker refreshes the glasses grid. Previously a hidden custom-size field on the tracker sheet made the app think you were still on the size form, so the new size did not show and a custom value had no Save action.
- The water FAB is hidden while building a meal (`#/build`), so it no longer sits on top of the ingredient list. It stays on home and the other screens.
- In מאגר ערכים, **＋ הוספה** sits on the same row as the title (it used to sit on the back-button row above the title).
- From an ingredient's sheet in the values DB, **העברה לתחתית הרשימה** pins that item to the bottom of the current list (and of its category on the "הכל" screen). **החזרה למקום הרגיל ברשימה** undoes it. The order is stored in `prefs.dbSink` (syncs with the existing `plato_state` document; no new CASA tables).


## Values DB tabs (v19)
- The **הכל** tab is removed from מאגר ערכים. The screen opens on the first tab, **★ מנות**. Search filters the selected tab only (there is no combined all-categories list any more).
- **רטבים** now sits before **ירקות** and **פירות**, in the values DB, the meal-builder tabs, and the custom-ingredient category list. The meal builder never had an הכל tab; only the order changed there. The builder still opens on חלבון.


## Move an ingredient to another category (v20)
- The **עריכת ערכים** sheet has a **קטגוריה** dropdown (חלבון, פחמימה, שומן, רטבים, ירקות, פירות, אחר), preselected with the current category, in the same row style as the other fields. Saving puts the item in that tab in מאגר ערכים and in the meal picker.
- Built-in items store the new category on the existing `overrides` record (`overrides[id].category`); **חזרה לערכים המקוריים של אקי** also restores the original category. Custom items update `category` on the existing custom record. No new CASA tables.

## Label scan in both sheets (v21)
"📷 סרוק תווית" now appears in the add-value sheet **and** in עריכת ערכים (not for per-portion custom items). Camera or photo library (the file input has no `capture`).
The photo is shrunk (long side 1600 px, JPEG) and sent to the `plato-label` Edge Function; a thumbnail stays in the scan box. Returned kcal/protein/carbs/fat per 100 g (+ unit and name when printed) fill the form fields
(green highlight); nothing is saved until he reviews, corrects and taps save. In the edit sheet an existing name is never overwritten. Errors (no key on the server, no table in the photo, offline, not signed in…) show a Hebrew note and leave the form untouched.
The function already deployed in CASA (`plato-label`, v1) is identical to `supabase/functions/plato-label/`; it answers 503 `not_configured` until the secret `PLATO_GEMINI_KEY` is added.

## Values-DB FAB, water hidden (v22)
The floating water button is hidden. In the same place and style, a 📖 button (no text, `aria-label="מאגר ערכים"`) opens the values database.
Water tracking is parked: the cup-size sheet, glasses grid and long-press are not reachable from the UI. `Store` water data, prefs, and the water functions in `app.js` are unchanged, so the feature can be turned back on later.

## Label scan fallback (v23)
If Gemini's default model is busy (503) or missing (404), `plato-label` retries once with `gemini-3.5-flash-lite`. The app shows "שירות הסריקה עמוס כרגע…" when both are unavailable.

## Meal from a plate photo (v24, local only, not deployed)
- "איזו ארוחה?": the green button is split. Right (primary) = **📷** (aria "צילום"), left = **✏️** (aria "ידני"), emoji only (the usual build). The picked meal shows above the buttons ("מוסיפים לערב · איך?").
- 📷 opens the camera / photo library (no `capture`), then the build screen for that meal opens with a "צילום צלחת · <meal>" sheet. Also available from a 📷 button in the build header ("צלם צלחת").
- The photo (resized in the app, long side 1280 px JPEG) and his values list (built-in + his own: id, name, units with grams, portion flag) go to the Edge Function **`plato-plate`** (`supabase/functions/plato-plate/`, same pattern as `plato-label`: checks the user's JWT via `/auth/v1/user`, `PLATO_GEMINI_KEY` secret only on the server, size/type limits, 10/min and 150/day per user, fallback model on 404/429/5xx).
- Gemini returns ONLY ids from the list + amount in the item's unit (or grams) + confidence; invented ids become "not in DB"; calories/macros always come from the app's DB, never from the model.
- Unsure → one short Hebrew question with options + "דלג" + free text; the answer updates the row at once and a second round goes to the function with the Q/A history and the current rows (max 3 questions).
- "לא נמצא במאגר" rows → "＋ הוספה" opens the add-value sheet (name filled, label scan available); after saving, the new value is added to the summary.
- Summary: −/+, unit switch (keeps the amount), remove, "＋ הוספה מהמאגר" search, live totals; "✓ הוספה ל<meal>" adds the rows to the meal being built (merging with what's already there).
- Errors in Hebrew: signed out (no picker), offline, network, not configured, no food, busy, rate limit, too large, bad type, bad key, upstream; each offers 📷 צילום חוזר / ✍️ ידני.
- Deploy (needs approval): `plato-plate` to CASA `qjvziiucwefngxbucqtn` with verify_jwt like `plato-label` (files: `index.ts`, `plate.ts`); then the app (v24) to GitHub Pages.

- v24b (still v24): after recognition a **view-only summary** (items with units, kcal + macros) with "✓ הוספה ל<meal>" and "✏️ עריכה" (edit mode: ±, unit switch, remove, add from DB; "↩ תקציר" returns). Questions appear one at a time in a **centered popup** (big option buttons + דלג, no free text, not closable by tapping outside), up to 3.

## Restaurant meal (v25)
- In the meal builder, a 🍽️ **מסעדה** button sits next to **＋ הוספת מרכיב משלי**. It opens a popup: optional name (placeholder/default "מסעדה"), calories, protein, carbs, fat.
- The result is a one-off item on that meal only, marked 🍽️ and **לא נשמר במאגר**. It is stored as an extra field (`restaurant: true`) on the existing meal item snapshot inside `plato_state` JSON — no new table, no schema change, same sync as any other meal. It is never written to the values DB (`customIngredients` / built-in ingredients).
- In the meal, the item is removable and editable (the same popup). Confirming the meal adds it to the day totals like any other item.
- **מעקב שבועי**: a 🍽️ button on every past day row, and **🍽️ מסעדה** next to **＋ הוספת ארוחה ליום הזה** in the day view. Both open the same form with a meal-type picker and add a new meal of that type on that day; daily and weekly totals update. Today is added from the meal builder (option A), not from the weekly row.
- Deployed to GitHub Pages as v25. No Edge Function or Supabase schema change.

## Drinks / משקאות (v26)
- New values-DB category **משקאות**, placed immediately before **אחר** in the DB tabs, the meal-builder category bar, and the add/edit category dropdowns. Drinks are regular DB items (kcal, protein, carbs, fat, units) — no separate alcohol line.
- Built-in drinks (USDA SR Legacy, plus two computed cups) are seeded in `ingredients.json` / `js/ingredients.js` with new ids; existing items (coffee, milk, etc.) are unchanged. Cocktail is tagged **הערכה**.
- Each built-in drink has its own emoji after the name in the values DB, the meal builder, the details sheet header, and the meal summary (🍷 🥂 🍺 🥃 🥤 ☕ 🍸). Other catalog items are unchanged (they have no per-item icon).
- Deployed to GitHub Pages as v26. No Edge Function or Supabase schema change.

## חסר מידע (v27)
- A past day can be marked **חסר מידע**. The in-page prompt (option C) appears on past days that are empty **or clearly incomplete**: fewer than 2 meals **or** under 50% of the kcal goal. Today never gets the card.
- Copy: empty — «לא נרשם כלום ביום הזה — לסמן כחסר מידע?»; one meal — «נרשמה רק ארוחה אחת ביום הזה — לסמן כחסר מידע?»; 2+ meals but low kcal — «נרשם רק חלק מהיום — לסמן כחסר מידע?». Buttons: «כן, חסר מידע» / «לא עכשיו». «לא עכשיו» hides the card for that day (kept in `plato_state`).
- A low-key «סימון ידני כחסר מידע» / «ביטול הסימון · חסר מידע» control is on every past day, so any day can be marked or unmarked by hand. Adding a meal does **not** clear the mark (partial days are the point); unmark is manual.
- Marked days keep their logged meals visible, but are left out of weekly averages and goal hit/miss colors. The kcal caption is **ממוצע מתוך N ימים**; «ימים שנרשמו» is counted / (7 − marked).
- Stored as `days[date].missing` and `days[date].missHint` inside the existing `plato_state` jsonb (merge by `u`, unmark uses a `miss:` tombstone). No schema change, no new table. Water UI stays hidden.
- Deployed to GitHub Pages as v27. No Edge Function or Supabase schema change.
