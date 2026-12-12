# Novas e Antigas Anomalias do Sítio Urbano de São Paulo

Single-page interactive geospatial experience for the *Anomalias* series —
seven landscape-characters of the São Paulo metropolis, their stories and
geolocated field photos, over a high-resolution relief and two historical
map layers. Sibling of `../ilhasdepedra`; live at `ecotono.xyz/anomalias`.

1. A Colina de Rejeito de Santo Amaro (-23.694041, -46.688268)
2. O braço morto do Tietê (-23.505268, -46.779355)
3. A cratera de Colônia (-23.870810, -46.706796)
4. A floresta suspensa do Jaguaré (-23.545755, -46.734598)
5. Os cânions da Brasilândia (-23.451310, -46.707063)
6. O mar paulista (-23.706353, -46.667515)
7. O polígono das voçorocas (-23.563526, -46.385389)

## Layout

```
site/            the deployable static page (index.html + data/ + media/ + tiles/)
scripts/         build_data.py (site/data + site/media) · build_tiles.py (historical map tiles)
images/raw/      the field photos (EXIF GPS + heading are the source of truth)
maps/            georeferenced historical maps (GeoTIFF, not in git — 1.3 GB)
assets/          the talk's slides (pptx), transcript and abstract — source material only
geodata/         raw Overpass / FlatGeobuf downloads cached by build_data.py (not in git)
```

## The page

- **One map at a time** — a single selector: *relevo*, *satélite*, *osm*,
  *1895–1920*, *1930*. Whatever the chosen map doesn't cover shows a neutral
  grey ground (the `bg` layer). *relevo*: the Pedal Hidrográfico
  **Topografia colorida** (amora.pedalhidrografi.co), prebaked tiles
  `telhas.pedalhidrografi.co/rmsampa-v2/{z}/{x}/{y}.png`, z8–16, covering
  roughly lon −47.46…−45.70 / lat −24.21…−22.92 — the same Grande São Paulo
  topo-hydrographic map as in the presentation. *satélite*: Esri World
  Imagery. *osm*: OpenStreetMap standard tiles.
- **Historical maps** — `site/tiles/igc/` (IGC-SP sheets, 1895–1920,
  z7–14) and `site/tiles/sara1930/` (SARA Brasil 1930, z10–16), WebP XYZ
  tiles baked from `maps/` by `scripts/build_tiles.py` — the SARA mosaic's
  white no-data (its alpha band is opaque everywhere) is keyed out to
  transparent, and fully empty tiles are not written. They are maps in
  their own right in the selector (not overlays): where a sheet ends, the
  grey ground shows. The Morros e Águas lines stay on top, slightly dimmed.
