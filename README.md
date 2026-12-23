# NEUILLE PRIME website

Static, bilingual (English / French) website for **NEUILLE PRIME**, the multigaming esports org behind the tag **NP67** (Rocket League + League of Legends, France). Plain HTML, one CSS file and two small vanilla JS files: no framework, no build step; the only outside resource is Google Fonts for body text (the brand fonts are self-hosted). It runs on GitHub Pages as a user page and also opens straight from disk.

| Page | File | What it shows |
|---|---|---|
| Home | `index.html` | Hero + org card, games strip, roster preview rail, about teaser, contact band |
| Roster | `roster.html` | Rocket League (`#rl`), League of Legends (`#lol`) and staff (`#staff`) |
| News | `news.html` | Posts: text, text + image, YouTube video, gallery, roster moves (see `docs/POSTS.md`) |
| About | `about.html` | Story, structure, values, FAQ (tryouts / partners / content), contact |
| 404 | `404.html` | GitHub Pages "not found" page |

## Preview locally

- Quickest: double-click `index.html`. Everything works from `file://`, including the EN/FR toggle.
- Like the live site: from this folder run `python -m http.server 8080` (Windows: `py -m http.server 8080`), then open <http://localhost:8080>.

## Deploy to GitHub Pages (user page)

1. On GitHub, create a **public** repository named exactly `YOUR-USERNAME.github.io` (your username, lowercase). Do not add a README, license or .gitignore there.
2. In this folder:
   ```bash
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**, branch `main`, folder `/ (root)`, **Save**.
4. Wait for the "pages build and deployment" run in the **Actions** tab (usually 1–2 minutes).
5. Visit `https://YOUR-USERNAME.github.io/` and test the EN/FR toggle.

Keep the empty `.nojekyll` file: it tells Pages to serve the files as they are, without Jekyll processing. Paths are all relative (`./assets/...`), so the same files also work as a project page later.

## Placeholders

Every value you must replace starts with `YOUR-`. Search the whole folder for `YOUR-` to find them all, then run `node scripts/check.mjs` (it fails if a new `YOUR-` value appears that this table does not list).

| Placeholder | Lives in | Replace with |
|---|---|---|
| `YOUR-USERNAME` | all 4 pages: `og:url` meta tag; this README | Your GitHub username (lowercase) |
| `YOUR-EMAIL` | `index.html` (contact band), `about.html` (contact button + visible address) as `YOUR-EMAIL@example.com` | Contact email, e.g. `contact@your-domain` |
| `YOUR-INVITE` | all 4 pages: footer Discord icon; `index.html` hero link + contact button; `about.html` contact button (`https://discord.gg/YOUR-INVITE`) | Discord invite code |
| `YOUR-HANDLE` | all 4 pages: footer X and Instagram icons (`https://x.com/YOUR-HANDLE`, `https://instagram.com/YOUR-HANDLE`) | Org handles on X and Instagram (edit each URL separately if they differ) |
| `YOUR-CHANNEL` | all 4 pages: footer Twitch and YouTube icons (`https://twitch.tv/YOUR-CHANNEL`, `https://youtube.com/@YOUR-CHANNEL`) | Twitch channel and YouTube handle |
| `YOUR-YEAR` | `index.html` org card, `about.html` structure block | Founding year |
| `YOUR-TAG-1` … `YOUR-TAG-8` | `index.html` roster rail (1–6), `roster.html` (all) | Player gamertags: YOUR-TAG-1, YOUR-TAG-2, YOUR-TAG-3 (Rocket League); YOUR-TAG-4 (Top), YOUR-TAG-5 (Jungle), YOUR-TAG-6 (Mid), YOUR-TAG-7 (ADC), YOUR-TAG-8 (Support). On `roster.html` each tag is also used in that player's X / Twitch URL: replace those with the real profile links. |
| `YOUR-COACH-RL`, `YOUR-COACH-LOL` | `roster.html` | Coach handles (Rocket League, League of Legends) and their X / Twitch URLs |
| `YOUR-STAFF-1`, `YOUR-STAFF-2`, `YOUR-STAFF-3` | `roster.html` (staff) | Manager, media and operations staff names or handles and their X URLs |
| `YOUR-X`, `YOUR-TWITCH`, `YOUR-YOUTUBE`, `YOUR-INSTAGRAM`, `YOUR-TIKTOK` | `roster.html`, inside each person's hidden link slots | That person's X / Twitch / YouTube / Instagram / TikTok link (see "Player links") |
| `YOUR-TIKTOK` (footer) | all 5 pages: footer TikTok icon (`https://www.tiktok.com/@YOUR-TIKTOK`), hidden until filled | The org's TikTok handle; then delete `hidden` from that footer `<li>` on every page |
| `YOUR-EPIC-NAME` | `roster.html`, Rocket League players' hidden "RL Tracker" slot | Their Rocket League Tracker profile link (see "Player links") |
| `YOUR-RIOT-ID` | `roster.html`, League of Legends players' hidden "DPM.LOL" slot | Their dpm.lol profile link (see "Player links") |
| `YOUR-VIDEO-ID` | `news.html` (commented-out video example), `docs/POSTS.md` | A YouTube video ID, only when you use the video example |

