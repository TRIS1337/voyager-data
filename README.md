# voyager-data

Terrain and colour tiles for the other worlds of the [Voyager / Mars Explorer](https://github.com/TRIS1337/voyager-mars)
(live: https://tris1337.github.io/voyager-mars/). Mars and the Moon live in that repository; this one holds Mercury,
Venus and Earth, so each site stays under GitHub Pages' 1 GB limit. The explorer reads them from
`https://tris1337.github.io/voyager-data/<world>/` (the same origin, so no CORS setup is needed).

Every layer is cut by [`tools/worlds/tile_body.py`](https://github.com/TRIS1337/voyager-mars/blob/main/tools/worlds/tile_body.py)
in the main repository, in the same layout as Mars and the Moon:

| layer | what |
| --- | --- |
| `data/t16/` | heights at 16 px/deg, 8 x 4 PNG tiles, value + 32768 in R (high byte) and G (low byte), metres |
| `data/t64/` | heights at 64 px/deg as residuals over t16 (zigzag-coded), 24 x 12 tiles (only where the source is that fine) |
| `data/c64/` | colour at 64 px/deg, 24 x 12 JPEG tiles, left edge 180° W |
| `data/c256/` | colour at 256 px/deg around the landing sites (only where the source is finer than 100 px/deg) |
| `textures/` | 8k and 2k global maps |
| `data/sites.json` | radius, height range, mean brightness, sites |

## Sources (all public domain)

- **Mercury** — heights: USGS Astrogeology, *Mercury MESSENGER Global DEM 665m v2* (64 px/deg, metres above
  2,439.4 km). Colour: *Mercury MESSENGER MDIS Global Mosaic 250m* (2013). NASA / JHU APL / Carnegie Institution / USGS.
- **Venus** — heights: USGS Astrogeology, *Venus Magellan Global Topography 4641m* (radius = DN + 6,051 km).
  Surface shades: *Venus Magellan Global C3-MDIR Mosaic 2025m* (radar brightness). NASA / JPL / MIT / USGS.
  Gaps in Magellan's coverage (~2 % of the planet) are filled by a smooth blend of their edges, with no invented detail.
- **Earth** — heights: NOAA NCEI *ETOPO 2022* 60 arc-second ice-surface model (the sea surface is used as the ground
  over the oceans). Colour: NASA Earth Observatory *Blue Marble Next Generation*, December 2004, topography version.
  Night lights: NASA Earth Observatory *Black Marble 2016* (VIIRS, 3 km grey map), `earth/textures/8k_earth_night.jpg`.
