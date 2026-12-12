# Data Sources

Camera data is hardcoded in `script.js` as parallel arrays per source (IDs, latitudes, longitudes, and usually orientations). The image URL is built from the source's base URL plus the camera ID.

| Source | Arrays | Cameras | Camera list from | Image base URL | Last refreshed |
|---|---|---|---|---|---|
| DriveBC | `driveBC*` | 1073 | [DriveBC API: webcams](https://www.drivebc.ca/api/webcams/?) | `https://www.drivebc.ca/images/` | 2026-12-11 |
| City of Vancouver | `vancouver*` | 851 | [Vancouver Open Data: web-cam-url-links](https://opendata.vancouver.ca/explore/dataset/web-cam-url-links/) + each camera page | `https://trafficcams.vancouver.ca/cameraimages/` | 2026-12-11 |
| City of Richmond | `richmond*` | 602 | [City traffic cameras map](https://www.richmond.ca/services/transportation/trafficcameras/default.aspx) | `https://www.richmond.ca/trafficcam/` | 2026-12-11 |
| Township of Langley | `langley*` | 14 | [ArcGIS: TrafficCamerasTourPnts3](https://services5.arcgis.com/frpHL0Fv8koQRVWY/arcgis/rest/services/TrafficCamerasTourPnts3/FeatureServer?f=json) | `https://tolwestus2filestore.blob.core.windows.net/$web/traffic/` | 2026-12-11 |
| City of Chilliwack | `chilliwack*` | 26 | [City camera page](https://www.chilliwack.com/main/page.cfm?id=1528) / `https://api.chilliwack.com/v1/cameras/public`; coordinates placed by hand | `https://api.chilliwack.com/v1/cameras/public/` | 2026-12-11 |
| City of Surrey | `surrey*` | 601 | [Surrey Open Data: Traffic Cameras (ArcGIS FeatureServer)](https://services5.arcgis.com/YRpe0VKTJytZSSIB/arcgis/rest/services/Traffic%20Cameras/FeatureServer/0/query?where=1%3D1&outFields=*&outSR=4326&f=geojson) | `https://stcameleonprod.blob.core.windows.net/prodcameleon-blob/` | 2026-12-11 |
| City of Toronto | `toronto*` | 1497 | [City of Toronto open data: Traffic Camera List (GeoJSON, EPSG:4326)](https://ckan0.cf.opendata.inter.prod-toronto.ca/api/3/action/package_show?id=traffic-cameras) | `https://opendata.toronto.ca/transportation/tmc/rescucameraimages/` | 2026-12-11 |
| York Region, ON | `York*` | 394 | [York Open Data: Traffic MapServer layer 0](https://ww8.yorkmaps.ca/arcgis/rest/services/OpenData/Traffic/MapServer/0/query?f=json&where=1%3D1&returnGeometry=true&outFields=*&outSR=4326) | `https://ww5.yorkmaps.ca/webtrafficimages/loc` | 2026-12-11 |
| City of Ottawa | `Ottawa*` | 403 | `https://traffic.ottawa.ca/map/service/camera` (CITY-owned only) | `https://traffic.ottawa.ca/camera?id=` | 2026-12-11 |
| City of Calgary | `Calgary*` | 220 | [Calgary Open Data: Traffic Cameras (k7p9-kppz)](https://data.calgary.ca/resource/k7p9-kppz.json?$limit=5000) + unlisted live cameras | `https://trafficcam.calgary.ca/` | 2026-12-11 |
| Alberta 511 | `ABProvincial*` | 409 | `https://511.alberta.ca/map/mapIcons/Cameras` + `/tooltip/Cameras/<site>`, minus City of Calgary copies | `https://511.alberta.ca/map/Cctv/` | 2026-12-11 |
| Ontario 511 | `ONProvincial*` | 1718 | `https://511on.ca/List/GetData/Cameras` (paged, 100 per page) | `https://511on.ca/map/Cctv/` | 2026-12-11 |
| Québec 511 | `QuebecProvincial*` | 693 | [Québec 511 open data: Camera (GeoJSON, WFS `ms:infos_cameras`)](https://ws.mapserver.transports.gouv.qc.ca/swtq?service=wfs&version=2.0.0&request=getfeature&typename=ms:infos_cameras&outfile=Camera&srsname=EPSG:4326&outputformat=geojson) | `https://www.quebec511.info/Images/Cameras/` | 2026-12-11 |
| Manitoba 511 | `MBProvincial*` | 47 | `https://www.manitoba511.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://www.manitoba511.ca/map/Cctv/` | 2026-12-11 |
| Saskatchewan Highway Hotline | `SKProvincial*` | 62 | `https://hotline.gov.sk.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://hotline.gov.sk.ca/map/Cctv/` | 2026-12-11 |
| New Brunswick 511 | `NBProvincial*` | 66 | `https://511.gnb.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://511.gnb.ca/map/Cctv/` | 2026-12-11 |
| Nova Scotia 511 | `NSProvincial*` | 57 | `https://511.novascotia.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://511.novascotia.ca/map/Cctv/` | 2026-12-11 |
| Newfoundland 511 | `NLProvincial*` | 48 | `https://511nl.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://511nl.ca/map/Cctv/` | 2026-12-11 |
| PEI 511 | `PEIProvincial*` | 8 | `https://511.gov.pe.ca/List/GetData/Cameras` (cross-check: `/map/mapIcons/Cameras`) | `https://511.gov.pe.ca/map/Cctv/` | 2026-12-11 |

`?` means the original camera list source isn't recorded yet. Fill it in when the source is next refreshed.

Cameras that are listed but temporarily offline still serve a placeholder image ("not available" / "out-of-service"). They are kept. Cameras missing from the source list are dropped.

## Refresh notes

### DriveBC
- `https://www.drivebc.ca/api/webcams/?` returns a JSON list. Each webcam has `id` (the camera ID; image at `https://www.drivebc.ca/images/<id>.jpg`), `orientation` (N/E/S/W and diagonals), `location.coordinates` as [lon, lat], and `links.replayTheDay`.
- Every listed webcam is included, even when `is_on` is false.
- The arrays are ordered IDs, **Longitudes**, Latitudes, Orientations, unlike the other sources.
- `drivebc.ca` redirects to `www.drivebc.ca`, so the base URL uses `www` directly.

### City of Vancouver
- Locations: `https://opendata.vancouver.ca/api/explore/v2.1/catalog/datasets/web-cam-url-links/exports/json` (one record per intersection, with coordinates and a `url` to its camera page).
- Each camera page lists one `<img src="cameraimages/<ID>.jpg">` per direction, under a label such as "North". The camera ID is `<ID>`, and the orientation comes from that label.
- `BurrardBridgeMidspanSouthSouth` is live but not linked from any page, so it is added by hand under Burrard St Bridge.
- The open data is not always current. Cross-check it against the page links on `https://trafficcams.vancouver.ca/` (the index).
- 41st & Boulevards: the city split "Boulevards and W 41st Av" (`boulevards41.htm`) into `westBoulevard41.htm` (WBlvd41North/West/South) and `eastBoulevard41.htm` (EBlvd41North/East/South). On 2026-12-11 the open data lists both new pages (West 49.234576, -123.155562; East 49.234568, -123.15501) and no longer lists the old one. The script keeps the coordinates placed by hand on 2026-11-04, which came from OpenStreetMap: West Blvd 49.234676, -123.155715 (moved about 15 m NW of the OSM intersection so the pin is not hidden under map features); East Blvd 49.234573, -123.154945.
- A camera showing the placeholder (24,621 bytes) can just be offline. It is stale only if its Last-Modified date stops advancing.

### City of Richmond
- Source: `https://www.richmond.ca/services/transportation/trafficcameras/default.aspx`, an ASP.NET page with a Leaflet map. The page HTML has one `L.marker([lat, lon], …)` per intersection, each linking to `IntersectionDetails.aspx?id=<n>`.
- Each intersection page lists its cameras as `<img id="main_rptCameras_Image1_<i>" src="https://www.richmond.ca/trafficcam/<ID>.jpg" alt="… Eastbound">`. Every camera takes its intersection's coordinates.
- Orientation is the opposite of the travel direction: from the ID suffix when it has one (`_eb` → W, `_wb` → E, `_nb` → S, `_sb` → N), otherwise from the direction word in the `alt` text ("Eastbound" → W, "Northeast" → SW, and so on). A camera with neither stays blank.
- Camera IDs look like `vdd_<street>_<cross>_<dir>`, served from `https://www.richmond.ca/trafficcam/<ID>.jpg`.
- Not refreshed on 2026-10-28. Refreshed 2026-12-11 with the steps above, which reproduced every camera kept from the 2026-10-08 data.

### Township of Langley
- Query: `.../TrafficCamerasTourPnts3/FeatureServer/0/query?where=1%3D1&outFields=*&outSR=4326&f=json`
- Camera ID is `cameraHyperlink` without `.jpg`. Coordinates come from `lat`/`long`. Orientation comes from the "(Looking North)" text in `name`.

### City of Chilliwack
- `https://api.chilliwack.com/v1/cameras/public` lists every camera (`cameraID`, `name`, `group`), but without coordinates.
- Excluded: MoTI cameras (provincial, already covered by DriveBC) and the Landfill group.
- Coordinates and orientations are placed by hand.

### City of Surrey
- `data.surrey.ca` now redirects to `opendata-surrey.hub.arcgis.com`. The Traffic Cameras dataset is the ArcGIS feature layer linked in the table (708 features on 2026-12-11).
- Only features whose `IMAGE` is on `stcameleonprod.blob.core.windows.net` are used. The layer also has DriveBC and `cosmos.surrey.ca` images, and some images appear on two features (the first is used).
- Each feature's `IMAGE` is `.../prodcameleon-blob/<NVR>/<file>.jpg`. `<NVR>` goes in `surreyCameraIDs` and `<file>` in `surreySecondaryCameraIDs`.
- Drop features with no `IMAGE` or whose image returns 404. The data has some case typos (`enc_83A_140_*` is live as `enc_83a_140_*`).
- `TMCNVR10/enc_96_120_pano` was missing from the data on 2026-10-28. It is listed on 2026-12-11 and takes its coordinates from the data.
- Dropped 2026-12-11: `TMCNVR07/enc_70_kgbv_cam1` (listed, image returns 404).

### City of Toronto
- Each location gives `IMAGEURL` (`CameraImages/loc<id>.jpg`, the live view, blank orientation) plus up to four `REFURLn`/`DIRECTIONn` pairs (`ComparisonImages/loc<id><n|e|s|w>.jpg`, static reference views).

### City of Calgary
- Rows: `https://data.calgary.ca/resource/k7p9-kppz.json?$limit=5000` (`/api/views/k7p9-kppz.json` is only metadata). `camera_url.url` is `https://trafficcam.calgary.ca/loc<N>.jpg`, and coordinates are in `point`.
- The open data is incomplete. Probe the `loc<N>` numbers it skips, plus a few above its highest number. Live ones have the intersection burned into the frame, and Alberta 511 often has the same intersection with coordinates.
- 2026-10-28: added by hand `loc128`, `loc171`, `loc180` (coordinates from Alberta 511), and `loc210` (96 Ave/Airport Tr & 60 St NE), `loc223` (50 Ave & Macleod Tr S) (coordinates placed by hand). Dropped as stale (old frames, unlisted): `loc19`, `loc20`, `loc109`, `loc159`, `loc169`.
- 2026-12-11: the open data now lists `loc19`, `loc20`, `loc128`, `loc171`, `loc180`, `loc210`, `loc223` and the new `loc224`, `loc225`, so all of them use its coordinates. It no longer lists `loc94`, `loc102`, `loc115`, `loc187`, `loc193`. `loc94` and `loc102` are live and kept by hand with their previous coordinates. `loc115`, `loc187`, `loc193` were dropped as stale (frames from 2026-11-28, 2026-12-07, 2026-12-05). Still stale and unlisted: `loc109`, `loc159`, `loc169`. `loc226` to `loc245` return 404.

### City of Ottawa
- `https://traffic.ottawa.ca/map/service/camera` returns `cameras[]` with `id` (used in `camera?id=`), coordinates and `cameraOwner`.
- Only `CITY` cameras are included. `MTO` cameras are provincial highway cameras already covered by Ontario 511.

### York Region
- Query the layer with `outSR=4326` and take coordinates from `geometry`. The `LATITUDE`/`LONGITUDE` attributes are projected and sometimes swapped.
- Camera ID is `FACILITYID`, which matches `photo` (`.../webtrafficimages/loc<ID>.jpg`).

### Alberta 511
- `/map/mapIcons/Cameras` gives camera sites (`itemId`, location). Each site's `/tooltip/Cameras/<itemId>?lang=en` lists its views as `data-lazy="/map/Cctv/<id>"`, each under a `dirDescHeader`.
- Orientation: "X side of HWY" → the opposite direction (the way the camera faces); "NB/SB/EB/WB, …" → facing oncoming traffic; anything else uses the header text as-is.
- On 2026-12-11 the headers gave 81 views already in the script a different label than they had in the 2026-10-28 data. Most are at multi-view sites where every view had the same label (such as `S`, `S`, `S`) and the headers now differ per view ("South", "West", "East"). The new header text is used.
- The tooltip endpoint rate-limits (HTTP 429). Fetch slowly.
- The 511.alberta.ca `/api/v2/get/cameras` API needs a key. `List/GetData/Cameras` returns HTTP 500 on this deployment.
- **Remove City of Calgary copies.** Alberta 511 republishes many City of Calgary cameras, serving the city's exact image file (840×630, red "Calgary" logo). To find them, download every City of Calgary camera, then every Alberta 511 view, then the city cameras again. Drop each Alberta view that is byte-identical (same MD5) to a city frame from either pass, and ignore hashes shared by several cameras within one source (offline placeholders).
  - Neither the ArcGIS `Source` field nor location works: city copies are also tagged `USER`/`Alberta511`, and provincial cameras can sit at the same interchange as a city camera (e.g. view 97 vs `loc188`).
  - On 2026-10-28 this removed 190 views (582 → 392), including view 423, which Alberta 511 places at Glenmore Tr / 14 St SW but which shows `loc25` (Stoney Tr / 88 St SE).
  - Kept on 2026-10-28: views 416, 418, 635, 645 copy the stale city cameras `loc19`, `loc20`, `loc159`, `loc169`, which weren't in the Calgary layer, so they weren't duplicate pins.
  - On 2026-12-11 this removed 189 views (598 → 409). Views 416 and 418 are now removed, because `loc19` and `loc20` are back in the Calgary layer. Views 576 and 658 are now kept: they copy `loc193` and `loc187`, which were dropped from the Calgary layer as stale. Views 635 and 645 are still kept.

### Ontario 511
- `List/GetData/Cameras?query=<json>&lang=en-US` caps `length` at 100. Page through with `start` until reaching `recordsTotal`.
- Each site has `images[]` (`id` → `/map/Cctv/<id>`, `description` "Looking North" etc.) and coordinates in `latLng.geography.wellKnownText`.
- On 2026-12-11 the descriptions of 392 multi-view sites no longer matched the 2026-10-28 data (on the sites looked at, the labels were shifted by one view within the site). On 7 of 8 sites checked by eye, the "Looking Down" view was the one labelled `DOWN` in the 2026-10-28 data, not the one the site labels now. Views already in the script kept their 2026-10-28 orientation; only views new on 2026-12-11 use the current description. Check a few sites by eye before trusting the descriptions again.

### Manitoba 511 / Saskatchewan Highway Hotline / New Brunswick 511 / Nova Scotia 511 / Newfoundland 511 / PEI 511
- Same platform and `List/GetData/Cameras` endpoint as Ontario 511. One image per site in most cases. View descriptions carry no direction (blank or "N/A"), so these sources have no orientation array.
- Saskatchewan IDs are now the numeric image IDs (`/map/Cctv/<id>`). The old `<sourceId>--<n>` IDs still resolve, but the platform no longer publishes them.

### Québec 511
- `NumeroCamera` is the still-image ID; its first letter picks the folder (G Gatineau, Q Québec, T TroisRivieres, M Montreal). `IDEcamera` is the replay/video ID.
- Orientation comes from "(northward)" etc. in `DescriptionLocalisationEn` (also "(northbound)" etc., and the typo "(nortward)"). Other wording, such as "(Henri-IV, southward)" or "(direction est)", is left blank.
- quebec511.info is behind Cloudflare, which blocks scripted requests. Check images in a browser.

## Known issues
- **Calgary / Alberta 511 overlap:** 188 of the 217 Calgary cameras (before loc210/loc223 were added) have an Alberta 511 camera within 150 m, because Alberta 511 republishes City of Calgary cameras. Resolved (2026-10-28): Alberta 511 views that are byte-identical copies of a City of Calgary camera were removed, keeping the Calgary pin (see the Alberta 511 refresh notes). Only 6 Calgary cameras still have an Alberta 511 camera within 150 m, and those are different (provincial) cameras. (Before the 2026-10-28 refresh, the Calgary arrays also didn't line up: 192 IDs but only 100 coordinates, so 92 cameras never loaded.)
