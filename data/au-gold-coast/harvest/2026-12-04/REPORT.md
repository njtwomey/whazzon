# Harvest report — au-gold-coast, 2026-12-04

**The Gold Coast's first harvest.** 340 sources across 16 categories, one
subagent per category, prompt `stage2-harvest` v5, model `claude-opus-5-5`.
**2,742 events logged; compiled to 2,307** (435 rows sharing an event page
dropped, 234 scored as likely duplicates and left for the site to threshold).
**420 tagged `christmas`, 115 `new-year`.** December and January were the
priority: Christmas carols and markets, the seven council NYE sites and the
first NYE drone show, the school holidays (12 Dec – 26 Jan), Magic Millions
(6–18 Jan), Australia Day.

No mailbox: no source has a `mail:` binding yet. WebSearch was unavailable to
the fan-out (session quota spent during cataloguing), so every read was a
direct fetch.

| category | events (snapshot) | category | events (snapshot) |
| --- | ---: | --- | ---: |
| citywide | 696 | cinema | 98 |
| family | 310 | making | 85 |
| music | 279 | art | 67 |
| outdoors | 165 | markets | 54 |
| sport | 140 | theatre | 49 |
| nightlife | 113 | food-drink | 46 |
| festivals | 107 | comedy | 36 |
| surf | 35 | games | 27 |

## Code and data changes made during the run

- **`AUD` added to `Currency`** (additive, edited in place). Agents found the
  enum allowed only GBP/EUR/USD and left `currency` off; the 66 priced rows in
  this run were given `currency: AUD` before ids were assigned — every source
  in this location prices in Australian dollars, Tweed Heads included.
- `priceLabel` shows AUD as "$".

## Failures (38 observations recorded as failing)

Bot walls (Cloudflare 403 / challenge to both curl and WebFetch) — need another
route, not a better URL:

- **Village Roadshow parks** — Movie World, Sea World, Wet'n'Wild, Paradise
  Country, Australian Outback Spectacular (family + theatre). Covered partly via
  aggregators; White Christmas and Sea World summer-nights dates unconfirmed.
- **Ticketing/news** — Ticketek, Eventfinda, Gold Coast Bulletin, What's On
  Tweed, Resident Advisor.
- **Festivals** — Cooly Rocks On, Gold Coast Film Festival (cinema read it via
  WebFetch; festivals could not), Gold Coast Eisteddfod, Groundwater.
- **Sport/surf** — Gold Coast Marathon, Coolangatta Gold.
- **Others** — David Hart Galleries, Hoyts Tweed City, Yatala Drive-In, The
  Village Markets Burleigh, five bridge clubs on bridgeaustralia.org.

JavaScript-only (page answers, listings render client-side): Dust Temple,
Soundlounge, Den Devine, Reading Cinemas Harbour Town, Flicks, Mermaid Waters
Hotel, The Star bars, Currumbin Alley Boardriders (Liveheats), Queensland.com
(food-drink), Oztix city search. Burleigh Town Hotel, Wallaby and Coomera Lodge
use an Algolia widget.

Gone or dead: Spirit of Gold Coast Whale Watching (502 everywhere), Cocktails
Nightclub (Facebook only — likely closed), Popperz (Instagram only).

## Deliberately truncated

- citywide: Active & Healthy 6 of 50 pages; Experience Gold Coast to page 13
  (≈23 Apr 2027); Eventbrite/Humanitix/Ticketmaster first page only.
- family: Kids on the Coast 5 Dec – 31 Jan only; Mrs Lardeedah December only.
- music: musick city page + Christmas/NYE filters (full list behind a
  challenge); Whatslively first 20 of 156; Twin Towns without "Load More";
  Currumbin RSL pages 1–3.
- making: Eventbrite craft search 3 of 49 pages; ClassBento undated classes skipped.
- theatre: Gold Coast Theatre Alliance to May 2027.
- comedy: Festlio 12 of 33.

## Catalogue work for stage 1

`npm run drift -- au-gold-coast --date 2026-12-04` lists 38 sources harvested
from a different (verified) URL. The ones worth acting on first:

- **Paging recipes for the council's sites** (whatsongoldcoast.au and
  goldcoast.qld.gov.au): pages are reached by `(pageindex=N)` inside the
  `dlv_…` query parameter; several hints should say so. Libraries and
  Active & Healthy page only by form post.
- **Routes confirmed, worth adding**: Turf Club, Kids on the Coast, Binna Burra
  and Good Games tribe APIs; elsewhere `?format=json`; Club Tweed iCal;
  Queensland.com `.model.json`; Surfing Queensland calendar CSV; SLSQ season
  PDF; Cineplex `/MovieSessions/CompactSessions/<site>`; Experience Gold Coast
  `/events/all?page=N`; Magic Millions `/calendar/category/gold-coast-jan/`.
- **URLs moved**: Tamborine Mountain Little Theatre `/liveevents`, Tweed
  Theatre `/shows/`, Southport Sharks `/live-weekend-entertainment/`, Husk
  `/husknews`, Fortitude `/the-brewery/`, Pacific Fair `/what-s-happening`,
  Banff `/tickets/`, T100 `/gold-coast/participate/`.
- **Wrong hints**: madocke id in based-comedy hint; Kingscliff parkrun is 7am
  QLD (8am NSW); Spinners & Weavers do have a site; Gold Coast Chess Club no
  longer blocks curl; Burleigh Boardriders' `/calendar/` is stale (use the
  homepage Instagram feed); SXS no longer blocks curl.
- **Low yield / candidates to demote**: Kurrawa SLSC, Currumbin Alley
  Boardriders, In Surfers Paradise, ALOW, Kirra Hill, Art at the Glades,
  Whales in Paradise (code-shares with Sea World Cruises), NOA Matcha (touring),
  Organic Gold Coast feed.
- **Sources worth adding**: Cooly Community Markets, Lavelle Street Nerang,
  Springbrook Mountain Markets, Tweed Food Truck Night Market, Kingscliff
  markets, The Island Potter, Wesley Taylor Art Studios, Genki Arts & Crafts
  Café, Plant Homewares. Addresses read for Havana, Hairy Mary's, The Island,
  19 Karen, The Hive.
- **Check-urls**: Node's HTTP/2 client fails on ~15 Gold Coast hosts that load
  fine over HTTP/1.1 — a checker fix rather than a catalogue one.

## Data the reviewer should weigh

- Aggregator rows summarised in bulk: citywide's large sources (council
  calendar, Experience Gold Coast, libraries, Gold Coast Spots) have summaries
  templated from the listing and keyword-assigned tags, hand-corrected.
- Recurring rows from council tiles ("N more dates") end at the listing's
  filter limit (26 Jan), not a stated end.
- Conflicts resolved toward the venue's own page and noted: Spilt Milk venue
  (Carrara, per Ticketmaster), Tszyu v Lara gates, Cosmic Psychos (6 Jan),
  Letters to Lions (26 Dec), Nineteen and Spotlight on Christmas dates,
  Gold Coast Film Festival dates, SLSQ vs Kirra carnival dates.
- NSW (Tweed) times recorded as UTC+11 local summer time.

## Tags

New tags coined for this location: `surfing`, `surf-life-saving`,
`ocean-swim`, `first-nations`, `pottery`, and sport names
(`aussie-rules`, `horse-racing`, `boxing`, `triathlon`, `hockey`,
`equestrian`, `volleyball`, `netball`, `motorsport`, `golf`,
`martial-arts`), following Bristol's convention of tagging sport by name.