- **Anomalias** — `site/data/anomalias.json`, hand-edited: id, number, name,
  short label, kind (`antiga` = Ab'Sáber 1957, `nova`), position, the fly-to
  zoom and the narrative text. Rendered as numbered markers with a label, a
  left-rail index, and a card with the story and that anomaly's photos.
- **Fotos** — markers built from `site/data/media.json`; FOV cones are drawn
  for photos with a compass heading (`GPSImgDirection`), aperture from the
  35 mm-equivalent focal length. Each photo is attached to the nearest
  anomaly within 3 km (`anom` field).
- **Morros e Águas** — the Pedal Hidrográfico map layer (see
  amora.pedalhidrografi.co), read from the same FlatGeobuf the amora app
  uses (`south-america-hidro.fgb`): OSM `waterway=*` lines and
  `natural=ridge` crests, clipped to the window into
  `site/data/hidro.geojson` (k = river|stream|canal|ditch|drain|ridge, t = 1
  when culverted) and `hidro-names.geojson` (named rivers/canals/ridges
  merged per name, for labels). Same style as amora: rivers green
  `#A6C045`, streams/canals ochre `#DDB84F` (dashed in culverts), ridges
  orange `#EF7A30`. Always drawn, on every basemap and over the historical
  sheets. Reservoirs (OSM water polygons), main roads and railways only show
  on the plain relief. The map deliberately carries **no municipality or
  bairro names** — only serras, planalto, represas and the OSM hill/ridge
  names; the human place context lives in the anomaly cards.
  **3D terrain** comes from the public Mapzen/AWS terrarium tiles (no
  baking needed), exaggeration 1.6.
  Every camera animation passes `freezeElevation:true`: MapLibre 5.6 sets
  its terrain elevation freeze on each ease but only releases it with that
  option, and a fly that starts before the destination's terrain tile has
  loaded would otherwise pin the camera centre at sea level (markers on a
  hillside then project off-screen). Keep it if you touch `fly()`.
- **Small screens** — below 720 px wide or 500 px tall the index is a row of
  numbers under the title and the map selector splits into two pills (maps,
  images). On a phone held upright the card rises from the bottom; lying down
  it stays at the side, narrower. Opening a card flies the place into the part
  of the map the card leaves visible (`framing()`), and everything at the edges
  keeps clear of the notch and the home bar (`env(safe-area-inset-*)`, with
  `viewport-fit=cover`).

Share links: `…/anomalias/#a/braco` opens an anomaly, `#m/<photo id>` a
photo.

## Updating content

### From the phone, in the field

The live page has a **+ imagem** button (next to *imagens* in the map selector). It asks
once for the Ecótono edit senha — the same one as `www.ecotono.xyz/login.html`, shared
because both are the same origin — and posts the untouched original to
`POST /api/anomalias/upload` on the edit server, which derives the web copy and thumb
and appends the entry to `media.json`. The marker appears immediately.

Position comes from the photo's own GPS EXIF. When there is none (a screenshot, or a
phone that strips it) the server says so and the form offers the current map centre,
optionally taking the map's bearing as the heading. The original is kept server-side
for that second step, so the photo is only uploaded once.

Uploaded originals land in `gs://ecotono-data/raw/anomalias/` as `up-<sha1>.jpeg` and
are **git-ignored** — this repo is public and they are full-resolution photos carrying
GPS EXIF. Bring them down (and everything else the upload wrote) with:

```
scripts/pull_uploads.sh          # ALWAYS before a deploy rsync
```

It refuses to run over uncommitted `media.json` edits, pulls the originals and the
bucket's `media.json`, then rebuilds the derived images. `build_data.py` itself aborts
if any entry has lost its source, so a rebuild can never quietly delete a published
photo.

### From the laptop

1. Drop new photos into `images/raw/` (keep GPS EXIF — beware exports that
   strip it; Apple Photos "export unmodified original" keeps it).
2. `python3 scripts/build_data.py media` (needs exiftool + Pillow). Photos
   get ids like `braco-20250506-2215` (anomaly + timestamp) and are copied to
   `site/media/` (≤1600 px, orientation baked in) with 256 px square thumbs
   in `site/media/t/`.
3. Fill `title` and `text` for each item in `site/data/media.json`; override
   `anom` if the nearest-anomaly guess is wrong. These fields survive
   rebuilds (keyed by the source filename).
4. Edit the stories in `site/data/anomalias.json` directly.

Never rename a file in `images/raw/`: the editorial fields (`title`, `text`, `anom`,
and a hand-placed `lat`/`lon`) are keyed by its stem, so a rename loses them — and for
a map-placed photo that means losing its position, which drops it entirely.

The cartography steps (`hidro roads water places`) only need re-running if
the display window or the label list in `scripts/build_data.py` change;
the first run downloads (Overpass for roads/rail, the Pedal Hidrográfico
FlatGeobufs for hidro/water) and caches into `geodata/`.

### Historical map tiles

```
python3 scripts/uniformize_sheets.py      # maps/*-uniform.tif; ~5 min
python3 scripts/build_tiles.py            # both; ~1 min, ~200 MB in site/tiles/
python3 scripts/build_tiles.py sara1930   # one of: igc, sara1930
```

