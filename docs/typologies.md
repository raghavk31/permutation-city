# Typologies: programme first, precedents as seeds

Draft, 28 October 2026. The library itself now lives in code and on the site: the entries,
figures and sources in `app/engine/typology/library.ts`, the grammar in
`app/engine/typology/grammar.ts`, and the page at `/typologies` (`app/ui/typologies/`), where
every precedent is drawn from its own seed. This document keeps the method; the per-precedent
notes below were the first draft and the code is now the one to keep current.

The building-scale search starts from programme and from precedents:
forms that people built over centuries for a climate and a material, and a few modern ones that
did the same with new means. Each precedent is written down as numbers in one shared grammar,
seeds the first generation of the search for its programme, and is then evolved for this site's
sun, wind, water and density. Nothing here is built yet.

Every figure carries its source. A figure marked **assumed** has no source we could read and is a
placeholder until one is found. Confidence is **high** (a primary or scholarly source),
**medium** (a reliable secondary source, or sources that agree), or **low** (one popular source,
or sources that disagree).

## The pipeline

1. **Programme from the land.** Each block or piece of ground gets a programme from the layers
   already in the engine (flow lines, sinks, flood depth, wind, street integration, junctions).
   Quantities come from the population the housing holds, through published norms.
2. **Precedents for the programme.** The library lists, per programme, the precedents that serve
   it, with their climate of origin and the mechanism that answers it.
3. **One grammar.** Every precedent is a point in the same set of parameters (below), so two
   precedents can be crossed and the child is a real hybrid.
4. **Precedents seed the search.** Generation 0 of each programme's search is its precedents,
   scaled to the block. Their scores make the first front.
5. **Evolution reaches the density.** Floor area within 10% of the block's target is a
   constraint, as at urban scale. Precedents that are too sparse are not removed: the grammar's
   ranges reach past each precedent's own, so the search can stack, repeat, raise or join them
   until they carry the density.
6. **Drift.** Each result reports its nearest precedent and how far it moved from it, parameter by
   parameter. "A pol reaches FSI 2.5 with little change; a tulou needs a second ring and a
   narrower court" is a finding a designer can use.

## Climate match

Each precedent's location and each site have monthly normals from NASA POWER's climatology
(MERRA-2 reanalysis, cells about 50 km across, 2001-2025), fetched by
`pc/typology_climate.py` into `app/engine/typology/climate.json`. One source for every place,
so a site and a precedent are compared like with like. Six numbers describe a climate:
summer heat (mean daily maximum of the hottest month), winter cold (mean daily minimum of the
coldest month), the day-night swing, annual rain, how much of it falls in the wettest three
months, and humidity in the hottest month. Each difference is divided by a step a person would
notice (3 °C, 4 °C, 3 °C, a doubling of rain, 15 points of seasonality, 12 points of humidity)
and the steps are combined as a root mean square (`app/engine/typology/climate.ts`). The page
orders the library by this distance to a chosen site and says the biggest differences in plain
words; each precedent's panel draws the two climates month by month.

Limits: 50 km cells give a region's climate, not a street's or a valley's; the mean daily
maximum and minimum are the monthly mean plus or minus half the mean daily range; wind is not
yet part of the match.

## Bengaluru's climate, and what transfers

Bengaluru sits in the NBC 2016 **temperate** zone at about 920 m (ASHRAE/NBC paper below; medium).
It is mild all year with two monsoons. The engine already has its hot-afternoon wind axis
(`pc/wind.py`) and land surface temperature, so the site's own numbers decide, not the label.

What matters most here, in order: **shade** on streets and façades in the hot months (March to
May), **cross-ventilation** through the year, and **rain** handled where it falls. Thermal mass
matters less than in Ahmedabad or Kutch. So from each precedent we take the mechanism that fits:
- from hot-dry precedents (pol, bhunga, stepwell): mutual shading, deep narrow streets, the
  chowk as a light and air well, storage of rain below ground;
- from warm-humid precedents (tulou, nalukettu, chang ghar): courts open to rain, deep eaves,
  raised floors, rooms one deep for cross-ventilation;
- from modern precedents (tube house, Belapur, Aranya, chawl): density at low cost, stack
  ventilation in section, incremental growth.

## The grammar

Shared by every precedent. Ranges are the search's, wider than any precedent's own.

| Group | Parameter | Range (search) | Notes |
|---|---|---|---|
| unit | footprint | rectangle, circle | circle for bhunga and tulou rooms |
| unit | width, depth (m) | 2.5-20, 3-24 | room or house |
| unit | storeys | 1-8 | four is the default ceiling (decision 12.12) |
| unit | floor height (m) | 2.5-4.5 | |
| arrangement | kind | row, ring, court, cluster, slab, stacked | |
| arrangement | ring depth (m) | 3-12 | rooms one or two deep |
| arrangement | count (rings, rows, units per cluster) | 1-4, 1-12, 3-12 | |
| arrangement | shared walls | yes / no | pol and chawl share; Belapur and bhunga don't |
| void | inner court or chowk, as a share of the plan | 0-0.5 | |
| void | court height to width | 0.3-4 | sun on the court floor, shade in the afternoon |
| edge | street height to width | 0.5-6 | PLEA 2009: 1.2-5.7 shades 70-90% of a street |
| edge | verandah, otla or gallery depth (m) | 0-3 | |
| edge | eave overhang (m) | 0-2.5 | tulou about 2 m |
| ground | raised floor (m) | 0-4 | chang ghar; raised ground where flood needs it |
| ground | sunken court depth (m) | 0-12 | stepwell, kalyani |
| skin | wall thickness (m) | 0.2-2 | reported, not scored (no thermal model in A) |
| skin | porosity, the share of façade open (jali, louvre) | 0.05-0.6 | cross-ventilation |

