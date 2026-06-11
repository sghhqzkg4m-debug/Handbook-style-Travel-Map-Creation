---
name: trip-map-builder
description: >
  End-to-end trip planning: gather user constraints, build a reference
  itinerary, research locations and dining signals via 大众点评 + 小红书, then
  generate an interactive mobile-first map page (Leaflet + timeline) and
  optionally deploy to Vercel. Use when user asks to plan a trip, create an
  itinerary, research restaurants on 大众点评/小红书, build a trip map page, or
  says "行程规划", "行程地图", "trip map", "plan my trip", "做个行程". Covers the full
  pipeline from scattered inputs (screenshots, wishlists) to a deployable
  reference map with navigation links, 小红书 links, payment info, and
  reservation buttons.
---

# Trip Map Builder

Three-phase pipeline: **Plan → Research → Build**.

The output is a **reference itinerary**, not a script the traveler must obey.
During the trip, weather, current location, fatigue, and hunger can override
the original plan.

## Shared memory

Before planning or building, read `~/.trip-map-builder/MEMORY.md` if it
exists. Use it only for durable traveler context:

- pace preference
- food and drink preferences
- budget habits
- payment and navigation preferences
- previously generated trip outputs
- recurring constraints and unresolved follow-ups

If the file does not exist, continue normally. Do not block on memory setup.

Do not store raw screenshots, passport data, booking codes, full chat logs, or
other sensitive/private material.

After each completed trip plan, research pass, or map build, update
`~/.trip-map-builder/MEMORY.md` with only durable facts:

```md
# Trip Map Builder Memory

## Traveler Defaults
- Departure city:
- Pace:
- Food preferences:
- Budget habits:
- Payment preference:
- Navigation preference:
- Language preference:

## Past Trips
| Trip | Dates | Destination | Output | Notes |
|------|-------|-------------|--------|-------|

## Reusable Preferences
-

## Open Threads
-
```

## Phase 1: Plan the itinerary

Read `references/trip-planning.md` for the full methodology.

Core sequence:

1. **Extract hard constraints** — dates, flight times, terminals, hotel location
2. **Group user's wishlist** — city-easy / needs-reservation / far-suburbs / pass-through
3. **Cut high-risk items first** — too far, holiday-crowded, weather-dependent. Say what was cut and why.
4. **Arrange by area** — one main area per day, first day light, last day close to airport
5. **Fill in meals** — daily-area candidates first, 大众点评 + 小红书 signals second, fame last.
6. **Add tickets & transport** — only critical ones (museum tickets, airport transfer)
7. **Write reference doc** — conclusion first, then daily plan, weather-sensitive spots, meal areas, and what was cut

Key principles:
- Not everything the user listed fits. Delete for them.
- One area per day. One reservation-required spot per day max.
- Itineraries should be smooth, not packed.
- The plan gives coordinates for later adjustment; it does not pretend reality will follow the timeline.
- All user-facing questions follow the **4-beat format**: Re-ground → Simplify → Recommend → Options. See `references/trip-planning.md` § 用户交互 for examples and anti-patterns.

## Phase 2: Research via 大众点评 + 小红书

Read `references/dianping-research.md` for the 大众点评 OpenCLI workflow.
Read `references/xhs-research.md` for the 小红书 OpenCLI + CDP workflow.

For restaurants, use 大众点评 as the main Chinese dining signal for taste,
queue risk, value, and obvious traps. Use 小红书 to supplement atmosphere,
recent experience, photo-worthiness, and soft warnings. Do not bend a whole
day around a famous restaurant unless it is already on the route.

小红书 core sequence:

1. Launch Chrome with `--remote-debugging-port=9223`
2. Connect via OpenCLI's `CDPBridge`
3. Navigate to `xiaohongshu.com/search_result?keyword=<encoded>` (never simulate input box)
4. Intercept `POST /api/sns/web/v1/search/notes` response
5. Pick top 2-3 notes by relevance, open detail pages
6. Extract via DOM: `#detail-title`, `#detail-desc`, `.author-container .username`
7. Compress to one decision-useful sentence per store, write back to local `.md`

Filtering rules:
- Keep: specific store name, address, dish, personal experience, repeated keywords
- Drop: generic area roundups, reposts, pure emotion, "氛围很好" x3
- Output: store name + one representative link + 2-3 sentence verdict

## Phase 3: Build the map page

1. Copy `assets/template.html` → `index.html`
2. The default template already inlines the bundled sticker icons, so the generated page is self-contained. If you are using an older non-embedded page, copy `assets/sticker-icons/` next to it as `sticker-icons/`
3. Fill `HOTEL` object and `DAYS` array with structured data from Phase 1+2
4. Each location needs: name, lat/lng, type, time, desc; optional: budget, detail, pay, xhs, reserve, gmap
5. Fill `overviewContent()` with trip summary, payment warnings
6. Apply design system — default template uses a readable travel-journal map style. Keep layout and interactions intact; customize only the visual skin unless the user explicitly asks for a layout change.
7. Keep generated pages self-contained: inline button SVGs and illustration assets instead of relying on neighboring files.
8. Use HTTPS web search URLs for 小红书 and 大众点评 actions; do not use their app schemes because `file://` pages and embedded WebViews may swallow them. Open external actions with `target="_blank" rel="noopener"`.
9. For map handoff, use HTTPS web URLs on desktop and in embedded WebViews. Mobile browsers may attempt native map app schemes.

