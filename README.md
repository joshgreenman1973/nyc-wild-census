# The other New Yorkers

A map and census of the wild animals recorded in New York City: the coyotes, seals, owls, foxes, turtles and salamanders that live in the five boroughs. Pigeons, rats, squirrels, cats and dogs are set aside.

Live: https://joshgreenman1973.github.io/nyc-wild-census/

## What the page shows

1. A map of every research-grade iNaturalist sighting from the past year, colored by animal class. It opens on the last 120 days, and a picker switches to the last week, 30 days, 120 days or year, or to any custom span. A search box finds any species on the map as you type. Mammals, reptiles and amphibians are shown in full. Among birds, the map plots only hawks and eagles, falcons, owls, herons and egrets, cormorants and loons, because the full bird list runs to hundreds of species. An optional layer adds birds from eBird.
2. A short explanation of how a sighting becomes a research-grade record.
3. Notable lately: animals seen in the last 120 days that turn up rarely in the city's records. The mink, the river otter, the sei whale and stray sea turtles have all appeared here.
4. The full census: every wild species on record, most-seen first, searchable and filterable by class.
5. Zoo and aquarium species, listed separately (see the methodology below).
6. Urban Park Ranger animal calls: the Rangers' own response log, with the species they are called to most and how each animal turned out.

Clicking an animal in the notable feed or the census filters the map to that species, zooms to where it was recorded and names it above the map. The census covers every year and every bird, and the map covers one year and a few bird orders, so some species have no points on the map. For those, the page says why and points to the eBird layer or to the date of the last record.

## Birds

iNaturalist holds about 232,000 New York City bird records; eBird holds about 15.1 million. An iNaturalist count of a bird says more about who carries a camera than about how rare the bird is, so birds are left out of the count-based rarity ranking.

Birds come from eBird in two places. The map's optional eBird layer shows the latest record of each species in each borough over the past 30 days. The notable feed carries birds that eBird's filters flagged as outside expectations for that county. Those filters also fire on common birds seen out of season or in unusual numbers (they flagged Mute Swan in all five boroughs), so the page calls these birds "unexpected" and never "rare." The feed lists birds flagged in only one borough first.

eBird asks for attribution with a link back, and its terms restrict redistributing its data in the original form. This project publishes a derived subset, one record per species per borough, and credits eBird on the map and in every eBird popup. The eBird key lives in the `EBIRD_API_KEY` repository secret, and in the macOS Keychain item of the same name for local runs.

## Sources

| Source | What it powers | Endpoint |
|---|---|---|
| [iNaturalist API](https://api.inaturalist.org/v1/docs/) | census, map, notable feed | `place_id=674` (New York City), `quality_grade=research` |
| [eBird API 2.0](https://documenter.getpostman.com/view/664302/S1ENwy59) | optional bird layer, birds in the notable feed | recent and notable observations for the five county regions, `US-NY-005`, `047`, `061`, `081`, `085`; needs a free key |
| [NYC Open Data, Urban Park Ranger Animal Condition Response](https://data.cityofnewyork.us/Environment/Urban-Park-Ranger-Animal-Condition-Response/fuhs-xmg2) | Ranger section | Socrata dataset `fuhs-xmg2` |

iNaturalist marks an observation "research grade" when it has a photo, a date and a location, and at least two-thirds of identifiers agree on the species. That is the community's confidence bar. It makes no claim to be a scientific survey.

## Methodology and limits

- Counts measure reporting effort. iNaturalist records show where people look and photograph, so a heavily birded park (Central Park, Prospect Park, Jamaica Bay) will out-report a quiet corner of Staten Island. Read a count as how often a species is reported.
- "Notable" means rarely reported. The feed ranks species by their all-time research-grade records in New York City: 25 or fewer is tagged Rare, 26 to 100 Uncommon and 101 to 400 Seldom seen. A low count can mean a rare animal (river otter), one that is hard to spot (most bats), an escaped or released pet (map turtles, green anoles, house geckos) or a species new to the city. Check a tag before treating it as a finding.
- Escaped and released pets stay in the data, because they are part of the record. A Rare tag on one of them says nothing about a wild population.
- Zoo and aquarium records are removed from the map, the notable feed and the species counts. Observers rarely mark exhibit animals as captive, so an exotic species logged inside the Bronx Zoo reptile house can reach research grade. With those records removed, each species' count is its wild records only. A species with two-thirds or more of its records at a zoo is moved out of the wild census and into the zoo and aquarium list. At the moment that is one species, the flat-tailed house gecko.
  - The zoo check uses iNaturalist's own place labels. Four zoos have their own iNaturalist place boundaries and are counted directly. The Bronx Zoo and the New York Aquarium have none, so the build pulls every observation in a box around each and keeps only those iNaturalist labels "Zoo" or "Aquarium." A wild Bronx River otter, labeled "Bronx," stays in the census, and an exhibit gecko labeled "Bronx Zoo" is caught. Counting everything inside the box would have marked the otter, the beavers and every wild bird near the zoo as captive.
- iNaturalist blurs the coordinates of sensitive or threatened species, so some points are imprecise on purpose.
- Eight common species are flagged and hidden by default: rock pigeon, house sparrow, European starling, brown rat, house mouse, eastern gray squirrel, domestic cat and domestic dog. Each is marked `ubiquitous: true` in the data, and the switch "Include pigeons, rats, squirrels and the rest" brings them back. The American red squirrel and the southern flying squirrel are rare in the city and stay in the wild census.
- The Ranger log records calls the Urban Park Rangers answered, many of them for raccoons, injured birds and loose pets, so it tracks run-ins and rescues more than it tracks wildlife.

## How it is built

`build_data.py` fetches everything and writes seven JSON files into `data/`:

- `census.json`: every wild vertebrate species with its all-time research-grade count in New York City, a photo and its class
- `zoo_species.json`: species whose records come mostly from a zoo or aquarium
- `sightings.json`: a year of geotagged observations for the map, fetched with iNaturalist's `id_below` cursor because page numbering stops at 10,000 results
- `notable.json`: rarely reported species seen recently, plus eBird's flagged birds, for the feed
- `ebird.json`: the optional bird layer, the latest eBird record per species per borough over the past 30 days
- `rescues.json`: Ranger responses, a recent list plus totals by species, borough and condition
- `meta.json`: build time, headline totals and source notes

`index.html` is one page (Leaflet and plain JavaScript) that reads those files. It takes its fonts, colors and layout from `house.css`, a copy of the shared house style. There is no build step for the page.

```bash
python3 build_data.py
```

That refreshes all the data in a few minutes, with pauses between requests. To view the page locally:

```bash
python3 -m http.server 8731
```

Then open http://localhost:8731.

## Refresh

A GitHub Action (`.github/workflows/refresh.yml`) runs `build_data.py` every day at 7:40 a.m. Eastern and commits the new `data/` files, which keeps the map and the notable feed current.

## Credit

Built by Josh Greenman. Observation data © iNaturalist contributors under their Creative Commons licenses. Bird data provided by eBird (ebird.org), Cornell Lab of Ornithology. Ranger data from the City of New York (NYC Open Data). This project is not affiliated with iNaturalist, eBird or the City of New York.