## Housing

### Pol house (Ahmedabad; hot-dry)
- **Form:** row houses with shared walls on a dead-end street behind a gate. Narrow frontage,
  deep plan, an internal chowk open to the sky, an otla (raised step) on the street. Upper floors
  often project over the street.
- **Numbers:**
  - frontage about 4-8 m, depth about 15 m, streets about 1-4 m (lecture deck on Scribd; low);
  - pols hold about 5-10 to 50-60 houses (Wikipedia, citing the Bombay Presidency Gazetteer; medium);
  - in the walled city only 17.3% of the area is street (Agarwal, PLEA 2009; medium);
  - a street height to width of 1.2-5.7 shades 70-90% of it; N-S at 1.2 shades as much as E-W at
    2.6 (Agarwal, PLEA 2009, Ecotect simulations; medium);
  - more than 72% of people in shade felt comfortable outdoors at 31 °C (same; medium);
  - most multi-storey houses have a covered rainwater reservoir below the yard (Gazetteer via
    Wikipedia; medium).
- **Mechanism:** mutual shading of streets and walls, a stack of air through the chowk, rain
  stored under the house.
- **Seed:** row, shared walls, width 6, depth 15, storeys 3, chowk 0.12, street H/W 2.5, otla 1.2.
- **Gaps:** chowk size and storeys measured. Rawal (PLEA 2017) logged pol houses for a year; the
  results are behind CEPT's repository, which was unreachable.

### Fujian tulou (Hakka, Fujian; humid subtropical)
- **Form:** one to four concentric rings of identical rooms around a court; each family owns a
  vertical stack. Ground and first floors have no outer windows. Rammed earth walls, about 2 m
  eaves.
- **Numbers** (Wikipedia, "Fujian tulou"; medium; the article's own room totals don't add up in
  two cases):

  | Tulou | Diameter (m) | Storeys | Rooms |
  |---|---:|---:|---|
  | Cuilin Lou | 14 | 3 | |
  | Yuchang Lou | 36 | 5 | 50 per floor |
  | Chengqi Lou | 62.6 | 4 | 72 per level, outer ring; second ring 2 storeys, 40 per level |
  | Eryi Lou | 71 | 4 | 48 per level |
  | Shunyu Lou | 74.1 | 4 | 64; outer wall 15 m high, 1.6 m thick |
  | Fusheng Lou | 77.42 | | |

  - Outer walls about 2 m at the base, about 1 m at the top (same; medium).
  - Chengqi Lou held 57 families, about 300 people (same; medium).
  - Room width at the outer wall for Chengqi Lou: π × 62.6 / 72 ≈ 2.7 m (derived).
- **Mechanism:** a closed ring shades its own court, thick walls damp the swing, the court
  collects rain and air.
- **Seed:** ring, diameter 40, ring depth 8 (assumed), storeys 4, court 0.4, eave 2, porosity
  0.1 on the outside and 0.4 on the court.

### Bhunga (Kutch; hot-dry, seismic)
- **Form:** a single round room with a conical thatched roof on a central post; a family has
  several, set apart.
- **Numbers** (World Housing Encyclopedia report 72, Choudhary, Jaiswal and Sinha, IIT Bombay; high):
  - inner diameter 3-6 m, one storey of 2.5 m;
  - about 3 m between buildings;
  - walls taken about 1 m into the ground as a foundation;
  - three openings: one door, two small windows;
  - few bhongas were badly damaged in the 2001 Bhuj earthquake.
- **Gaps:** wall thickness not given in the report (one build account says 60 cm; low). The
  arrangement round a shared yard is described in popular sources only (assumed).
- **Mechanism:** a round plan with no corners to crack and a small surface for its volume;
  thick earth walls; separate rooms round an outdoor living yard.
- **Seed:** cluster, circle, diameter 5, storeys 1, units per cluster 5, gap 3. The furthest from
  Bengaluru's density: the drift readout will show what it takes (a stacked or ringed bhunga).

### Nalukettu (Kerala; warm-humid)
- **Form:** four wings joined around a nadumuttam, a court open to the sky that takes the rain;
  deep eaves and verandahs.
- **Numbers:** none found in a usable source; one guide quotes 65 air changes an hour with no
  traceable reference. Seed **assumed:** court 6 × 6 m, wings 5 m deep, 1-2 storeys, eave 1.2.
- **Mechanism:** rooms one deep for cross-ventilation, a rain court, eaves over walls.
- **Why keep it:** its climate is the closest to Bengaluru's among the houses here.

### Chang ghar (Mising, Majuli and Dhemaji, Assam; flood plain)
- **Form:** a house on bamboo stilts.
- **Numbers:**
  - platforms "at least 10 feet" (about 3 m) high on Majuli (UNDRR feature; medium);
  - in Dhemaji, raised about one foot above last year's flood: "water up to five feet, we raise
    to six" (Dialogue Earth; medium);
  - poles set in pits about 3.5 feet deep (same; medium).
