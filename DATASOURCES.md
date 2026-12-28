# Data Sources

Camera data is hardcoded in `script.js` as parallel arrays per source (IDs, latitudes, longitudes, and usually orientations). The image URL is built from the source's base URL plus the camera ID.

| Source | Arrays | Cameras | Camera list from | Image base URL | Last refreshed |
|---|---|---|---|---|---|
| DriveBC | `driveBC*` | 1072 | [DriveBC API: webcams](https://www.drivebc.ca/api/webcams/?) | `https://www.drivebc.ca/images/` | 2026-12-27 |
| City of Vancouver | `vancouver*` | 851 | [Vancouver Open Data: web-cam-url-links](https://opendata.vancouver.ca/explore/dataset/web-cam-url-links/) + each camera page | `https://trafficcams.vancouver.ca/cameraimages/` | 2026-12-27 |
| City of Richmond | `richmond*` | 602 | [City traffic cameras map](https://www.richmond.ca/services/transportation/trafficcameras/default.aspx) | `https://www.richmond.ca/trafficcam/` | 2026-12-27 |
| Township of Langley | `langley*` | 14 | [ArcGIS: TrafficCamerasTourPnts3](https://services5.arcgis.com/frpHL0Fv8koQRVWY/arcgis/rest/services/TrafficCamerasTourPnts3/FeatureServer?f=json) | `https://tolwestus2filestore.blob.core.windows.net/$web/traffic/` | 2026-12-27 |
| City of Chilliwack | `chilliwack*` | 26 | [City camera page](https://www.chilliwack.com/main/page.cfm?id=1528) / `https://api.chilliwack.com/v1/cameras/public`; coordinates placed by hand | `https://api.chilliwack.com/v1/cameras/public/` | 2026-12-27 |
| City of Surrey | `surrey*` | 602 | [Surrey Open Data: Traffic Cameras (ArcGIS FeatureServer)](https://services5.arcgis.com/YRpe0VKTJytZSSIB/arcgis/rest/services/Traffic%20Cameras/FeatureServer/0/query?where=1%3D1&outFields=*&outSR=4326&f=geojson) | `https://stcameleonprod.blob.core.windows.net/prodcameleon-blob/` | 2026-12-27 |
| City of Toronto | `toronto*` | 1497 | [City of Toronto open data: Traffic Camera List (GeoJSON, EPSG:4326)](https://ckan0.cf.opendata.inter.prod-toronto.ca/api/3/action/package_show?id=traffic-cameras) | `https://opendata.toronto.ca/transportation/tmc/rescucameraimages/` | 2026-12-27 |
| York Region, ON | `York*` | 394 | [York Open Data: Traffic MapServer layer 0](https://ww8.yorkmaps.ca/arcgis/rest/services/OpenData/Traffic/MapServer/0/query?f=json&where=1%3D1&returnGeometry=true&outFields=*&outSR=4326) | `https://ww5.yorkmaps.ca/webtrafficimages/loc` | 2026-12-27 |
| City of Ottawa | `Ottawa*` | 403 | `https://traffic.ottawa.ca/map/service/camera` (CITY-owned only) | `https://traffic.ottawa.ca/camera?id=` | 2026-12-27 |
| City of Calgary | `Calgary*` | 220 | [Calgary Open Data: Traffic Cameras (k7p9-kppz)](https://data.calgary.ca/resource/k7p9-kppz.json?$limit=5000) + unlisted live cameras | `https://trafficcam.calgary.ca/` | 2026-12-27 |
| Alberta 511 | `ABProvincial*` | 409 | `https://511.alberta.ca/map/mapIcons/Cameras` + `/tooltip/Cameras/<site>`, minus City of Calgary copies | `https://511.alberta.ca/map/Cctv/` | 2026-12-27 |
| Ontario 511 | `ONProvincial*` | 1721 | `https://511on.ca/List/GetData/Cameras` (paged, 100 per page) | `https://511on.ca/map/Cctv/` | 2026-12-27 |
| Québec 511 | `QuebecProvincial*` | 695 | [Québec 511 open data: Camera (GeoJSON, WFS `ms:infos_cameras`)](https://ws.mapserver.transports.gouv.qc.ca/swtq?service=wfs&version=2.0.0&request=getfeature&typename=ms:infos_cameras&outfile=Camera&srsname=EPSG:4326&outputformat=geojson) | `https://www.quebec511.info/Images/Cameras/` | 2026-12-27 |
| Manitoba 511 | `MBProvincial*` | 47 | `https://www.manitoba511.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://www.manitoba511.ca/map/Cctv/` | 2026-12-27 |
| Saskatchewan Highway Hotline | `SKProvincial*` | 64 | `https://hotline.gov.sk.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://hotline.gov.sk.ca/map/Cctv/` | 2026-12-27 |
| New Brunswick 511 | `NBProvincial*` | 67 | `https://511.gnb.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://511.gnb.ca/map/Cctv/` | 2026-12-27 |
| Nova Scotia 511 | `NSProvincial*` | 57 | `https://511.novascotia.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://511.novascotia.ca/map/Cctv/` | 2026-12-27 |
| Newfoundland 511 | `NLProvincial*` | 48 | `https://511nl.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://511nl.ca/map/Cctv/` | 2026-12-27 |
| PEI 511 | `PEIProvincial*` | 8 | `https://511.gov.pe.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://511.gov.pe.ca/map/Cctv/` | 2026-12-27 |

`?` means the original camera list source isn't recorded yet. Fill it in when the source is next refreshed.

Cameras that are listed but temporarily offline still serve a placeholder image ("not available" / "out-of-service"). They are kept. Cameras missing from the source list are dropped.

A refresh done on 2026-12-12 was not released. It was redone from the 2026-12-11 data on 2026-12-13. What the 2026-12-12 refresh found is kept in the notes below under that date.

The 2026-12-14 refresh (local date; 2026-12-15 UTC) changed Surrey, Saskatchewan and New Brunswick. Alberta 511 could not be fetched and keeps its 2026-12-13 data.

The 2026-12-20 refresh (local date; 2026-12-21 UTC) changed Ontario 511, Saskatchewan and one Québec 511 orientation. Alberta 511 was fetched (sites and tooltips) but not refreshed, because the image pass and the City of Calgary copy check were not run; it keeps its 2026-12-13 data.

The 2026-12-27 refresh (local date; 2026-12-28 UTC) changed DriveBC only. Alberta 511 was refreshed in full (sites, tooltips, image pass and City of Calgary copy check) and did not change.

## Refresh notes

### DriveBC
- `https://www.drivebc.ca/api/webcams/?` returns a JSON list. Each webcam has `id` (the camera ID; image at `https://www.drivebc.ca/images/<id>.jpg`), `orientation` (N/E/S/W and diagonals), `location.coordinates` as [lon, lat], and `links.replayTheDay`.
- Every listed webcam is included, even when `is_on` is false.
- The arrays are ordered IDs, **Longitudes**, Latitudes, Orientations, unlike the other sources.
- `drivebc.ca` redirects to `www.drivebc.ca`, so the base URL uses `www` directly.
- 2026-12-27: 1072 webcams. `258` (49.207354, -122.859486) is no longer listed and was dropped; `/api/webcams/258/` returns an empty record (no location, `should_appear` false). `1186` (Skidegate ferry line-up) now has orientation `NW` (caption: "looking northwest"); it was `S` and is now `NW`.

### City of Vancouver
- Locations: `https://opendata.vancouver.ca/api/explore/v2.1/catalog/datasets/web-cam-url-links/exports/json` (one record per intersection, with coordinates and a `url` to its camera page).
- Each camera page lists one `<img src="cameraimages/<ID>.jpg">` per direction, under a label such as "North". The camera ID is `<ID>`, and the orientation comes from that label.
- `BurrardBridgeMidspanSouthSouth` is live but not linked from any page, so it is added by hand under Burrard St Bridge.
- The open data is not always current. Cross-check it against the page links on `https://trafficcams.vancouver.ca/` (the index).
- 41st & Boulevards: the city split "Boulevards and W 41st Av" (`boulevards41.htm`) into `westBoulevard41.htm` (WBlvd41North/West/South) and `eastBoulevard41.htm` (EBlvd41North/East/South). On 2026-12-11 the open data lists both new pages (West 49.234576, -123.155562; East 49.234568, -123.15501) and no longer lists the old one. The script keeps the coordinates placed by hand on 2026-11-04, which came from OpenStreetMap: West Blvd 49.234676, -123.155715 (moved about 15 m NW of the OSM intersection so the pin is not hidden under map features); East Blvd 49.234573, -123.154945.
- A camera showing the placeholder (24,621 bytes) can just be offline. It is stale only if its Last-Modified date stops advancing.
- On 2026-12-12 and 2026-12-13 the open data lists `granville33.htm` and `main41.htm`, which the index does not link. Both pages are live and their cameras are in the script. Five index links differ from the open data only in letter case (for example `eastBoulevard41.htm` / `eastboulevard41.htm`); both spellings load.
- On 2026-12-13 the open data export returned its records in a different order from the script's page order (221 pages, 850 cameras). The script's order is kept.
- 2026-12-14: 221 pages, 850 cameras plus `BurrardBridgeMidspanSouthSouth`, unchanged. The index still does not link `granville33.htm` and `main41.htm`.
- 2026-12-20: 221 pages, 850 cameras plus `BurrardBridgeMidspanSouthSouth`, the same IDs and orientations. The index still does not link `granville33.htm` and `main41.htm`.
- 2026-12-27: the open data is unchanged (221 pages, 850 cameras plus `BurrardBridgeMidspanSouthSouth`, the same IDs and orientations). The index now also links `cambie45.htm` (Cambie St and W 45th Ave: `Cambie45North`, `Cambie45East`, `Cambie45South`, `Cambie45West`) and `cambiembs.htm` (Cambie St Midblock South of W 41st Ave: `CambieMBSNorth`, `CambieMBSEast`, `CambieMBSSouth`, `CambieMBSWest`), which the open data does not list. All eight images loaded (JPEG). Not added: the source gives no coordinates for them. Not decided. The index still does not link `granville33.htm` and `main41.htm`.
- The orientation comes from the label above each image (`<strong>`). On 2026-12-27 the `alt` text of `TerminalEast_Main` (`mainterminal.htm`) and of `ArbutusLahbSouth`/`ArbutusLahbWest` (`arbutuslahb.htm`) does not match the label or the file name; the labels match the script.

### City of Richmond
- Source: `https://www.richmond.ca/services/transportation/trafficcameras/default.aspx`, an ASP.NET page with a Leaflet map. The page HTML has one `L.marker([lat, lon], …)` per intersection, each linking to `IntersectionDetails.aspx?id=<n>`.
- Each intersection page lists its cameras as `<img id="main_rptCameras_Image1_<i>" src="https://www.richmond.ca/trafficcam/<ID>.jpg" alt="… Eastbound">`. Every camera takes its intersection's coordinates.
- Orientation is the opposite of the travel direction: from the ID suffix when it has one (`_eb` → W, `_wb` → E, `_nb` → S, `_sb` → N), otherwise from the direction word in the `alt` text ("Eastbound" → W, "Northeast" → SW, and so on). A camera with neither stays blank.
- Camera IDs look like `vdd_<street>_<cross>_<dir>`, served from `https://www.richmond.ca/trafficcam/<ID>.jpg`.
- Not refreshed on 2026-10-28. Refreshed 2026-12-11 with the steps above, which reproduced every camera kept from the 2026-10-08 data. On 2026-12-12 and 2026-12-13 the same steps gave 162 intersections and 602 cameras, unchanged. Same on 2026-12-20.
- To reproduce the script's orientations, the ID suffix match has to ignore case (`VDD_Minoru_Westminster_EB`) and allow a digit after it (`vdd_cook_8100_sb2` → N). 42 IDs contain a dot (`vdd_no._3_…`, `vdd_st._albans_…`).
- 2026-12-27: 162 intersections, 602 cameras, unchanged.

### Township of Langley
- Query: `.../TrafficCamerasTourPnts3/FeatureServer/0/query?where=1%3D1&outFields=*&outSR=4326&f=json`
- Camera ID is `cameraHyperlink` without `.jpg`. Coordinates come from `lat`/`long`. Orientation comes from the "(Looking North)" text in `name`.
- The script stores the coordinates rounded to 6 decimals; the source gives 7 to 8. On 2026-12-12 and 2026-12-13 every source value rounded to the stored one.
- 2026-12-27: 14 cameras, unchanged.

### City of Chilliwack
- `https://api.chilliwack.com/v1/cameras/public` lists every camera (`cameraID`, `name`, `group`), but without coordinates.
- Excluded: MoTI cameras (provincial, already covered by DriveBC) and the Landfill group. On 2026-12-13 the list had 46 cameras: 14 MoTI, 6 Landfill and the 26 in the script.
- Coordinates and orientations are placed by hand.
- 2026-12-27: 46 cameras listed; the same 26 are used. Unchanged.

### City of Surrey
- `data.surrey.ca` now redirects to `opendata-surrey.hub.arcgis.com`. The Traffic Cameras dataset is the ArcGIS feature layer linked in the table (708 features on 2026-12-11).
- Only features whose `IMAGE` is on `stcameleonprod.blob.core.windows.net` are used. The layer also has DriveBC and `cosmos.surrey.ca` images, and some images appear on two features (the first is used).
- Each feature's `IMAGE` is `.../prodcameleon-blob/<NVR>/<file>.jpg`. `<NVR>` goes in `surreyCameraIDs` and `<file>` in `surreySecondaryCameraIDs`.
- Drop features with no `IMAGE` or whose image returns 404. The data has some case typos (`enc_83A_140_*` is live as `enc_83a_140_*`).
- `TMCNVR10/enc_96_120_pano` was missing from the data on 2026-10-28. It is listed on 2026-12-11 and takes its coordinates from the data.
- Dropped 2026-12-11: `TMCNVR07/enc_70_kgbv_cam1` (listed, image returns 404). Still listed and still 404 on 2026-12-13.
- 2026-12-12: OBJECTID 148 (88 Ave & 164 St) lists `TMCNVR03/enc_88_164_cam1.pano`, which returns 404 (so does `.pano.jpg`). `TMCNVR03/enc_88_164_pano.jpg` is live but not listed under that name. Left out (Jaxon, 2026-12-12). Same on 2026-12-13.
- 2026-12-12: OBJECTID 444 lists `TMCNVR09/enc_80 _120A_pano.jpg`, with a space. That address, `enc_80_120a_pano` and `enc_80_120A_pano` all return 404. Same on 2026-12-13.
- 2026-12-13: 708 features, 630 of them with a blob image (624 different images). 25 listed blob images return 404 as listed: the three above, the two `enc_83A_140_*` case typos, and 20 others that are not in the script. OBJECTID 68's `IMAGE` (`TMCNVR04/enc_88_150_pano.jpg`) has a line break and a space after it in the data; trimmed, it loads.
- 2026-12-14: `TMCNVR07/enc_70_kgbv_cam1` (OBJECTID 92, 70 Ave & King George Blvd) loads again (JPEG, Last-Modified the same minute) and was added back with the data's coordinates. 624 different blob images are listed; the other 22 that are not in the script still return 404 as listed, including OBJECTID 148 and 444.
- 2026-12-20: 708 features, 623 different blob images. All 602 script images load (no 404). The 21 listed blob images not in the script, and OBJECTID 148 (whose `IMAGE` has no `.jpg`), still return 404 as listed.
- 2026-12-27: 708 features, 624 different blob images (counting OBJECTID 148). All 602 script images load. The 22 listed blob images not in the script (including OBJECTID 148 and 444) and the two `enc_83A_140_*` case typos still return 404 as listed. 43 script images served the same 27 KB file; what it shows: not verified.

### City of Toronto
- Each location gives `IMAGEURL` (`CameraImages/loc<id>.jpg`, the live view, blank orientation) plus up to four `REFURLn`/`DIRECTIONn` pairs (`ComparisonImages/loc<id><n|e|s|w>.jpg`, static reference views).
- An unused reference slot has `REFURLn` and `DIRECTIONn` set to the string `"None"`, not left out.
- Order in the arrays: per location in file order, the live view first, then `REFURL1` to `REFURL4` in slot order. A reference view's ID is its file name without `loc` and `.jpg` (`8001n`). On 2026-12-13 this reproduced all 1497 cameras (336 locations).
- 2026-12-20: 1497 cameras, unchanged.
- 2026-12-27: 1497 cameras, unchanged.

### City of Calgary
- Rows: `https://data.calgary.ca/resource/k7p9-kppz.json?$limit=5000` (`/api/views/k7p9-kppz.json` is only metadata). `camera_url.url` is `https://trafficcam.calgary.ca/loc<N>.jpg`, and coordinates are in `point`.
- The open data is incomplete. Probe the `loc<N>` numbers it skips, plus a few above its highest number. Live ones have the intersection burned into the frame, and Alberta 511 often has the same intersection with coordinates.
- 2026-10-28: added by hand `loc128`, `loc171`, `loc180` (coordinates from Alberta 511), and `loc210` (96 Ave/Airport Tr & 60 St NE), `loc223` (50 Ave & Macleod Tr S) (coordinates placed by hand). Dropped as stale (old frames, unlisted): `loc19`, `loc20`, `loc109`, `loc159`, `loc169`.
- 2026-12-11: the open data now lists `loc19`, `loc20`, `loc128`, `loc171`, `loc180`, `loc210`, `loc223` and the new `loc224`, `loc225`, so all of them use its coordinates. It no longer lists `loc94`, `loc102`, `loc115`, `loc187`, `loc193`. `loc94` and `loc102` are live and kept by hand with their previous coordinates. `loc115`, `loc187`, `loc193` were dropped as stale (frames from 2026-11-28, 2026-12-07, 2026-12-05). Still stale and unlisted: `loc109`, `loc159`, `loc169`. `loc226` to `loc245` return 404.
- 2026-12-12: the open data lists `loc102` again (same coordinates). It no longer lists `loc153` (Country Hills Bv & Sarcee Tr NW) or `loc211` (Citadel Gt/Nose Hill Dr & Country Hills Bv NW). Their frames had stopped only hours before (at 2026-12-12 23:45 UTC and 2026-12-13 03:14 UTC, unchanged through 05:22 UTC). Both kept by hand with their previous coordinates (Jaxon, 2026-12-12). `loc94` is still unlisted and live, kept by hand. Still stale and unlisted: `loc109`, `loc115`, `loc159`, `loc169`, `loc187`, `loc193`. `loc226` to `loc250` return 404.
- 2026-12-13: the open data lists 217 cameras, all in the script with the same coordinates. `loc153` and `loc211` are still unlisted but live again (15 and 16 different frames in 41 downloads between 00:39 and 00:54 UTC on 2026-12-14). `loc94` is unlisted and live. All three are kept by hand with their previous coordinates. Still stale and unlisted: `loc109`, `loc115`, `loc159`, `loc169`, `loc187`, `loc193`. `loc226` to `loc260` return 404.
- 2026-12-14 (04:00 UTC on 2026-12-15): the open data lists 219 cameras, all in the script with the same coordinates. It lists `loc153` and `loc211` again (same coordinates). `loc94` is still unlisted, and its frame has stopped: four downloads from 04:01 to 04:05 UTC gave the same bytes, Last-Modified 2026-12-15 02:22:24 UTC. Kept by hand, not decided. `loc187` and `loc193` (dropped as stale on 2026-12-11, unlisted) are live again (four different frames in four downloads, Last-Modified 04:04 UTC). Not added, not decided. Still stale and unlisted: `loc109` (2026-11-03), `loc115` (2026-11-28), `loc159`, `loc169` (2026-06-30). `loc226` to `loc260` return 404.
- 2026-12-20 (03:17 UTC on 2026-12-21): the open data lists 220 cameras. It lists `loc94` again (same coordinates as in the script), and `loc187` and `loc193` (dropped as stale on 2026-12-11; live, Last-Modified 03:17 UTC). It no longer lists `loc202` or `loc215`, whose frames have stopped (Last-Modified 2026-12-14 17:56 UTC and 2026-12-18 20:08 UTC, one download each). Not decided, so the data was not changed: `loc202` and `loc215` are kept, `loc187` and `loc193` are not added. `loc94`'s frame had Last-Modified 2026-12-21 00:26 UTC (one download at 03:17 UTC).
- 2026-12-27 (03:14 UTC on 2026-12-28): the open data lists 216 cameras. It lists `loc215` again (same coordinates), and still lists `loc187` and `loc193` (live, 9 different frames in 9 downloads, not in the script). It no longer lists `loc45`, `loc68`, `loc83`, `loc136`, `loc202` or `loc206`, whose frames have stopped: one frame in 9 to 10 downloads between 03:30 and 03:53 UTC, Last-Modified 2026-12-21 23:05, 2026-12-21 23:05, 2026-12-21 23:04, 2026-12-25 12:44, 2026-12-14 17:56 and 2026-12-22 20:04 UTC. Not decided, so the data was not changed: the six are kept, `loc187` and `loc193` are not added. `loc94` and `loc128` are listed but gave one frame in those downloads (Last-Modified 2026-12-28 03:02 and 02:49 UTC). Still stale and unlisted: `loc109`, `loc115`, `loc159`, `loc169`. `loc226` to `loc262` return 404.
- Live frames update about once a minute.

### City of Ottawa
- `https://traffic.ottawa.ca/map/service/camera` returns `cameras[]` with `id` (used in `camera?id=`), coordinates and `cameraOwner`.
- Only `CITY` cameras are included. `MTO` cameras are provincial highway cameras already covered by Ontario 511.
- 2026-12-27: 403 CITY cameras, unchanged.

### York Region
- Query the layer with `outSR=4326` and take coordinates from `geometry`. The `LATITUDE`/`LONGITUDE` attributes are projected and sometimes swapped.
- Camera ID is `FACILITYID`, which matches `photo` (`.../webtrafficimages/loc<ID>.jpg`).
- On 2026-12-12 the image host `ww5.yorkmaps.ca` returned HTTP 503 for every request, including its root, on several checks over about an hour. The camera list was unchanged.
- On 2026-12-13 the image host still returned HTTP 503 (five requests at 00:30 and 00:36 UTC on 2026-12-14, including its root). The camera list was unchanged (394). Whether the images load in a browser: not verified.
- 2026-12-14: the camera list was unchanged (394). The image host was not checked.
- 2026-12-20: the camera list was unchanged (394). The image host was not checked.
- 2026-12-27: the camera list was unchanged (394). The image host was not checked.

### Alberta 511
- `/map/mapIcons/Cameras` gives camera sites (`itemId`, location). Each site's `/tooltip/Cameras/<itemId>?lang=en` lists its views as `data-lazy="/map/Cctv/<id>"`, each under a `dirDescHeader`.
- Orientation: "X side of HWY" → the opposite direction (the way the camera faces); "NB/SB/EB/WB, …" → facing oncoming traffic; anything else uses the header text as-is.
- On 2026-12-11 the headers gave 81 views already in the script a different label than they had in the 2026-10-28 data. Most are at multi-view sites where every view had the same label (such as `S`, `S`, `S`) and the headers now differ per view ("South", "West", "East"). The new header text is used.
- On 2026-12-13 the headers gave 303 views (at 116 sites) a different label than in the 2026-12-11 data, and 84 views at 27 sites had new coordinates (largest shift 402 m, views `182`–`184`). For 43 of the 84 the old value is the source's value rounded to fewer decimals (up to 31 m apart); the other 41 moved 16 to 402 m. The source's value is used for all of them. When the source changed these is unknown: 300 of the relabels and all 84 coordinates were already seen on 2026-12-12; the three after that are at site 106 (`665` "West", `664` "East", `265` "North (road)"). Most relabels are sites where every view had one label and the headers now differ per view, often with a "(road)" view; three are a different direction (`145` East → West, `350` West → Northwest, `795` West → Southwest). Not checked against the images (night frames). The Cochrane views `5`, `358`, `504` and `499` are gone; site 444 "Cochrane Tower" now lists `796`–`799`.
- On 2026-12-13 only site 28 (`32`, `33`, `34`, "North side of HWY") had a header that the rules above change; no header had the "NB/SB/EB/WB, …" form.
- The tooltip endpoint rate-limits (HTTP 429). Fetch slowly. On 2026-12-12, after the refresh, every request to the host was answered with HTTP 403 for a time. On 2026-12-13, one request at a time with a pause, 349 tooltips and 598 images were fetched without a 429 or 403.
- The 511.alberta.ca `/api/v2/get/cameras` API needs a key. `List/GetData/Cameras` returns HTTP 500 on this deployment.
- **Remove City of Calgary copies.** Alberta 511 republishes many City of Calgary cameras, serving the city's exact image file (840×630, red "Calgary" logo). To find them, download every City of Calgary camera over and over, one pass after another (about a minute per pass), for the whole time it takes to download every Alberta 511 view. Drop each Alberta view that is byte-identical (same MD5) to a city frame from any pass, and ignore hashes shared by several cameras within one source (offline placeholders). A view in the city's 840×630 format that matches no pass can be checked by downloading its city camera and the view back to back a few times.
  - Why many passes: Calgary frames change about once a minute and Alberta 511 serves them up to a minute late (CloudFront `max-age=60`). On 2026-12-12 the earlier method (one city pass before and one after the Alberta pass) found only 14 copies. Ten passes during a second Alberta pass found 192, and a back-to-back check found `388` = `loc140`. As a cross-check, every copy was in the 840×630 format.
  - Neither the ArcGIS `Source` field nor location works: city copies are also tagged `USER`/`Alberta511`, and provincial cameras can sit at the same interchange as a city camera (e.g. view 97 vs `loc188`).
  - On 2026-10-28 this removed 190 views (582 → 392), including view 423, which Alberta 511 places at Glenmore Tr / 14 St SW but which shows `loc25` (Stoney Tr / 88 St SE).
  - Kept on 2026-10-28: views 416, 418, 635, 645 copy the stale city cameras `loc19`, `loc20`, `loc159`, `loc169`, which weren't in the Calgary layer, so they weren't duplicate pins.
  - On 2026-12-11 this removed 189 views (598 → 409). Views 416 and 418 are now removed, because `loc19` and `loc20` are back in the Calgary layer. Views 576 and 658 are now kept: they copy `loc193` and `loc187`, which were dropped from the Calgary layer as stale. Views 635 and 645 are still kept.
  - On 2026-12-12 this found 193 copies among 598 views. On 2026-12-13 (42 city passes during one Alberta pass) it found the same 193, each matching exactly one city camera and all in the 840×630 format, and removed 189 (598 → 409). Kept: `576`, `635`, `645`, `658`, which copy stale city cameras not in the Calgary arrays. Views `493` and `629` copy `loc94` and `loc153`, which are unlisted but kept in the Calgary arrays, so they are removed.
  - Views `638`, `639` and `640` all serve the live frame of `loc164` (11 Ave / 14 St SW). Because the hash is shared within Alberta 511, the placeholder rule keeps all three. So `640` duplicates the `loc164` pin, and `638` and `639` show `loc164`'s image at the positions of `loc162` and `loc163`. Same on 2026-12-13.
- On 2026-12-13 view `339` returned a 15 KB PNG instead of a JPEG. It is listed, so it is kept. What it shows: not verified.
- 2026-12-14 (03:55 UTC on 2026-12-15): `/map/mapIcons/Cameras` loaded (349 sites), then the first tooltip request (`/tooltip/Cameras/1`) was answered with HTTP 403. The run stopped on this host, so Alberta 511 was not refreshed: no tooltips, images or Calgary copy check. The data is the 2026-12-13 data.
- 2026-12-20 (03:21 to 03:36 UTC on 2026-12-21): `/map/mapIcons/Cameras` gave 376 sites and all 376 tooltips loaded, one at a time with a 2 s pause, without a 429 or 403. They list 625 views: the 409 in the script, with the same coordinates, and 216 others (the 2026-12-13 copies plus new views, not sorted out). 26 views at 26 sites have no `dirDescHeader` (none of them is in the script). The image pass and the City of Calgary copy check were not run in this session, so no view was added and the data is still the 2026-12-13 data.
- 2026-12-27 (03:18 to 04:12 UTC on 2026-12-28): 377 sites. All 377 tooltips (2 s apart) and every view's image (1.5 s apart) loaded, without a 429 or 403. 626 views: the 409 in the script, with the same coordinates and labels, and 217 others, all in the city's 840×630 format. Copy check: ten City of Calgary passes over `loc0` to `loc262` (0.5 s apart, about 2.3 minutes per pass) during the Alberta pass matched 89 of the 217. The other 128, and script view `658`, were downloaded three more times while a loop downloaded the 211 live city cameras (0.4 s apart); 127 matched one city camera each. The last two, `434` (`loc36`) and `808` (`loc200`), matched in a back-to-back check. All 217 copy a camera that is in the Calgary arrays, so none was added. Script views that copy city cameras not in the Calgary arrays are kept as before: `576` (`loc193`), `635` (`loc159`), `645` (`loc169`), `658` (`loc187`). `339` still returns a 15 KB PNG. The data did not change.

### Ontario 511
- `List/GetData/Cameras?query=<json>&lang=en-US` caps `length` at 100. Page through with `start` until reaching `recordsTotal`.
- Each site has `images[]` (`id` → `/map/Cctv/<id>`, `description` "Looking North" etc.) and coordinates in `latLng.geography.wellKnownText`.
- On 2026-12-11 the descriptions of 392 multi-view sites no longer matched the 2026-10-28 data (on the sites looked at, the labels were shifted by one view within the site). On 7 of 8 sites checked by eye, the "Looking Down" view was the one labelled `DOWN` in the 2026-10-28 data, not the one the site labels now. Views already in the script kept their 2026-10-28 orientation; only views new on 2026-12-11 use the current description. Check a few sites by eye before trusting the descriptions again.
- On 2026-12-12 (977 sites, 1718 views, unchanged), 7 more sites where the two disagree were checked by eye. On 6 the script's `DOWN` view was the real down view. The exception was site 1323 (Hwy 401 at Dorchester Rd): view 2659 is the down view and 2660 shows a ramp. Its four views were set to the site's labels (2659 `DOWN`, 2660 `E`, 2661 `W`, 2662 `N`; Jaxon, 2026-12-12). Only DOWN or not DOWN was checked by eye. The 100 views added on 2026-12-11 still had the same descriptions.
- On 2026-12-13 (977 sites, 1718 views, unchanged) the descriptions of site 1323 were still the ones above. 7 more sites where the site's "Looking Down" view is not the script's `DOWN` view were checked by eye (1, 8, 30, 140, 160, 1347, 1113). On 6 the script's `DOWN` view was the real down view. The exception is site 1113 (Highway 401 Eastbound at Union Road): the real down view is 2155, which the script labels `E` (its `DOWN` is 2156) and the site labels "Looking East" (its "Looking Down" is 2154). Left unchanged; not decided.
- 2026-12-14: 977 sites, 1718 views, the same IDs and coordinates. Descriptions were not compared. Site 1113 is still not decided and unchanged.
- 2026-12-20: 979 sites, 1721 views; `recordsTotal` and `/map/mapIcons/Cameras` both give 979 sites. The five Highway 401 Windsor views `2944`, `2945`, `2947`, `2950`, `2955` are no longer listed and were dropped. At the same five coordinates the list now has `3015` to `3019` (sites 1546 to 1550, no description), added with orientation blank. `2944` and `3015` served byte-identical images. New sites: 1551 (Highway 7/8 at Sideroad 111, `3020` "Looking West" → `W`) and 1552 (Highway 6 at Little Current Bridge (North), `3021` "Looking North" → `N`, `3022` "Looking South" → `S`). All eight new views served JPEGs. They were added at the end of the arrays with the source's coordinates. The descriptions of the new views were not checked by eye. Descriptions of other views were not compared. Site 1113 is still not decided and unchanged.
- 2026-12-27: 979 sites, 1721 views, the same IDs and coordinates; `recordsTotal` and `/map/mapIcons/Cameras` both give 979. Descriptions were not compared. Site 1113 is still not decided and unchanged.
- A query that works: `{"columns":[{"data":null,"name":""},{"name":"sortOrder","s":true},{"name":"roadway","s":true},{"data":3,"name":""}],"order":[{"column":1,"dir":"asc"},{"column":2,"dir":"asc"}],"start":0,"length":100,"search":{"value":""}}`. A `start` past the end returns the first page again, not an empty page.
- When a view has no description, the `description` field is left out.

### Manitoba 511 / Saskatchewan Highway Hotline / New Brunswick 511 / Nova Scotia 511 / Newfoundland 511 / PEI 511
- Same platform and `List/GetData/Cameras` endpoint as Ontario 511. One image per site in most cases. View descriptions carry no direction (blank or "N/A"), so these sources have no orientation array.
- Saskatchewan IDs are now the numeric image IDs (`/map/Cctv/<id>`). The old `<sourceId>--<n>` IDs still resolve, but the platform no longer publishes them.
- On 2026-12-12 a few descriptions are place names (Manitoba 16 "PTH 75", 52 "511"; Newfoundland 49 "Cache River", 51 "Ranger Lake"). One has a direction: Newfoundland 26 "Route 1 facing Eastbound".
- Saskatchewan `60` (54.40452334, -105.7883992) was no longer listed on 2026-12-12 and 2026-12-13 and was dropped. Its address still serves the "No live camera feed at this time" placeholder.
- The query in the Ontario 511 notes works on all six hosts. On 2026-12-13 every list fit in one page and its site count matched `/map/mapIcons/Cameras`.
- 2026-12-14: every list fit in one page and matched `/map/mapIcons/Cameras` (Manitoba 47, Saskatchewan 55, New Brunswick 58, Nova Scotia 57, Newfoundland 48, PEI 8 sites).
  - Saskatchewan: `60` (Hwy 2 @ Weyakwin, same coordinates) is listed again and was added back. `9` (Hwy 9 @ Bainbridge Hill) and `49` (Hwy 16 @ Dalmeny Access) are new. `37` is no longer listed and was dropped; its address returns a 15 KB PNG. The three added views served live JPEGs. The new views were added at the end of the arrays.
  - New Brunswick: `64` (site 55, Route 3 Thomaston Corner North, new) was added; it served a live JPEG.
  - Manitoba, Nova Scotia, Newfoundland, PEI: unchanged.
- 2026-12-20: every list fit in one page and matched `/map/mapIcons/Cameras` (Manitoba 47, Saskatchewan 56, New Brunswick 58, Nova Scotia 57, Newfoundland 48, PEI 8 sites).
  - Saskatchewan: `37` (site 33, Hwy 10 @ Melville, 50.947475, -102.77368) is listed again and was added back at the end of the arrays. It served a JPEG.
  - Manitoba, New Brunswick, Nova Scotia, Newfoundland, PEI: unchanged.
- 2026-12-27: every list fit in one page and matched `/map/mapIcons/Cameras` (Manitoba 47, Saskatchewan 56, New Brunswick 58, Nova Scotia 57, Newfoundland 48, PEI 8 sites). All six unchanged.

### Québec 511
- `NumeroCamera` is the still-image ID; its first letter picks the folder (G Gatineau, Q Québec, T TroisRivieres, M Montreal). `IDEcamera` is the replay/video ID.
- Orientation comes from "(northward)" etc. in `DescriptionLocalisationEn` (also "(northbound)" etc., and the typo "(nortward)"). Other wording, such as "(Henri-IV, southward)" or "(direction est)", is left blank.
- quebec511.info is behind Cloudflare, which blocks scripted requests. Check images in a browser.
- 2026-12-13 (first seen 2026-12-12): added `4142`/`Q16909` and `4141`/`Q16908` (Route 169 at route Saint-André, Métabetchouan-Lac-à-la-Croix). The source gives their coordinates with only 3 decimals (48.413, -71.878).
- 2026-12-14: 695 cameras, unchanged.
- 2026-12-20: 695 cameras, the same IDs and coordinates. `Q70262` (`4140`, Aut.70 at chemin Saint-Benoît, Saguenay) now reads "(eastward)", so its orientation was set from blank to `E`.
- 2026-12-27: 695 cameras, the same IDs, coordinates and orientations.

## Known issues
- **Calgary / Alberta 511 overlap:** 188 of the 217 Calgary cameras (before loc210/loc223 were added) have an Alberta 511 camera within 150 m, because Alberta 511 republishes City of Calgary cameras. Resolved (2026-10-28): Alberta 511 views that are byte-identical copies of a City of Calgary camera were removed, keeping the Calgary pin (see the Alberta 511 refresh notes). Only 6 Calgary cameras still have an Alberta 511 camera within 150 m, and those are different (provincial) cameras. (Before the 2026-10-28 refresh, the Calgary arrays also didn't line up: 192 IDs but only 100 coordinates, so 92 cameras never loaded.)