Also replace (not `YOUR-` prefixed because they are readable stand-ins):

| Stand-in | Lives in | Replace with |
|---|---|---|
| `Player One` … `Player Eight`, `Coach One/Two`, `Staff One/Two/Three` | `roster.html` (muted line under each tag) | Real names, or delete the `<p class="row__name">` line if someone prefers not to show it |
| `P1`…`P8`, `C1`, `C2`, `S1`–`S3` | initials blocks in `index.html` and `roster.html` | First letters of each gamertag (1–3 characters fit) |
| Region "Alsace, France" | `index.html`, `about.html`, `assets/js/i18n.js` (`org.regionValue`) | **To confirm.** Edit if the region changes. |
| Counts "8 players · 2 coaches · 3 staff" and the Home stats | `index.html`, `roster.html`, `assets/js/i18n.js` | Update if the roster size changes |

Names and tags are not translated. Roles (Player / Joueur, Media / Média …) are.

## Player links (X, Twitch, YouTube, Instagram, TikTok, RL Tracker, dpm.lol)

Every person on `roster.html` has the same set of link slots, in this order: X, Twitch, YouTube, Instagram, TikTok, plus **RL Tracker** for Rocket League players and **DPM.LOL** for League of Legends players (coaches and staff have no tracker slot). A slot you have not filled is marked `hidden`, so it never shows on the site.

To turn a link on:

1. Find the person's row in `roster.html` (search for their tag).
2. In their `<ul class="social" …>`, find the slot, e.g. `<li hidden><a href="https://youtube.com/@YOUR-YOUTUBE" aria-label="YouTube" …>`.
3. Replace the placeholder URL with the real one and **delete the word `hidden`** from that `<li>`.
4. If the `<ul class="social" role="list" hidden>` line itself says `hidden` (no link was on yet), delete that `hidden` too.
5. Run `node scripts/check.mjs`.

For the trackers, open the player's profile on the site and **copy the exact URL from the browser's address bar**: the placeholders only show the usual shape (`https://rocketleague.tracker.network/rocket-league/profile/epic/<name>/overview`, `https://dpm.lol/<Name>-<TAG>`), and the platform part (`epic`, `steam`, `psn`, `xbl`, `switch`) or the Riot tag must match the player's real account.

To turn a link off again, put `hidden` back.

## Player photos

Photos replace the initials block wherever one exists.

1. Save a square-ish photo as `assets/img/portraits/<Tag>.webp` (WebP preferred; `.jpg`/`.png` also work). 192×192 px or larger, under 150 KB. Keep the face in the upper part: the crop keeps the top 20%.
2. In `roster.html` (and in the Home rail in `index.html` if the player is there), replace that person's
   `<div class="initials" aria-hidden="true">P2</div>`
   with
   `<img class="portrait" src="./assets/img/portraits/FoxBad_.webp" alt="" aria-hidden="true" width="96" height="96" loading="lazy" decoding="async">`
   Use `width="64" height="64"` in staff rows. The file name is **case-sensitive** on GitHub Pages: `Enrtarr.webp` and `enrtarr.webp` are different files.
3. Run `node scripts/check.mjs`: it fails if the file is missing, has no width/height, is over 150 KB, or is a PNG/JPEG saved with a `.webp` name.

`alt=""` is deliberate: the player's tag is printed right next to the photo, so screen readers would otherwise read the name twice.

