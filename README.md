# Rhokana-Mine-3D
Interactive historical reconstruction of Rhokana Mine, Zambia, c.1960

This is an interactive 3D reconstruction of Rhokana Mine in Kitwe (then Northern Rhodesia, now Zambia) in the early 1960s. It covers the Nkana plant, South Ore Body (SOB) Shaft, Central Shaft, and the Nkana West and Wusikili mine townships.

Open `index.html` through GitHub Pages or another web server. Drag to rotate, scroll or pinch to zoom, and right-drag to pan. Click any structure to see its sources and how much of it is estimated.

Created by Duncan Money.

## Sources

**Map**
- Kitwe street map, 1:20,000, Federal Department of Trigonometrical and Topographical Surveys, c.1961

**Photographs**
- Nkana smelter, *Rhokana Review*, October 1951
- Central Shaft with dust collecting plant, 1952
- Smelter plant seen from Central Shaft, 1954
- Looking west from the cobalt plant (smelter left, acid plant right), 1954
- Aerial view of South Ore Body Shaft, *Rhokana Review*, February 1955
- Aerial view of Rhokana, Commonwealth Mining Congress, 1960
- General view of Rhokana Treatment Division, c.1962
- South Ore Body Shaft, Kitwe-Nkana (colour, undated)
- View of the smelter stack from 1 km east, Duncan Money, 2026

**Other sources**
- J. P. Raisin, "Trackless draw-point loading at Nchanga Consolidated Copper Mines Limited, Rokana Division", *Journal of the South African Institute of Mining and Metallurgy* 74 (August 1973), Fig. 1
- Modern satellite imagery (Google Maps; Airbus, Maxar Technologies, 2026)

## Method

- **Layout.** The 1961 map was fitted to its 1 km UTM grid (zone 35, Arc 1950 datum) to within about 3 m. The model is laid out on it at true scale. The ground is flat.
- **Buildings.** Outlines were traced from the map's solid building symbols. No published heights were found, so heights are estimated from the photographs.
- **Stack, headframes and cooling tower.** These were modelled by hand from the photographs.
  - The smelter stack, cooling tower and SOB headframe still stand. Their positions come from modern satellite imagery.
  - The stack's height (about 105 m, likely range 90–120 m) was measured from a 2026 ground photograph taken a known distance away.
  - Central Shaft's position comes from Raisin's 1973 mine plan, fitted to Mindola and SOB shafts. A headframe still standing at that spot confirms it.
- **Railways, slag dump and Uchi slimes dam.** These were traced from the map.
- **Housing.** Houses are generated on the mapped street blocks, not individually surveyed.
  - Nkana has bungalows among trees, following the foreground of the c.1962 aerial.
  - Wusikili has rows of small red-roofed houses, following the SOB colour photograph.
  - Blocks with no photographic source are shown as streets only.
- **Confidence ratings.** Each structure is rated by how much of it is documented:
  - *Documented:* the building survives and its 1961 outline is confirmed by modern imagery.
  - *Partly estimated:* the position or outline is documented, but the height or form is estimated.
  - *Mostly estimated:* the reconstruction rests mainly on interpretation.

## Limitations and planned updates

The smelter building, demolished since, is the least well documented large structure. Photographs held in other archives are expected in early 2027. Mindola shafts are not yet included.

## Licence

This reconstruction is licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Anyone may share, reuse and adapt it, including commercially, provided they credit it. Suggested credit:

> Duncan Money, *Rhokana Mine, Kitwe, c.1960–62* (3D reconstruction, 2026).

The licence covers the reconstruction itself: the model, its data and the generated ground texture. The historical photographs listed above remain under their own terms. The 1961 survey map reproduced in `ground_map.jpg` is a government work more than 50 years old and is out of copyright under section 12(2) of Zambia's Copyright and Performance Rights Act.

## Files

| File | Contents |
|---|---|
| `index.html` | The viewer (uses three.js r128, loaded from a CDN) |
| `scene.json` | Building outlines, heights, sources and placements of houses and trees |
| `ground_land.jpg` | Ground texture generated from the 1961 map |
| `ground_map.jpg` | The 1961 map fitted to the model, for the overlay slider |
