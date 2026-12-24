# ManaBinder

A single-file web app (`index.html`, vanilla HTML/CSS/JS, no build step) for tracking a physical Magic: The Gathering collection as digital binders. It began as a copy of MegaBinder (Rob's Pokémon binder, `rstibal/megabinder`) and is now a separate code base. Version one deliberately copies MegaBinder's features and look; a friend of Rob's who collects Magic is testing it, and his feedback decides what comes next. Design: `docs/superpowers/specs/2026-11-14-manabinder-design.md`.

- Repo: `rstibal/manabinder`. Live site: https://rstibal.github.io/manabinder/ (GitHub Pages, deploys on push to `main`; the browser may cache the old page, so test with a `?v=N` query).
- Card data, pictures and prices: Scryfall (`https://api.scryfall.com`), English only.
- Storage: browser `localStorage` (`SK` = `mnBinder1` for binders). Cloud sync is optional and off until someone connects a GitHub token: it copies the whole state to a private gist using a classic token with only the `gist` scope. Without it, everything stays on the device.

## Rules for working here

- Rob reviews every change and says "push it" before anything is committed or pushed.
- Keep it one file with no dependencies unless asked.
- Bump `APP_VERSION` in `index.html` (format `YYYY.MM.DD.N`) with every change you push. It shows in the Cloud sync dialog so a device running a stale cached page can be spotted.
- Never ask for, enter or print a user's GitHub token.
- The file uses LF line endings (repo and working copy; `.gitattributes` says `eol=lf` and the repo sets `core.autocrlf false` locally). Preserve them when scripting edits.

## Living next to MegaBinder (same origin)

Both apps are served from `rstibal.github.io` (`/megabinder/` and `/manabinder/`), and browsers share `localStorage`, its ~5 MB quota, and Cache Storage across one origin. Losing Rob's Pokémon collection would be a failure even if ManaBinder works, so:

- Every `localStorage` key starts with `mn` (`mnBinder1`, `mnSets1`, `mnSync1`, `mnFit1`, `mnList1`, `mnFx1`, and `mnBinder1.bak` before a sync pull). Never read or write a `pk…` key (MegaBinder's).
- Keep big caches out of `localStorage`: the quota is shared, and if ManaBinder filled it, MegaBinder's saves would start failing silently. Set listings (`fetchSetCards`) and card records (`cardDetailCache`) are kept in memory only, for the session.
- Do not rename `GIST_DESC` / `GIST_FILE` (`manabinder data (do not edit)` / `manabinder.json`): sync finds the existing gist by those names, and they keep it apart from MegaBinder's `pokemon-binder` gist when one GitHub account is used for both. Never touch that gist. Don't rename `localStorage` keys without a migration.
- Service worker caches are `manabinder-app-v1` and `manabinder-img-v1`, and `activate` deletes only old caches whose names start with `manabinder-` (MegaBinder's worker does the same for `megabinder-`). The worker is registered from this folder, so its scope stays `/manabinder/`.
- Share links use the app's own URL.

## Scryfall

- At most about 10 requests a second: every call goes through `sf()`, which starts requests at least 100 ms apart and retries 429/5xx. Send `Accept: application/json` (browsers can't set a User-Agent; that's fine).
- Bulk work goes through `/cards/search` (175 cards a page, `sfAll()` follows `next_page`) and `/cards/collection` (75 ids per POST, `fetchDetails()`), never one request per card. One malformed id makes Scryfall refuse a whole collection batch, so ids are checked against `UUID` first.
- Card search: `/cards/autocomplete` offers names; the chosen or typed name goes to `/cards/named?fuzzy=`, then every printing is fetched by `oracleid:` (so names with quotes and punctuation work), newest first. All searches add `game:paper`, `unique=prints`, `include_extras`, `include_variations`.
- Sets come from `/sets`, cached a week (`mnSets1`). Left out: digital-only sets and the types `token`, `memorabilia` (art series, front cards), `minigame`, `alchemy`, `treasure_chest`, plus sets with no cards. Promos and Secret Lair stay.
- Use Scryfall's image URLs directly (`cards.scryfall.io`); don't copy or re-host pictures. The app must stay free (Scryfall requires that its data not be paywalled).
- Prices: TCGplayer USD from Scryfall by finish (`usd`, `usd_foil`, `usd_etched`). With no USD price, Cardmarket EUR (`eur`, `eur_foil`; there is no etched EUR) converted with frankfurter.dev's daily rate and marked ≈. The buy link is `purchase_uris.tcgplayer`. Scryfall updates prices about once a day.

## Cards

- A slot holds `{ id, scryfallId, name, set, setId, number, rarity, finish, typeLine, imageSmall, imageLarge, imageBack?, imageBackLarge?, owned?, addedAt }`. `owned: false` means "need" (planned, shown greyed out). `imageSmall` is Scryfall's `normal` size (488 px; their `small` blurs in a binder slot), `imageLarge` is `large`; the add dialogs show `small` thumbnails.
- Finish is automatic from the printing's Scryfall `finishes`: `nonfoil` (shown as "Normal"), `foil`, `etched`. A printing with more than one finish offers them as separate choices when adding (finish buttons in the add dialog; the "Foil" row in bulk add). There is no other manual finish picker, so don't add one.
- Double-faced cards are the ones with no top-level `image_uris` and a picture per face (transform, modal double-faced, reversible, battles). The slot shows the front; the popup's flip button shows the back. Split, adventure, flip and meld cards have one picture and no flip button.
- Landscape pictures (planes, some battles) show whole in the upright slot (`imgLand()` adds class `land`, `object-fit: contain`), not rotated.
- Share links (`#share=…`, format v2) carry only Scryfall id, finish code and need flag per slot plus the layout; the viewer looks the cards up through `/cards/collection`.

## Look and behaviour

- Dark layout from MegaBinder with a violet accent (`--acc` `#8b5cf6`). The emblem is an original faceted gem in a dark ring (not a mana symbol, and no Wizards of the Coast logos or the Magic name as branding), drawn inline in `.s-brand` and by `python tools/build_icons.py` for the home-screen icons (keep it inside the central 80% so Android's maskable crop doesn't cut it). Change both together.
- Keep visual effects subtle and non-animated; Rob finds motion distracting. Foil is static stripes and a pale frame, Etched a static silver-and-gold frame. The one allowed motion is the quick (~180 ms) slide when the page turns.
- The app is an installable PWA: `manifest.webmanifest`, `sw.js` and the `icon-*.png` / `apple-touch-icon.png` files sit beside `index.html`. Keep the service worker network-first for the app (cache-first would bring back the stale-page problem) and add any new top-level asset to its `SHELL` list.
- Page shell: the body never scrolls. `layout()` runs on every resize and render, works out the room the cards leave, and moves the control sections (`.s-brand`, `.s-bind`, `.s-act`, `.s-stat`, `.s-pager`, `.s-find`, `.s-map`, `.s-card`, parked in `#parts`) into the zones around the cards (`ZONES`): `sh-two` a panel each side, `sh-one` one column on the left (the opened Fold), `sh-bar` a strip above and the controls below (phones). Helper classes: `sh-wide`, `sh-dock`, `sh-short`, `sh-low`, `sh-slim`, `sh-col2`, `sh-tall`. **Every option stays visible and labelled at every size: no menus that hide options** (Rob asked for this on 2026-12-23; it replaced an icon rail with a ⋯ menu; ported from MegaBinder, so a layout fix in one app usually belongs in both). Each button has a long (`.lbl`) and a short (`.lb2`) label. The page map (`renderMap()`) is one mini page per binder page, a dot per pocket, press to jump; it only rebuilds when the cards change. In `sh-bar` it shows only when there is spare height (`sh-tall`). Order matters: `renderMap()`, `layout()`, `markPage()`.
- With `sh-dock` the card window (`#m-det`) sits over the right panel and the binder stays usable, so its slot can change underneath it: `checkDetail()` (from `renderAll()`) closes it when its slot no longer holds that card, and starting a drag closes it.
- Fit to screen (`toggleFit()`) sizes the cards so the whole page fits the window, keeping the 2.5:3.5 ratio; it is saved per device in `localStorage` `mnFit1`, not synced. The emblem must show at every size, orientation and zoom, including Rob's main device, a Galaxy Z Fold8 Ultra (about 750x740 open, 411x870 closed, in CSS pixels; estimated, not measured). Swiping left/right on the page turns it (not while rearranging). When changing layout, sweep window sizes from 344x780 to 2560x1300 with 2x2 to 6x6 binders, fit on and off, and check that no zone overflows, nothing scrolls sideways and no label is cut off.
- Checklist (`openList()`, `#chk`, state in `ck`), ported from MegaBinder: a full-window list over the binder in three layouts (`list`, `nums`, `pics`). **Sorting and filtering there never change the slots.** A tick is `owned`: it never removes a card from the binder, and has Undo. Ticked cards stay listed until the view changes (`ckKeep`), and `ckTick()` redraws only that row and the counts. Layout, sort and included details are saved per device in `mnList1`, not synced; prices are only looked up when asked for. Foil and etched copies are labelled (F and E on the printed number sheet). List rows use Scryfall's `small` pictures, Pictures the `normal` ones the binder already shows. Print shows the real pages first (`paperPages()`): fixed 794x1050 sheets that fit Letter and A4, only scaled for the preview, so keep the sheet's own sizes in px. After changing print styles, check a real PDF (Edge `--headless --print-to-pdf`): page count, nothing cut off, every card present.
- Rearranging (the padlock button, labelled "Layout locked" or "Rearranging"; locked on every page load, and can't be used while a search or filter is on), ported from MegaBinder: drag a card onto an empty slot to move it, onto the middle of a card to swap, or onto the left/right quarter of a card to insert it there (a yellow bar shows where). Inserting slides the cards in between one slot along, stopping at the first empty slot or the card's old slot, so pages after a gap are untouched (`shiftInsert`). The quick menu adds Insert blank slot here and Move to slot… (page + slot, Swap or Insert) on cards, and Remove this blank on empty slots, only while unlocked. Every layout change gets an Undo toast: inserts and blanks go through `layoutChange()`, plain moves and swaps through `moveCard()`, which has its own. Dragging over the page arrows turns the page. Keep it working with touch (no modifier keys): on a phone a held press opens the menu and moving starts a drag.

## Checking changes

Serve locally on a port MegaBinder doesn't use, so the two apps' test data stay apart (`python -m http.server 8766`), and open `http://localhost:8766/`. Seed a binder in the console by setting `st` and calling `renderAll()`, or use the add dialogs. Check desktop (`sh-two`), opened Fold (`sh-one`) and phone (`sh-bar`) sizes, with fit on and off. Afterwards unregister the service worker, delete the `manabinder-` caches and clear the test origin's storage.