- **Mechanism:** the floor sits above the flood; the ground below stays open to water.
- **Use here:** the raised-floor parameter, set per block from the 100-year flood depth plus a
  freeboard (0.3 m, assumed). It answers the rain shock directly.

### Tube house (Charles Correa, Ahmedabad, 1961-62)
- **Numbers:**
  - about 3.6 m wide and 18.2 m long (secondary sources; low);
  - row houses at the same density as the walk-up flats the brief asked for (Charles Correa
    Foundation; high).
- **Mechanism:** a sloping section draws warm air up and out at the top, with a low inlet; a
  pergola over the inner court.
- **Seed:** row, shared walls, width 3.6, depth 18, storeys 2, stack section.

### Chawl (BDD chawls, Mumbai)
- **Numbers:** ground plus three; about 10 rooms of about 160 sq ft (about 15 m²) on each side
  of a central corridor about 3 m wide; courtyards between buildings; 207 buildings with
  16,544 tenements (court filing, livelaw; medium).
- **Mechanism:** a shared corridor or gallery as the street of the building.
- **Seed:** slab, rooms 3 × 5 m, double-loaded, corridor 3 m, storeys 4.

### Belapur incremental housing (Correa, Navi Mumbai, 1983-86)
- **Numbers** (Charles Correa Foundation; high):
  - plots 45-70 m², each house free-standing (no party walls), so each can grow;
  - seven houses around a shared court 8 × 8 m;
  - three of those around a court 12 × 12 m (21 houses);
  - three modules around a space about 20 × 20 m;
  - designed for about 500 people per hectare, open space and schools included.
- **Mechanism:** a hierarchy of courts; low rise at high density; growth over time.
- **Seed:** cluster, 7 units per court, court 8, storeys 1-2.

### Aranya (B. V. Doshi, Indore, 1983-89)
- **Numbers:** about 6,500 dwellings on 85 ha net for 60,000 people, about 76 dwellings a
  hectare; smallest plots 35 m², given as a plinth, a service core and one room; six sectors
  around a central business spine (Aga Khan Award citation; high).
- **Mechanism:** the street as the shared room; houses grow around a core.
- **Seed:** row, width 4.5, depth 8, storeys 1-3, with the service core fixed.

## Water

### Stepwell (vav, baori)
- **Rani ki Vav, Patan:**
  - about 64-65 m long and 20 m wide, about 27 m deep, seven storeys of terraces;
  - a well shaft about 30 m deep and 10 m across;
  - a tank 9.5 × 9.4 m at 23 m depth
  (Wikipedia and UNESCO nomination; medium).
- **Chand Baori, Abhaneri:** 11 storeys of steps, about 850 AD (popular sources; low).
- **Cooling:** the 5-6 °C at the bottom is tradition, not a measurement. A Cardiff study in
  Jodhpur is measuring it now (ICUC12 abstract); until it reports, the stepwell's cooling stays
  **assumed** and is not scored.
- **Mechanism:** reaches the water table through the year, stores and recharges, a shaded public
  room below the street.
- **Seed:** sunken court, length 40, width 15, depth 12, terraces 5, colonnade storeys 1.
  Scored on storage volume and recharge, not on cooling.

### Kalyani and the kere cascade (Bengaluru)
- **System:**
  - tanks linked by raja kaluves (main channels) down the valleys;
  - each bund has an overflow weir (kodi) and a sluice (toobu);
  - the overflow of one tank feeds the next: Parappana Agrahara, then Kudlu, then Haralur, the
    head of this project's Bengaluru site
  (Down To Earth, Citizen Matters; medium).
- **Kalyani:** a stepped temple tank, often below the water source. The Nandi Tirtha kalyani has a
  two-storey colonnade round it and drains to Jakkarayana kere (Wikipedia; medium). No measured
  sizes found.
- **Use here:** the water edge of the site's own tanks: bund, weir and sluice placed on the flow
  lines; kalyanis as sunken courts on the low points. This is the precedent with the strongest
  claim to belong on the site.

### East Kolkata Wetlands (water, food and waste in one loop)
- **Numbers:**
  - a 12,500 ha Ramsar site (2002);
  - about 4,000 ha of sewage-fed fish ponds (bheris), or 254 ponds on 5,852 ha by another count;
  - the city's 750-1,000 million litres a day of wastewater pass through them
  (India Water Portal, Mongabay India; medium; the figures disagree).
- **Derived:** about 4-8 ha of ponds per million litres a day. Low confidence, but enough to size
  a treatment wetland against a population's sewage.
- **Mechanism:** sun and algae treat sewage; fish and vegetables use the nutrients.
- **Use here:** the precedent for the flows readout (waste to food); a treatment wetland
  typology on low, wet ground.

## Food

### Hydroponic greenhouse
- **Lettuce, Yuma, Arizona (a model, not a farm):** 41 ± 6 kg/m²/yr hydroponic against 3.9 in a
  field; 20 L/kg of water (Barbosa et al. 2015; high as a model, low as a forecast for India).
- **India, closed-loop:** 85 L/kg of water against 1,146 L/kg in open furrow fields; 66 MJ/kg of
  energy (Karimzadeh and Rulli 2025; medium).