### Template reuse contract

Generated map pages must reuse `assets/template.html`. Do not hand-roll a new
HTML shell, tab system, map renderer, timeline, action sheet, marker system, or
button/link logic unless the user explicitly asks for a different layout or a
from-scratch implementation.

Only edit these template surfaces for ordinary trip generation:

- `<title>` and meta description
- `const HOTEL`
- `const DAYS`
- `function overviewContent()`
- CSS theme variables / final visual override block, for visual-only styling

In `DAYS`, keep display fields non-duplicative:

- `label` is the short tab/day chip, such as `D1`
- `title` is the day theme only, such as `抵达日：只保留转场`
- `date` carries date and route context, such as `10.4 杭州 -> 莫斯科 -> 夜火车`

Do not put `D1` / `D2` prefixes into both `label` and `title`, because the
overview template renders them together as `${label} · ${title}`.

Do not delete, replace, or rewrite the template's runtime sections, including:

- Leaflet setup and map fallback
- `LEAFLET_AVAILABLE`
- `BASE_MAP_ASSETS`
- `BUTTON_ICON_ASSETS`
- `STICKER_ASSETS`
- `locIcon()`, `icon()`, `showDay()`, `locCard()`, `go()`
- navigation action sheet functions such as `openAS()`
- 小红书 / 大众点评 / map handoff helpers

When replacing `overviewContent()`, use a function-aware edit boundary or a
small targeted patch. Do not replace from `function overviewContent()` through a
later marker such as `function locIcon`, because template asset definitions may
live between them.

Before delivering, run a template-reuse sanity check:

```bash
rg -n "const HOTEL|const DAYS|function overviewContent|const STICKER_ASSETS|const LEAFLET_AVAILABLE|function openAS|class=\"tabs\" id=\"tabs\"" index.html
```

The result must show the trip-specific `HOTEL` / `DAYS`, plus the preserved
template runtime symbols above. If browser automation is available, open the
page once under both `file://` and a local HTTP server and confirm there are day
tabs, overview cards, a Leaflet map container, no duplicate day labels in
overview cards, and no JavaScript page errors.

Location types: `food` | `spot` | `drink` | `hotel` | `transport`

Payment chip values: `1` = confirmed yes (green), `0.5` = maybe (orange), omit = not shown

### Design system

Default template uses a **readable travel-journal / 手帐地图** visual system:

- Keep the original product layout: sticky map, day tabs, overview cards, timeline cards, navigation links, and action sheet.
- Make readability the hard constraint. Body text uses clean system Chinese fonts; handwritten styling is only for small labels, tape chips, or decorative map titles.
- Use warm paper colors, notebook grid texture, tape labels, sticker-like cards, soft shadows, rounded corners, and dashed timeline/route accents.
- Use the bundled image2-generated PNG sticker library for map markers and timeline icons. The default template inlines these assets, so the generated page can stay self-contained. Map markers and timeline dots should show both a sequence number and a matching travel icon.
- Use map tile filtering and softer controls to make Leaflet feel closer to a printed travel map, while preserving all map behavior.
- Keep action buttons usable on a 430px mobile viewport. For cards with exactly three common actions (`导航`, `小红书`, `大众点评`), the buttons should stay on one row; use a responsive grid or reduced mobile padding rather than allowing the third button to wrap by accident. Cards with four or more actions may wrap into two balanced rows.
- Avoid dense decorative illustrations that cover text. If the page needs richer illustration, generate separate preview art first and then translate only the usable visual rules into HTML/CSS.

To switch to a different style, grab a `DESIGN.md` from [awesome-design-md](https://github.com/VoltAgent/awesome-design-md):

```bash
# Browse available design systems
# Apple, Vercel, Linear, Stripe, Notion, Airbnb, Nike, Spotify, etc.
curl -O https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/<brand>/DESIGN.md
```

Then adjust `template.html`'s `:root` CSS variables and the final theme override block (colors, fonts, spacing, border-radius, shadows, map filter) to match the chosen DESIGN.md tokens. Do not change the `HOTEL` / `DAYS` data schema or navigation functions for a visual-only style request.

### Deploy (optional)

```bash
git init && git add . && git commit -m "trip map"
gh repo create REPO --public --source=. --push
# Import from vercel.com/new — auto-deploys on push
```

## Dependencies

| Tool | Purpose | Install |
|------|---------|---------|
| [OpenCLI](https://github.com/jackwener/OpenCLI) | 大众点评 adapter + 小红书调研 | `npm install -g @jackwener/opencli` |
| Chrome/Chromium | 浏览器 + 远程调试 | 已有 |
| [Leaflet.js](https://leafletjs.com) | 地图渲染（CDN 引入，无需安装） | template.html 内置 |
| [gh CLI](https://cli.github.com) | GitHub 仓库创建（可选） | `brew install gh` |

## Resources

- `references/trip-planning.md` — itinerary planning methodology, input/output templates, selection principles, common pitfalls
- `references/dianping-research.md` — 大众点评 OpenCLI search/shop workflow, dining decision signals, writeback format
- `references/xhs-research.md` — OpenCLI installation, Chrome CDP setup, 小红书 search workflow, API details, filtering criteria
- `assets/template.html` — single-file HTML map template (Leaflet + readable travel-journal map design)
- [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — 60+ brand design systems (Apple, Vercel, Stripe, Linear, etc.) for alternative styling