Needs the GeoTIFFs in `maps/` (`folhas-rmsp.tif`, `sara1930.tif`), GDAL
with the WEBP driver, rasterio, SciPy. `uniformize_sheets.py` evens out the
per-sheet colour and brightness of the scans: SARA is cut along its
500 m sheet lattice (pitch/phase measured on the source, in `SETS`) plus
every strong straight colour edge found inside each cell band — sheets are
pasted with offsets of up to a third of a cell, and some differ only in hue
(pink vs cream paper) — the IGC patchwork is segmented by tone steps and
nodata gaps; each region's
paper (p90) is anchored exactly onto the mosaic-wide median paper, with a
bounded contrast gain that also pulls its ink (p3) towards the median ink
(an offset only for blank sheets; muddy dark scans instead get a bounded
contrast boost, since lifting alone left them illegible). The three
channel gains are bounded by one common factor so the ink keeps its hue,
and regions smaller than a sheet-scale area (urban texture splits) only get
mild gains, their percentiles being noisy. Regions with no bright paper at
all get their own correction on SARA (`dark: "offset"`, they are real sheet
cells) and inherit the surrounding sheet's correction on the IGC
(`dark: "inherit"`, they are hatched sub-areas or legend strips).
Parameters are feathered over a few pixels at region edges, and a final
highlight-clip pass scales down (in luminance only, so hue is untouched)
any patch whose local paper (1 km window, 90th percentile) is still
brighter than the target — pieces pasted with a
diagonal edge, for instance — leaving darker areas untouched. Output is
git-ignored but must be deployed with the rest of `site/`.

## Preview and deploy

```
python3 -m http.server 8822 -d site    # → http://localhost:8822
```

Production is the `www.ecotono.xyz` Cloud Run server, which serves the
`ecotono-data` GCS bucket's `site/` directory as web root, so the page lives
at `ecotono.xyz/anomalias`.

**Deploy = push to `main`.** A push to `main` that changes `site/` (or the workflow) runs
`.github/workflows/deploy.yml`, which syncs `site/` to
`gs://ecotono-data/site/anomalias` (by checksum; it deletes nothing). To run it by
hand: Actions → deploy → Run workflow. It holds no key: Google Cloud trusts runs of
this repo's `main` only (Workload Identity Federation), as a service account that can
write only `site/anomalias` in the bucket. That was set up once, in Cloud Shell, by
`scripts/setup_github_deploy.sh` in
[ecotonoxyz/ilhasdepedra](https://github.com/ecotonoxyz/ilhasdepedra), which does it
for both sites (safe to re-run).

The workflow leaves two things alone:

- **`data/media.json`**, which the page's uploads, edits and deletes write in the
  bucket: it never overwrites the bucket's copy (it only puts the repo's there when
  the bucket has none), so edits made here (titles, texts) don't go out by push.
- **`site/tiles/`**, which is not in git (~200 MB): the bucket keeps what it has.

Both go with the full deploy, by hand from a machine signed in to gcloud
(`site/tiles` included, ~200 MB the first time, incremental afterwards):

```
scripts/pull_uploads.sh          # first: fold in anything uploaded from the phone
gcloud storage rsync --recursive site gs://ecotono-data/site/anomalias
```

That rsync overwrites the bucket's `site/anomalias/data/media.json` with the local one,
so skipping the pull would erase photos uploaded since the last deploy while their
jpegs stay orphaned in the bucket. Uploads also read-modify-write that file, so leave
at least 20 minutes between a deploy and the next phone upload (the running instance
can serve a cached copy of an overwritten file for that long) and never upload while a
deploy is in flight.

New files are live on the next request; an *overwritten* file (say
`index.html`) can take from one to twenty minutes to show, while the
server's bucket mount refreshes its cache. (The server used to write
precompressed `*.gz` siblings; that build step is gone, so any `.gz` still
in the bucket is a leftover and can be deleted.) **Caveat:** `gcs-push.sh --mirror` in
the www.ecotono.xyz repo mirrors *its* `site/` over the bucket and would
delete `site/anomalias` — re-run the full deploy above after any `--mirror` push
(the workflow alone would bring the page back without its tiles).