- **Mechanism:** food grown where people live, with a fraction of the water. In a warm climate
  the cooling energy is the cost.
- **Seed:** slab, one storey of 4.5 m, porosity high; or on roofs as a second layer.
- **Yield used:** 41 kg/m²/yr, labelled modelled, until an Indian figure is found.

## Mobility and commerce

### Sarai (caravanserai)
- **Numbers:**
  - Saadabad (Azad Kashmir, Mughal): 50 × 50 m, with 13, 13, 12 and 12 rooms on the four sides,
    each about 3 m square (Pakistan Department of Archaeology; medium);
  - Sarai Amanat Khan (Punjab): 168 × 165 m with gateways at the centres of two sides (Wikipedia;
    medium).
- **Mechanism:** a ring of cells round a court, one gate; a place to stop, trade and rest.
- **Use here:** a mobility hub at a busy junction (bus stop, shared bikes, charging, kiosks) built
  as a court ringed by small units.

### Bazaar street
- The pol's otla and projecting upper floors applied to a market street: a shaded arcade at the
  ground floor on busy frontage. Numbers from the pol (street H/W) and from the frontage types
  already in the engine. **Assumed** until a measured bazaar section is found.

## Education

### Laurie Baker's schools (Kerala)
- Classrooms each of their own shape round courtyards; brick jali walls; sloping roofs with
  vents (Arts Illustrated, Harvard GSD; low on numbers, none measured).
- **Seed** (assumed): cluster of rooms 7 × 8 m round a court of 12 × 12 m, one or two storeys,
  porosity 0.4.

## Energy and industry

No vernacular precedent. Massed in A as plain buildings of their use, sized by the norms below:
solar canopies over parking and markets; a biogas plant beside the waste site; workshops on
freight streets, downwind.

## Checked against photographs

