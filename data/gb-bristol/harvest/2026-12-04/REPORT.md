# Harvest report — gb-bristol, 2026-12-04

**First harvest since 11 September, and a Christmas-focused one.** Every source
was overdue (84–110 days), so this is a full run: **217 sources, 18 category
files, ~4,000 events logged**. Prompt `stage2-harvest` v5, model
`claude-opus-5-5`, 19 subagents (music split in four, theatre in two; parts
merged into one file per category).

Subagents were told December 2026 and January 2027 were the priority, to read
each source's Christmas/NYE page where one exists, and to tag `christmas` and
`new-year`. Compile: **4,491 events (3,984 listed, 262 carried, 245 recently
finished)**, of which ~2,490 fall between now and 31 January, **663 tagged
`christmas`** and **109 `new-year`**.

## Stage 1 work done before the fan-out

This run was preceded by a catalogue pass, because a quarter of a year had
passed and the Christmas season has its own sources.

- **69 sources added** (166 → 235), all `provisional`, every URL fetched and
  checked on 2026-12-04. Christmas-specific: Bristol Christmas Market, Luminate
  at Ashton Court, Bristol On Ice, the Spiegeltent, Cabot Circus grotto, Avon
  Valley Railway Santa Specials, Noah's Ark, Avon Valley Adventure Park,
  Tyntesfield, Ashton Court Mansion, Arnos Vale, Underfall Yard, Made in Bristol
  Gift Fair, BS4 Makers Market, Bristol Vegan Christmas Market, Estate of the
  Arts, a Christmas-markets round-up and Bristol Family Blog. Performance:
  Backstage Bristol (theatre aggregator with ics), Kelvin Players, Kingswood
  Players (panto), BAOS, The Mount Without, Winterbourne Barn, five churches and
  the organists' association, and eight choirs/ensembles as organisers. Year-round
  gaps from the September report: twelve club venues (Clock Factory, Love Inn,
  The Crown, Jam Jar, Cosies, Sawmills, Lost Horizon, DOCUMENT, Thunderbolt, Mr
  Wolfs, Old Market Assembly, Full Moon), The Gaffe, Sparks, The Station,
  Festival of Economics, Heron Books, Raise the Bar, and others.
- **27 of 30 verified corrections from the September report applied** (URLs
  moved, api/ics routes added, stale hints rewritten), each re-verified today and
  noted "Curated 2026-12-04".
- **Bristol Improv Theatre closed on 9 October 2026** (trustees' email, in
  `mail/2026-12-04/unmatched.yaml`). Both its entries are now `closed`.
- **Light Festival mail binding** added on the observed List-Id. Caveat: the
  required `from` also matches alone, so other Bristol BID post will file under
  the festival.

## Code change

`compile` now leaves out unfinished events from a source the catalogue marks
`closed`. Without it the Improv Theatre's 20 upcoming rows would stay `listed`
(its last read predates the closure), and recurring rows with no end for ever.

## Mailbox

`npm run mail -- gb-bristol --since 85` pulled 218 new messages into nine
category files; two senders were unattributed (above). Newsletters mostly
enriched rows (St George's times and prices for ~67 concerts, Old Vic access
dates, Scrapstore sessions, Bristol24/7 items) rather than adding events.
`--since` takes days; a date gives "Invalid time value", which deserves a
clearer error.

## Failures this run

| source | why |
| --- | --- |
| `churches/clifton-cathedral` | domain lapsed — TLS cert is for a domain marketplace. Needs the cathedral's new site. |
| `cinema/odeon-bristol` | JS-only; headless browser sent to a 404; the token route was not permitted this run. September rows carry to 31 Dec. |
| `citywide/bristol-libraries` | Cloudflare challenge (repeat) |
| `education/bristol-ideas` | bot wall (repeat) — Festival of Economics now catalogued as its successor; close it |
| `food-drink/left-handed-giant`, `wiper-and-true`, `bristol-beer-factory` | Shopify 429/403, probably our own fan-out's volume; retry singly |
| `food-drink/bristol-whisky-festival` | DNS no longer resolves |
| `literature/max-minervas` | new "Verifying your connection" wall |
| `making/bristol-hackspace` | TicketSource Cloudflare 403 — hint out of date |
| `museums/tyntesfield`, `outdoors/leigh-woods` | National Trust Radware wall served as 200 |
| `music/motion` | TLS failure; Cloudflare 1001 over http. Club may have moved to 2 Victoria Terrace. |
| `music/rough-trade` | DICE widget, no listings in HTML; headless Chrome not permitted this run |
| `sport/gloucestershire-cricket` | API timed out (dormant until April anyway) |