Current photos: `Enrtarr.webp` (Enrtarr on RL, LoL and staff), `maaple.webp` (maaple. on RL, maaplefx on staff).

## News posts

Posts live in `news.html` (text in English) and `assets/js/i18n.js` (EN + FR keys). Step-by-step guide and copy-paste templates for every post type (text, text + image, YouTube video, gallery, roster joins / leaves / role change, links inside a post): **[`docs/POSTS.md`](docs/POSTS.md)**. Seven commented-out examples sit in `news.html` for local previews; `YOUR-VIDEO-ID` in the video example is the YouTube video ID to replace.

## Discord card (Home)

The "Get in touch" band on Home shows a live card for the NPEGC Discord: server name, how many members are online, and up to 7 online avatars with a status dot (accent = online, grey = idle / do not disturb). It reads Discord's public widget data (`https://discord.com/api/guilds/1568592885614645378/widget.json`), which Discord refreshes about every 5 minutes, so the count is near-live, not instant.

- It needs **Server Settings → Widget → Enable Server Widget** to stay on in Discord. If the widget is turned off, Discord is down, or JavaScript is off, the card simply shows "The NPEGC community hangs out here." and the "Join the Discord" button still works.
- The join button uses the invite in `index.html` (`https://discord.gg/uu6aJ75XPD`), not the widget: your widget has no invite channel set.
- Only members who are online and visible appear, as in Discord's own widget. Members can hide themselves in Discord (Privacy settings).
- Another server: change `data-discord-widget="1568592885614645378"` on the card in `index.html`.
- Texts: `discord.*` keys in `assets/js/i18n.js` (`{n}` is replaced by the number).

## Look (colours, fonts, images)

Redesigned on 2026-11-10 from the brand assets (banner, Roster Reveal thumbnail, rose).

- **Colours** (all in `:root` at the top of `assets/css/style.css`): `--ink #05080D` night navy-black, `--panel #0B131C`, `--line #1C2B3B`, `--paper #EAF2F8` icy white, `--muted #8494A6`, and one accent `--accent #9ED8F0` ice blue. `--glow` is a see-through white-blue used only for the glow behind the script lettering.
- **Fonts**: headings, tags and labels in **Lemon Milk** (`assets/fonts/lemonmilk-*.woff2`), page titles and the header wordmark in **Estrella Early** script (`assets/fonts/estrella-early.woff2`), body text in IBM Plex Sans (Google Fonts). The script font has letters and accents but **no digits or punctuation**, so it is only used for one-word titles; anything else falls back to Lemon Milk.
- **Images** in `assets/img/brand/`: the Home banner (`banner-960/1920.webp`, from `NP_center.png`), the lightning behind page titles (`lightning-800/1600.webp`, top band of the Roster Reveal thumbnail), the halftone rose on the 404 page, and the link-preview image for Discord / X (`og-1200x630.jpg`, from `Social1.png`).
- **Font licences — check before relying on them.** Lemon Milk is © MARSNEV and, as far as I know, free for personal use only; an org website can count as commercial use. Estrella Early's file carries no licence information. Self-hosting a font on a public site redistributes it.
- The design source files (PSD, raw `.otf` fonts, original PNGs) live in `new-look-copy/`, which is in `.gitignore` so they are never pushed.

## Logo, wordmark and accent color

- Drop the logo into `assets/img/` as `logo.svg` (preferred) or `logo.png`. See `assets/img/README.md`.
- The header shows the rose mark (`assets/img/logo-mark.webp`, made from `logo.png`) next to the script "Neuille Prime" wordmark. To show the mark alone, delete `<span>Neuille Prime</span>` from the `wordmark` link on all five pages and change the image's `alt=""` to `alt="NEUILLE PRIME"`. Remove `aria-hidden="true"` at the same time.
- Tab icons: `assets/img/favicon-32.png` and `assets/img/apple-touch-icon.png` (rose on `--ink`), both made from `logo.png`. If you change the logo, regenerate them at the same sizes.
- The accent color is defined **once**: `--accent` in `:root` at the top of `assets/css/style.css`. Change that one hex value to match the logo. Keep it light enough that dark `--ink` text on it stays readable (current ice blue on ink ≈ 13:1 contrast). Do not add new colors elsewhere: `scripts/check.mjs` will fail.