29 October 2026: every drawing was set beside photographs of the real thing (Wikimedia Commons,
Wikipedia and the projects' own pages) and corrected where it misled. Fixed: round huts and
domes now read round with their roofs (bhunga, trulli, musgum, igloo, hogan, goahti);
roof pitch and ridge direction (gassho, machiya, tulou, shophouse, pol); saddle roofs
(tongkonan, rumah gadang); houses on water (Ganvié, klong houses, palafitas, floating homes);
canopies stand on posts (Metropol Parasol, Medina umbrellas, Gando's double roof); round
bowls (Moray, Epidaurus); a stepwell steps down its length; Kanchanjunga's corner terraces;
grids with an open square (Jawahar Kala Kendra, Sangrahalaya); Belapur's houses on a square
round each court; the Nalanda campus as brick wings and towers round a pond.

Still not drawn well: djenne's buttresses, a tulou's continuous roof, Sangath's half-sunken
vaults, Santorini and Aït Benhaddou on their slopes, Taos's stepped pueblo, weilongwu's half
ring and pond, Bosco Verticale's planted balconies, Konso's walled hill town. Photos were not
found for several modern works (Aranya, Belapur's later state).

## Public space

Added 28 October 2026: open spaces that do a job for the city as well as being places to be. Each
one holds, cleans or moves water, gives shade, carries sound, feeds people or hands out water,
and is a commons people use every day, so it is looked after. They are tagged **Public space** on
the page (programme `public`); three mechanisms came with them: shade over open ground, plants
and soil cleaning water, and carrying sound to a crowd.

| Job | In the library | Still to add |
|---|---|---|
| Harvest rain from roofs and ground | Nalanda University campus (roofs drain through the pillars to the ponds), kund, Thammasat rooftop farm, Barefoot College, tanka | Fatehpur Sikri's mosque court and tanks; Ryōgoku Kokugikan's roof tank (sizes not found) |
| Store water in public | stepwell, kalyani, kere, Hyderabad baoli, sabil-kuttab, ab anbar, Venice wells, johad | (added 3 Nov: Teppakulam, Chand Baori) |
| Hold a flood, then dry out | water square, Enghave climate park, Chulalongkorn Centenary Park, Bishan-Ang Mo Kio Park, Room for the Waal, Qunli, Cheonggyecheon | (added 3 Nov: Yanweizhou, Tåsinge Plads, cloudburst street, schoolyard storage) |
| Clean water with plants | East Kolkata Wetlands, Houtan Park, Benjakitti Forest Park, green street, DEWATS | Sponge-city bioswales |
| Shade open ground | tree platform (katte), Medina umbrellas, Metropol Parasol, portico, Havana portales, toguna | (added 3 Nov: haat, stoa, chaupal) |
| Cool with water and planting | charbagh garden, Lalbagh and Cubbon Park, Paley Park, Cheonggyecheon | (added 3 Nov: Shalimar Bagh) |
| Gather a crowd | Theatre of Epidaurus, ghats, Nalanda's amphitheatre (in the campus entry) | Greek and Roman theatres in other climates |
| Work in the open | Dhobi Ghat, Fès tannery, Kumbharwada | mandi (haat added 3 Nov) |
| Keep nature in common | sacred grove (devarakadu), chabutro | urban sacred groves of Bengaluru |
| Many small pieces near every door | Van Eyck playgrounds, superblock, chabutro | pocket parks (pol street with chowk and otla added 3 Nov) |

For the search, these are the open ground the city's programme sits round: a block's public
space should be chosen by the job its land can do (low ground and flow lines hold and clean
water; junctions get shade and seats; every few hundred metres, a small doorstep space).

### Dry day and wet day (3 November)

Second round, for part C (architecture-v3 section 14, step P1): every public space now says
what it is on a dry day and on a wet day, which family its shape belongs to and which public
jobs it does beside its climate job. Data in `app/engine/typology/library/open.ts`, joined to
the entries by id; the page draws a second drawing, the wet day, for every space that holds
water (grammar `fill`: water standing in a pit, over terraces, in rain beds or over flat
ground).

| Field | Meaning |
|---|---|
| family | sunk or stepped, basin or wetland, along a flow line, shade over open ground, open field, at the door, street |
| jobs | gather, sit and stay, play, buy and sell, walk through, rites, work in the open, fetch water, be among plants and animals |
| holds | never; in a storm, then drains; through the wet season; all year |
| fills at | the storm (return period, years) at which it starts to take water |
| usable when full | share of its area still usable when it is full |

Most fill thresholds and wet-day shares are **assumed**: few projects publish them. Sourced
ones: Sapporo's schoolyards (30 cm at most, drained within 2 hours of a 10-year storm),
Yanweizhou (terraces under the 20-year flood, bridge above the 200-year), Copenhagen's
cloudburst streets and parks (the 100-year storm), the green street (15 cm in its beds).

Twenty new entries, mostly streets and Indian public ground: Chand Baori, Madurai's
Teppakulam (a festival tank most of the year a cricket ground), the maidan, a bazaar with an
arcade (Johari Bazaar), Pondy Bazaar's pedestrian plaza, a Tender SURE street, the pol
street (otla and chowk), the galli, the weekly haat, Shalimar Bagh, the chaupal,
Yanweizhou Park, schoolyard rain storage, the hutong, Tåsinge Plads, a cloudburst street
(Skt. Kjelds), the woonerf, the stoa, Medellín's green corridors and the deep lane of the
Fès medina (6 K cooler than a wide street at the hottest hour, Johansson 2006). All checked
against photographs from Wikimedia Commons except the schoolyard and Medellín (none found);
three drawings were corrected (the maidan's trees, Shalimar's channels, rain beds that are
planted on a dry day). Street sections themselves (footpath, swale, carriageway) wait for P4.

### River edges (5 November)

For the Taj riverfront (architecture-v3 section 15, step F4): a seventh family of public space,
"At the river's edge", with seven new entries in `app/engine/typology/library/edge.ts`: Mehtab
Bagh and the Mughal riverfront garden (this place's own precedent), Maheshwar's ghats, Asita East
(the same river, in Delhi), Adyar Eco Park, the Berges du Rhône and Buffalo Bayou Park. Varanasi's ghats, Yanweizhou and Room for
the Waal also count as members while staying in their own families, so whole-city runs don't
change.

Its genes describe a section from the street to the water: reach, drop, levels, height and width
of the lowest level, wall or bank, how steep a bank, flood height, trees (`openshape.ts`,
`edgeSection`). That's the shape step F5 will hold against the river's real levels.

**Case studies have to be sound (the user, 5 November).** A member seeds the design search, so it
has to be worth starting from, not just well known. The Sabarmati Riverfront was first included as
a warning and then taken out: it's a bund, concrete walls that narrow the river, and it doesn't
take the river's nature into account. A test keeps it out (`REJECTED_EDGES`). The test for a river
edge: it leaves the river its room, works with the flood, and doesn't push out the people there.

**Hardly anyone publishes a riverfront's section.** Heights and tier widths were searched for
and mostly not found, so `library/edgesections.ts` says for each member which numbers come from
a figure, and the rest are starting points for a search, not measurements. The firmest rule found
is Buffalo Bayou's bank slope (LAF case study): 3:1 or 4:1 preferred, planted 2:1 slopes failed
in places in Harvey, coir-reinforced ones didn't.

Sources disagree on: gardens in Mughal Agra (44 or 11) and Asita East's trees. Koch's book, which would have the
terraces' dimensions, hasn't been read.

Checked against Wikimedia Commons photographs: Maheshwar, Buffalo Bayou, and a Mughal river wall
seen from Mehtab Bagh. That corrected three things: stone drawn as planted banks at Maheshwar,
Buffalo Bayou's levels reading as paving, and Mehtab Bagh drawn as a strip. The photos found for Adyar and Lyon show
little of the section, and none was found for Asita East or Itimad-ud-Daulah's terrace. Still not
drawn: the Mughal wall's towers and pavilions, and Maheshwar's shrines and fort.

### Shaping open ground (3 November)

Step P2 of part C: each family of public space (streets aside, they are P4) as a few genes,
in `app/engine/typology/openshape.ts`, shown on /typologies under "Shaping open ground" with a
drawing of each gene at both ends. A shape and the land it is given make grammar parameters,
so the drawing and the measures need nothing new.

| Family | Genes |
|---|---|
| Sunk or stepped | long ÷ wide; deep ÷ narrow side; levels; steps all round or down the length; water on the wet day ÷ depth; storeys of gallery at the rim |
| Basin or wetland | long ÷ wide; water ÷ land when full; ponds in the chain; depth (m); crown cover on the dry land |
| Along a flow line | long ÷ wide; channel ÷ width; levels of bank; depth below the street (m); flood ÷ depth; crown cover on the banks |
| Shade over open ground | roof or crown ÷ area; height ÷ span; roofs or trees in number; trees or roofs |
| Open field | long ÷ wide; lowered (m); seating banks; share of the edge planted |
| At the door | edge height ÷ width; sides with doors; crown cover |

Sizes appear only where a size is the rule: a pond's or a stream's depth (safety and soil), a
field lowered no more than Japan's 30 cm for a school. Each gene has its limits and the spread
the library's members take, read from their seeds (`shapeOf`); the search starts inside the
spread and may drift to the limits. The measures (`measureShape`) are the stand-ins P5 will
score: water held between the dry and the wet day, share usable when full, steps low enough to
sit on (0.6 m or less) per 100 m², shade as a plan share, enclosure. Checks: Enghave Park reads
as 19,800 m³ against its published 22,600; a 30 cm schoolyard of 4,800 m² holds 1,440 m³.

Weak spots: the stream family has three members, so its spread is narrow (the channel share is
read from the default tread, 0.33 for all three); a tree's height for its span is fixed by the
drawing; a doorstep's raised platform (otla, katte) is not drawn.

## Nature's rules

Added 31 October 2026. Data in `app/engine/typology/nature.ts` (the source of truth),
diagrams in `app/ui/diagrams/nature.ts`, shown on /typologies under "Nature's rules".

What living things and landscapes do that a building or a site can borrow, written as
**genes**. Two kinds: performance genes (biomimicry, leading: they move a score in the
claim's terms: rain, heat, green) and experience genes (biophilia: what makes people feel
well). Two scales, matching the two products: one building on one plot, and the whole site.

Rules for a gene:

- **Ratios carry, sizes don't.** A gene is a ratio, an angle or a share (bifurcation ratio,
  wavelength in channel widths, canopy share, turn between floors), never a size.
- **Two ranges.** The range found in nature, and the range carried into the design, which is
  what the search may use. The second is often `assumed` until a building study is found.
- **Modifiers, not precedents.** In part B a gene adds a range to any precedent's grammar
  (`built.drives` names the setting); it is not a building of its own.
- **Say how it is checked.** `scored` (the engine measures it now: `green_walk`,
  `water_walk`, `valley_free`, the rain shock, shade on public ground), `proxy` (a stand-in
  could be computed) or `argued`.
- **Myth check.** Where the popular story outruns the evidence it is said on the card: the
  Eastgate termite story (the mound breathes with the day's swing, not the colony's heat;
  King, Ocko and Mahadevan 2015), the golden angle as optimal for light (contested; Strauss
  et al. 2020), Murray's law for open drains (derived for full pipes), the fractal stress
  figure (small samples), 40% canopy (measured in one temperate city).

First round, 30 genes:

| Scale | Genes |
|---|---|
| Site, water | river branching (Horton 3-5), Murray's law at drain joins, meanders (10-14 widths, radius 2-3), wetland share (5-10%, assumed: its sources don't support it), forest floor / sponge (70% of the year's rain held), ponds in series (beaver; kere, ahar-pyne), riparian band (15-45 m), mangrove belt (100-500 m) |
| Site, heat and green | canopy share (~40%), forest edge (30-60 m; cool parks 60-120 m across), forest layers (3-5 height bands), wildlife corridors, 3-30-300, fractal skyline (D 1.3-1.5), water in view |
| Building | termite breathing (day-night swing), burrow openings at two heights, cactus ribs (+54% area), elephant skin (water-holding texture), silver ant (reflect and radiate), leaf size by climate (Wright 2017), stomata (openings that close), weaver nest (rooms buried in buffer), penguin huddle (shared walls in the cold), tree shade (60-90% of sun stopped), phyllotaxis (turned floors), fog nets (2-5 L/m2/day), tree-like columns, water-lily ribs, prospect and refuge |

Weak spots: many built ranges are `assumed` (termite's 8 K threshold, fin depth to spacing,
corridor width in a city, shared-wall share); several figures rest on press summaries
(elephant skin 5-10x, penguin 74%); no gene is yet tested in a monsoon city. Candidates to
wire into part B first: wetland share, ponds in series, riparian band, canopy share, tree
shade and leaf size (eave and porosity), as they map to settings the grammar and site already
have and to scores the engine already computes.

## Programme

### Where each goes

| Programme | Where | From |
|---|---|---|
| Water | flow lines, sinks, tank edges | `pc/hydro.py` lines, sinks, lake buffers |
| Food | flat ground that can flood, near water; roofs | flood depth, slope, distance to water |
| Waste | downstream and downwind of homes, on service streets, next to energy and food | wind axis, flow direction, street class |
| Energy | roofs, canopies over parking and markets; biogas beside waste | roof area, the waste site |
| Mobility | busiest junctions, so most homes are within 400-800 m | integration, junctions, existing transit |
| Commercial | busy frontage, near transit | frontage types |
| Residential | safe ground within a walk of school, park and stop | flood, slope, access |
| Education | spread by walking catchment, away from industry and arterials | population, access |
| Industrial | downwind, on freight roads, away from water and homes | wind, street class, buffers |
| Cultural | landmark junctions and water edges | landmarks, lake edges |
| Public space | low ground and flow lines (flood parks, wetlands, tanks); junctions (shade, platforms); one small space within a few hundred metres of every door | `pc/hydro.py` sinks and lines, junctions, walking distance |

### How much

Built 29 October 2026 (`app/engine/plan/programme.ts`, the Explore view "Programme",
`npm run programme-survey`). Every building plot gets a programme after shared ground and
before building types. The figures were read in the URDPFI Guidelines 2014 (published January
2015), Vol I, Chapter 8 (`corpus/_sources/urdpfi-2015-vol1.pdf`; Vol II A and B beside it):

| What | Figure | Source | Confidence |
|---|---|---|---|
| People | the homes' floor area at 20 m² a person | assumed (about 4.5 people in a 90 m² gross flat; Census household size not yet read) | assumed |
| Schools | nursery 2,500 people, 0.08 ha; primary 5,000, 0.4 ha; senior secondary 7,500, 1.8 ha; college 1.25 lakh, 5 ha; anganwadi 5,000, 250 m² | Tables 8.48, 8.49, 8.51 | high |
| Health | dispensary 15,000, 0.1 ha; maternity 45,000, 0.25 ha; polyclinic and 80-bed hospital 1 lakh, 0.25 and 1 ha | Table 8.50 | high |
| Culture | community room and place of worship 5,000; community hall and library 15,000, 2,000 m²; music, dance and drama centre 1 lakh | Table 8.51 | high |
| Shops | convenience 5,000, 1,500 m²; local shopping 15,000, 4,600 m²; community centre 1 lakh, 5 ha | Table 8.61 | high |
| Water | 150 litres a person a day (metropolitan, sewered) | Table 8.26 (CPHEEO 1999) | high |
| Sewage | 80% of the water | CPHEEO, not yet read | assumed |
| Sewage plant land | 5 MLD 0.10 ha ... 50 MLD 0.93 ha | Table 8.35 (CPHEEO) | high |
| Waste | 0.45 kg a person a day (middle of 0.3-0.6) | Table 8.44 (CPHEEO 2000) | high |
| Waste yard land | 200 m² a tonne a day | none found | assumed |
| Industry | 7% of the land (metropolitan cities, 7-8% of the developed area) | Table 5.2 | high; applying a city share to one site is assumed |
| Bus stops | within 400 m of homes (rail 800 m) | Table 6.1 (IGBC 2011) | high |

A facility is placed once per its population served, rounded, and not at all below half of one
(the site leans on its district's). People are solved once before placing (homes are the floor
left after industry and the facilities the people need, at the design's mean density); the
readout then recounts them on the homes actually placed. A facility takes its best plot by the
rules in the table above (scores in `SUIT`), spread over its catchment, then the plots of the
same block nearest it until it has its land; a block too small gives what it has.

First survey (random designs, six a site): 15,000 people on Mumbai Docks, 27,000 on
Bengaluru, 99,000 on Wadaj. The norms take 10% (Bengaluru) to 21% (Wadaj) of the building land
for schools: URDPFI's school land is fixed per child, so the denser the homes, the larger the
share the schools need (a senior secondary school is 1.8 ha, a playfield of 1 ha in it).
Facilities get on average 75-80% of their land; the rest is short because blocks are small
(median building land 0.2 ha a block). Placing adds 50 ms to a Bengaluru plan (about 8%).

Not done yet: police, fire and the post (Tables 8.58-8.59), food and energy (readouts only in
the plan above), the brief's programme mix (recorded, not applied), school playfields as shared
ground. Building types chosen by programme: built 30 October (`docs/built-form.md`, "Precedents
as types").

### Flows between the public systems

| From | To | Loop |
|---|---|---|
| waste | energy | biogas |
| grey water | food | irrigation |
| food scraps | food | compost |
| roof runoff | water | storage and recharge |
| sewage | food | treatment wetland and fish ponds (East Kolkata) |

A readout in A: the share of each flow that closes on the site, and the distance between the
programmes it links. An objective in B.

## Open

- Pol and nalukettu measured sizes: the PLEA 2017 paper (Rawal) and CEPT theses (Belgudri 2013)
  are behind CEPT's repository.
- Stepwell cooling: wait for the Cardiff Jodhpur measurements; not scored until then.
- Kalyani sizes in Bengaluru: a survey (INTACH, or the lake authority) would replace the
  assumed seed.
- An Indian hydroponic yield per m² to replace the Arizona model.
- More precedents for B: wind catchers (badgir), Jaisalmer havelis, Chettinad houses, Bhutanese
  and Ladakhi forms for cold sites, Hassan Fathy's New Gourna.

## Sources

- Agarwal, K. (2009). Residential Cluster, Ahmedabad: Housing based on the traditional Pols. PLEA 2009, Quebec. <https://web.faaad.ulaval.ca/plea2009/Papers/1.CHALLENGE/1.2%20City/POSTER/1-2-22-PLEA2009Quebec.pdf>
- Pol (housing), Wikipedia. <https://en.wikipedia.org/wiki/Pol_(housing)>
- Pol lecture deck (Scribd). <https://www.scribd.com/document/967974708/Lecture-16>
- Rawal, R. (2017). What do the traditional pol houses teach us for contemporary dwellings in India? PLEA 2017. <https://betarepo.cept.ac.in/items/7ce689da-c323-454b-92a6-3976589067f4>
- Fujian tulou, Wikipedia. <https://en.wikipedia.org/wiki/Fujian_tulou>
- Choudhary, M., Jaiswal, K., Sinha, R. Traditional rural house in Kutch region of India (bhonga). World Housing Encyclopedia report 72. <https://wheki-dev.globalquakemodel.org/reports/report_72>
- UNDRR, India's Mising community and flood adaptation. <https://www.preventionweb.net/news/indias-mising-community-seeks-expand-its-indigenous-adaptation-practices-response-climate>
- Dialogue Earth, Adapting to Brahmaputra floods. <https://dialogue.earth/en/livelihoods/adapting-to-brahmaputra-floods-assam-mising-miyah/>
- Charles Correa Foundation, Tube Housing. <https://charlescorreafoundation.org/2022/03/13/tube-housing/>
- Charles Correa Foundation, Incremental Housing (Belapur). <https://charlescorreafoundation.org/2022/03/13/incremental-housing/>
- Aga Khan Award, Aranya Community Housing. <https://the.akdn/en/how-we-work/our-agencies/aga-khan-trust-culture/akaa/aranya-community-housing>
- BDD chawls, court filing. <https://www.livelaw.in/pdf_upload/26680000043201915-453736.pdf>
- Rani ki Vav, Wikipedia. <https://en.wikipedia.org/wiki/Rani_ki_Vav>
- ICUC12 abstract, stepwell cooling in Jodhpur. <https://meetingorganizer.copernicus.org/ICUC12/ICUC12-1020.html>
- Down To Earth, When lakes were tanks. <https://www.downtoearth.org.in/environment/when-lakes-were-tanks-45815>
- Citizen Matters, Introduction to Bangalore's tanks. <https://citizenmatters.in/2386-bangalores-tanks/>
- Sri Dakshinamukha Nandi Tirtha Kalyani Kshetra, Wikipedia. <https://en.wikipedia.org/wiki/Sri_Dakshinamukha_Nandi_Tirtha_Kalyani_Kshetra>
- India Water Portal, East Kolkata wetland system. <https://www.indiawaterportal.org/health-and-sanitation/urban-sanitation/east-kolkata-wetland-system-low-cost-efficient-ecological-water-treatment>
- Mongabay India, East Kolkata Wetlands and carbon. <https://india.mongabay.com/2018/04/east-kolkata-wetlands-lock-down-over-60-percent-carbon-from-sewage-study/>
- Barbosa, G. L. et al. (2015). Comparison of Land, Water, and Energy Requirements of Lettuce Grown Using Hydroponic vs. Conventional Agricultural Methods. <https://pmc.ncbi.nlm.nih.gov/articles/PMC4483736/>
- Karimzadeh and Rulli (2025), lettuce water use by system and country. <https://re.public.polimi.it/handle/11311/1313676>
- Sarai Amanat Khan, Wikipedia. <https://en.wikipedia.org/wiki/Sarai_Amanat_Khan>
- Pakistan Department of Archaeology, Saadabad caravan sarai. <https://doam.gov.pk/sites/6680>
- Arts Illustrated, Laurie Baker. <https://artsillustrated.in/architecture/brick-by-brick/>
- Harvard GSD, Natural Ventilation in the Work of Laurie Baker. <https://www.gsd.harvard.edu/project/natural-ventilation-in-the-work-of-laurie-baker-1>
- ASHRAE 2018 Building Performance Analysis paper, India's climate zones (Bengaluru temperate). <https://www.ashrae.org/File%20Library/Conferences/Specialty%20Conferences/2018%20Building%20Performance%20Analysis%20Conference%20and%20SimBuild/Papers/C070.pdf>

## Climate challenges

Added 31 October 2026 (`app/engine/typology/challenges.ts`). For one plot, precedents are chosen
by the climate challenges they answer, not by how alike their climate is (user, 31 October): a
precedent from anywhere can teach a place about a problem they share.

- **Challenges** are read from the monthly normals, each weighted 0 to 1 between two
  thresholds (assumed, design judgement): hot days (hottest month's mean maximum 30 to 38 °C),
  humid heat and dry heat (read month by month: a warm month's humidity 60 to 80%, a hot
  month's 50 down to 30%), a day-night swing (8 to 14 °C), cold (coldest month's mean minimum
  8 down to -8 °C), heavy rain (800 to 2000 mm), rain in one season (45 to 70% of the year's
  rain in three months), little rain (600 down to 250 mm). The person can add floods or a water
  shortage, or change a weight.
- **Answers:** each challenge lists the mechanisms that answer it and those that work against
  it (evaporative cooling and compact, closed forms in humid heat; open skins in the cold).
  Each answering mechanism a precedent has answers half of what is left of the challenge (one
  1/2, two 3/4); each one against costs a quarter of its weight.
- **Bias to know:** a precedent with more mechanisms written down scores higher; mechanisms
  are tagged, not measured.

Bengaluru (Haralur cascade) reads as hot days 0.67, day-night swing 0.65, dry heat 0.20, humid
heat 0.15, rain in one season 0.12. Its best-answering houses: pol, Huizhou, Straits shophouse,
Oaxaca patio house, Chettinad. Mumbai's: Chettinad, Malnad house, nalukettu, Hoi An.
