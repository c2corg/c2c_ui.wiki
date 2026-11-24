The markers of the waypoints on the map of the site (`/map`), in the colours of their category. Inspired by the points of interest of [gpx.studio](https://gpx.studio); the icons stay those of Camptocamp, white on a disc.

- Introduced by [c2c_ui#5215](https://github.com/c2corg/c2c_ui/pull/5215), the hut categories by [v6_api#2693](https://github.com/c2corg/v6_api/pull/2693).
- Shown on `/map` by default; `/map?monochrome=true` draws them all in the orange of the site (`#F93`), as the other maps.
- Defined in `src/components/map/map-documents.ts` (`CATEGORY_COLORS`, `WAYPOINT_CATEGORIES`, `SLEEP_LOOKS`, `waypointCategoryLook`).
- The renderings below come from that code (`featureStyle`, compact markers, 3× their size on the map).

## Places to sleep

The huts are told apart by the `hut_category` the API gives in the waypoint listings:

- `wardened`: a staffed capacity, or open only when wardened (`accessible_when_wardened`). Most "always open" huts are wardened ones with a winter room.
- `shelter`: no bed (capacity 0).
- else its custodianship: `always_accessible`, `no_warden`, `key_needed`.

Red: a hut or a gîte with beds. Yellow: a roof only, or a key to fetch. Without `hut_category` (an older API), a hut keeps the yellow of the places to sleep.

| What | Colour | Icon | Rendering |
|---|---|---|---|
| hut, wardened (staffed capacity, or open only when wardened) | red `#d32f2f` | `waypoint/hut` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-wardened.png" width="32" alt="hut, wardened (staffed capacity, or open only when wardened)"> |
| hut, always open, no staff | red `#d32f2f` | `waypoint/shelter` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-always_accessible.png" width="32" alt="hut, always open, no staff"> |
| hut, no warden | red `#d32f2f` | `waypoint/shelter` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-no_warden.png" width="32" alt="hut, no warden"> |
| hut, key needed | dark yellow `#c99700` | `fa-key` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-key_needed.png" width="32" alt="hut, key needed"> |
| hut without beds (capacity 0) | dark yellow `#c99700` | `fa-angle-up` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-shelter.png" width="32" alt="hut without beds (capacity 0)"> |
| hut, custodianship unknown | dark yellow `#c99700` | `waypoint/hut` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-unknown.png" width="32" alt="hut, custodianship unknown"> |
| gîte | red `#d32f2f` | `fa-house-flag` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/gite.png" width="32" alt="gîte"> |
| shelter | dark yellow `#c99700` | `fa-angle-up` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/shelter.png" width="32" alt="shelter"> |
| bivouac | dark yellow `#c99700` | `waypoint/bivouac` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/bivouac.png" width="32" alt="bivouac"> |
| camp site | dark yellow `#c99700` | `waypoint/camp_site` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/camp_site.png" width="32" alt="camp site"> |
| base camp | dark yellow `#c99700` | `waypoint/base_camp` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/base_camp.png" width="32" alt="base camp"> |

## The other waypoints

Green: the mountain. Blue: the water. Dark blue: the accesses served by public transport. Coral: food. Pink: paragliding. Dark grey: the others (and the accesses without public transport, as car parks).

| What | Colour | Icon | Rendering |
|---|---|---|---|
| climbing indoor | green `#008000` | `waypoint/climbing_indoor` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/climbing_indoor.png" width="32" alt="climbing indoor"> |
| climbing outdoor | green `#008000` | `waypoint/climbing_outdoor` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/climbing_outdoor.png" width="32" alt="climbing outdoor"> |
| pass | green `#008000` | `waypoint/pass` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/pass.png" width="32" alt="pass"> |
| slackline spot | green `#008000` | `waypoint/slackline_spot` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/slackline_spot.png" width="32" alt="slackline spot"> |
| summit | green `#008000` | `waypoint/summit` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/summit.png" width="32" alt="summit"> |
| bisse | deep sky blue `#00bfff` | `waypoint/bisse` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/bisse.png" width="32" alt="bisse"> |
| canyon | deep sky blue `#00bfff` | `waypoint/canyon` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/canyon.png" width="32" alt="canyon"> |
| lake | deep sky blue `#00bfff` | `waypoint/lake` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/lake.png" width="32" alt="lake"> |
| waterfall | deep sky blue `#00bfff` | `waypoint/waterfall` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/waterfall.png" width="32" alt="waterfall"> |
| waterpoint | deep sky blue `#00bfff` | `waypoint/waterpoint` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/waterpoint.png" width="32" alt="waterpoint"> |
| access served by public transport | dark blue `#00008b` | `waypoint/access` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/access-transport.png" width="32" alt="access served by public transport"> |
| local product | coral `#ff7f50` | `waypoint/local_product` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/local_product.png" width="32" alt="local product"> |
| paragliding landing | hot pink `#ff69b4` | `waypoint/paragliding_landing` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/paragliding_landing.png" width="32" alt="paragliding landing"> |
| paragliding takeoff | hot pink `#ff69b4` | `waypoint/paragliding_takeoff` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/paragliding_takeoff.png" width="32" alt="paragliding takeoff"> |
| access (no public transport) | dark grey `#444444` | `waypoint/access` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/access.png" width="32" alt="access (no public transport)"> |
| cave | dark grey `#444444` | `waypoint/cave` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/cave.png" width="32" alt="cave"> |
| locality | dark grey `#444444` | `waypoint/locality` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/locality.png" width="32" alt="locality"> |
| misc | dark grey `#444444` | `waypoint/misc` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/misc.png" width="32" alt="misc"> |
| virtual | dark grey `#444444` | `waypoint/virtual` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/virtual.png" width="32" alt="virtual"> |
| weather station | dark grey `#444444` | `waypoint/weather_station` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/weather_station.png" width="32" alt="weather station"> |
| webcam | dark grey `#444444` | `waypoint/webcam` | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/webcam.png" width="32" alt="webcam"> |


---

# En français

## Où dormir

Les refuges se distinguent par le `hut_category` fourni par l'API dans les listes de waypoints :

- `wardened` : une capacité gardée, ou ouvert uniquement lorsqu'il est gardé (`accessible_when_wardened`). La plupart des refuges « toujours ouverts » sont des refuges gardés avec une pièce d'hiver.
- `shelter` : sans couchage (capacité 0).
- sinon, selon leur gestion : `always_accessible`, `no_warden`, `key_needed`.

Rouge : un refuge ou un gîte avec des couchages. Jaune : un simple abri, ou une clé à récupérer. Sans `hut_category` (ancienne API), un refuge garde le jaune de la catégorie « Où dormir ».

| Élément | Rendu |
|---|---|
| refuge, gardé (capacité gardée, ou ouvert uniquement lorsqu'il est gardé) | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-wardened.png" width="32" alt="refuge, gardé (capacité gardée, ou ouvert uniquement lorsqu'il est gardé)"> |
| refuge, toujours ouvert, sans personnel | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-always_accessible.png" width="32" alt="refuge, toujours ouvert, sans personnel"> |
| refuge, sans gardien | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-no_warden.png" width="32" alt="refuge, sans gardien"> |
| refuge, clé nécessaire | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-key_needed.png" width="32" alt="refuge, clé nécessaire"> |
| refuge sans couchage (capacité 0) | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-shelter.png" width="32" alt="refuge sans couchage (capacité 0)"> |
| refuge, gestion inconnue | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/hut-unknown.png" width="32" alt="refuge, gestion inconnue"> |
| gîte | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/gite.png" width="32" alt="gîte"> |
| abri | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/shelter.png" width="32" alt="abri"> |
| bivouac | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/bivouac.png" width="32" alt="bivouac"> |
| aire de camping | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/camp_site.png" width="32" alt="aire de camping"> |
| camp de base | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/base_camp.png" width="32" alt="camp de base"> |

## Les autres waypoints

- Vert : la montagne. 
- Bleu clair : l'eau. 
- Bleu foncé : les accès desservis par les transports en commun. 
- Corail : l'alimentation. 
- Rose : le parapente. 
- Gris foncé : les autres (et les accès sans transports en commun, comme les parkings).

| Élément | Rendu |
|---|---|
| escalade en salle | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/climbing_indoor.png" width="32" alt="escalade en salle"> |
| escalade en extérieur | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/climbing_outdoor.png" width="32" alt="escalade en extérieur"> |
| col | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/pass.png" width="32" alt="col"> |
| spot de slackline | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/slackline_spot.png" width="32" alt="spot de slackline"> |
| sommet | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/summit.png" width="32" alt="sommet"> |
| bisse | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/bisse.png" width="32" alt="bisse"> |
| canyon | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/canyon.png" width="32" alt="canyon"> |
| lac | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/lake.png" width="32" alt="lac"> |
| cascade | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/waterfall.png" width="32" alt="cascade"> |
| point d'eau | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/waterpoint.png" width="32" alt="point d'eau"> |
| accès desservi par les transports en commun | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/access-transport.png" width="32" alt="accès desservi par les transports en commun"> |
| produit local | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/local_product.png" width="32" alt="produit local"> |
| atterrissage parapente | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/paragliding_landing.png" width="32" alt="atterrissage parapente"> |
| décollage parapente | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/paragliding_takeoff.png" width="32" alt="décollage parapente"> |
| accès (sans transports en commun) | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/access.png" width="32" alt="accès (sans transports en commun)"> |
| grotte | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/cave.png" width="32" alt="grotte"> |
| lieu-dit | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/locality.png" width="32" alt="lieu-dit"> |
| divers | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/misc.png" width="32" alt="divers"> |
| virtuel | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/virtual.png" width="32" alt="virtuel"> |
| station météo | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/weather_station.png" width="32" alt="station météo"> |
| webcam | <img src="https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/waypoint-palette/webcam.png" width="32" alt="webcam"> |