## Deliberately truncated

- `citywide/headfirst` — NYE page (47) plus this weekend only; no full-diary page.
- `citywide/resident-advisor` capped at 31 Jan; `eventbrite` 48 of 81 kept.
- `education/bristol-folk-house` and `making` Folk House workshops — 4 Dec–31 Jan only.
- `cinema/vue-cribbs-causeway` and `everyman-bristol` — special screenings only.
- `family/bristol-family-blog` — only Dec/Jan items at uncatalogued venues in radius.
- `theatre/backstage-bristol` — ics returns ~30 per pull; Feb/Mar partial.

Music, the problem area in September, was **not** truncated this time: the Fleece
(152), Exchange (150), Beacon (226), St George's (146) were read to the end.

## Catalogue work for stage 1

`npm run drift -- gb-bristol --date 2026-12-04` lists 41 sources; the ones
worth acting on:

- **URLs moved**: `family/bristol-zoo-project` (/whats-on → homepage; read
  /events/wild-lights and /events/a-very-merry-zoo-christmas),
  `museums/aerospace-bristol` → /upcoming-events, `art/spike-island` →
  /programme/events/, `markets/tobacco-factory-market` → /sunday-market,
  `food-drink/wiper-and-true` → /collections/events, Bristol Film Festival
  /whats-on → /events, Maker Shed class page.
- **Routes confirmed today, worth adding**: Bristol Flyers ics, Bristol Ensemble
  and Fitzhardinge ics, Heron Books ics + Tribe API, Folk House
  `/course-catalogue.json`, St Anne's House Tribe API, Everyman schedule API,
  The Mount Without and Thunderbolt `?format=json`.
- **Hints now wrong**: Martin Parr Foundation (curl 520, WebFetch fine), Old Duke
  and Bristol Fringe (new Cloudflare check for curl), New Room / St James' Priory
  (no captcha today), bristol-live (UA behaviour reversed), skiddle genre pages
  (24 each), parkrun (14 events in radius, not 7), winter-lanterns (dated: 16 Jan
  2027), Slapstick (February in 2027), Bristol Sounds (2027 line-up dated).
- **Dormant or gone**: `music/dareshack` (now a coffee bar; The Gaffe has the
  room), `music/motion` (see failures), `literature/novel-nights` (mostly
  Somerset now), `education/bristol-ideas`.
- **Rename**: `music/swx` trades as Electric Bristol; Tobacco Factory's studio
  is the Spielman Theatre.
- **Sources worth adding**: Electric Bristol / The Prospect Building, Mickey
  Zoggs, Shredenhams, The Red Church, The Elephant House, The Pickle Factory,
  Temple Quay / Whiteladies Road / Bristol Flea markets, The Square Club.
- **Out of radius but recorded**: the Wardrobe's Moulin Scrooge (Weston) and Show
  of Strength's Frankenstein Experience (Bath), both with `venue.name`.

## Data the reviewer should weigh

- Joint billings arrive twice (Ensemble + choir; Cathedral + Lord Mayor's Chapel
  + organists' association; Comedy Box + Hen & Chicken). The scorer marked 430
  rows as duplicates of 365 events; 327 rows sharing an event page were dropped.
- One Folk House course pair (same title, same start, morning vs evening) hashed
  to one id; the evening row's title was suffixed "— Wednesday evening".
- Date conflicts resolved toward the venue's own page and noted: Lost and
  Grounded Winter Emporium, Pride's Pillion (Thu 17 Dec), On The Hill disco,
  Avon Valley Railway, Hen & Chicken vs Comedy Box (one row medium confidence).

## Tags

Vocabulary 150. Two coined on purpose for this run: `christmas` (702 uses in
the log) and `new-year` (124). `tribute` (19) beside `tribute-act` (129) is
pre-existing drift worth folding.