## Translations (EN / FR)

- English text is written directly in the HTML. All French lives in `assets/js/i18n.js` (`NP67_I18N.fr`). Never put French in the HTML.
- To add or change a string:
  1. Add the key to **both** `en` and `fr` in `assets/js/i18n.js` (flat dotted keys such as `"faq.4.q"`).
  2. Put the English text in the HTML element and add `data-i18n="faq.4.q"` (or `data-i18n-attr="aria-label:key"` for an attribute).
  3. The English in the HTML must match `en` exactly.
  4. Run `node scripts/check.mjs`.
- The French uses **tu** ("Rejoins le Discord", "Écris-nous"). Keep it that way.
- The chosen language is saved in the browser (`localStorage`, key `np67-lang`). The default is English; the browser language is not auto-detected.

## Add or edit a player

1. In `roster.html`, copy one whole `<li class="row">…</li>` inside the right section (`#rl` or `#lol`).
2. Change the initials, the tag (and its `id="tag-…"`, which must stay unique), the name, the role key and the two social URLs. The `aria-describedby` on the icons must point to the new tag `id`.
3. Role labels use existing keys: `role.player`, `role.coach`, `role.top`, `role.jungle`, `role.mid`, `role.adc`, `role.support`. For a new role, add a key to both languages in `i18n.js`.
4. If the player should also appear on Home, copy a `<li class="tile">` in the rail in `index.html`.
5. Update the counts (see Placeholders) and run `node scripts/check.mjs`.

Staff rows are `<li class="staff-row">` in `#staff` and work the same way.

## Short URLs and their link previews

`/lolroster`, `/tcg` and `/discord` are redirect pages: `lolroster/index.html`, `tcg/index.html` and `discord/index.html`. The preview shown by Discord, X, etc. comes from the `EMBED` block in each file:

| Tag | Shows as |
|---|---|
| `og:site_name` | Small line above the title |
| `og:title` | Title |
| `og:description` | Text |
| `og:image` | Image. Full `https://` URL, JPG or PNG, 1200x630 |
| `theme-color` | Colour of the bar on the left (Discord) |
| `twitter:card` | `summary_large_image` = large image, `summary` = small thumbnail |

- Custom image: put the file in `assets/img/brand/` and change the `og:image` URL. Give a changed image a new file name, because previews are cached.
- To test a change in Discord before the cache expires, add `?v=2` (then `?v=3`...) to the link.
- New short URL: copy one of the folders, rename it, then change the `EMBED` block, `og:url`, and the destination (3 places: refresh tag, script, link).

## Checks

```bash
node scripts/check.mjs
```

Zero dependencies (Node 18+). It verifies i18n keys and inline English, colors and fonts, banned words, emoji, page skeleton (one h1, skip link, landmarks, meta), links and anchors, CTAs per section, French outside `i18n.js`, and this README's placeholder table. It prints one line per problem and exits non-zero on failure. Build notes, decisions and the design audit are in `docs/`.

## Custom domain (later, not done now)

Add a file named `CNAME` containing just the domain (e.g. `np67.gg`), push it, set the same domain under **Settings → Pages → Custom domain**, and create the DNS records GitHub lists there (`A`/`AAAA` records for an apex domain, or a `CNAME` record to `YOUR-USERNAME.github.io` for a subdomain). Then update the `og:url` tags.

## Known limitations

- **Player photos are partial.** Players without a file in `assets/img/portraits/` still show their initials block.
- **Body font needs internet.** IBM Plex Sans loads from Google Fonts; offline it falls back to the system font. The brand fonts are local and always load.
- **Script font limits.** Estrella Early has no digits or punctuation (see "Look").
- **404 on nested URLs.** GitHub Pages shows `404.html` for any missing URL. For a top-level typo (`/rostr`) it is fully styled; for a nested one (`/a/b`) the relative CSS path does not resolve and the page appears unstyled (content and links still work).
- Tested in Chromium-based browsers only. See `docs/MANUAL_TEST.md` for the Firefox / Safari / phone / live-site checklist.

# To commit a change:
- `git add -A`
- `git commit -m "commit message"`
- `git push`
- if `"fetch first"` then `it pull --rebase origin main` then `git push` again