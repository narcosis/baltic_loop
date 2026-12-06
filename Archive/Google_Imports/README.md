# The Baltic Loop — Google project imports

These archived display imports were used to create the connected online projects. V11 embeds both downloads, so these files are retained for provenance and recovery rather than runtime use.

They are derived from the authoritative [full-trip KML](../../Baltic_loop_Full_Trip.kml) and V11’s existing day/ferry splits and marker classifications. The original KML is unchanged.

The user created both projects in their Google account and selected **anyone-with-the-link, view-only access**. V11 now links to:

- [The complete My Maps overview](https://www.google.com/maps/d/viewer?mid=1iZvSYizV3PPBA8GvlQD4_N2LY9e3C8k).
- [The shared Google Earth project](https://earth.google.com/earth/d/1pZKbKfIg5gNcBYBGxHRNibU8-Pgv5HMA?usp=sharing).

The instructions below explain how to recreate or update the projects.

## One complete Google My Maps overview

1. Unzip [Baltic_loop_MyMaps_Import.zip](Baltic_loop_MyMaps_Import.zip). Do not upload the ZIP directly.
2. Sign in to [Google My Maps](https://www.google.com/mymaps), create a new map and name it **The Baltic Loop**.
3. Import each numbered KML into a separate layer. Rename the layers as shown below.

| File | Layer | Contents |
| --- | --- | --- |
| 01_Riding_Days_0-4.kml | Riding · Days 0–4 | Five riding segments |
| 02_Riding_Days_5-8.kml | Riding · Days 5–8 | Four riding segments |
| 03_Riding_Days_9-12.kml | Riding · Days 9–12 | Four riding segments, including the easier Day 10 loop |
| 04_Stops_and_Accommodation.kml | Stops & accommodation | 40 original waypoints, including pickup, return and overnight references |
| 05_Parks_and_Ferries.kml | Parks & overnight ferries | Seven national-park markers, four ports and two crossing lines |

4. Keep all five layers visible. If Google applies one style to an entire layer, select **Individual styles** and check the day colours. Ferry lines should be blue. Google may not retain every KML styling attribute.
5. Check Days 0–12, both crossings, the seven parks and the distinct Berlin pickup/return locations against V11. Check the route at NOTERA between Days 11 and 12.
6. Enable anyone-with-the-link viewing. Do not enable public search/discovery unless separately desired. Copy the viewer/shared map URL and provide it for V11.

My Maps permits up to ten layers. These five layers display precomputed route lines and do not consume a directions layer’s waypoint allowance. Each uncompressed KML is below 1 MB and the documented 5 MB KML import limit. Actual account import, style retention and Google-side geometry preservation still need verification.

These are overview lines, not one continuous turn-by-turn navigation itinerary.

## Shared Google Earth project

1. Download [Baltic_loop_Google_Earth.kmz](Baltic_loop_Google_Earth.kmz).
2. Open [Google Earth](https://earth.google.com/web/) on your computer and sign in to the account that should own the project.
3. Create a cloud project using **New → Import file → Upload from device**, or the equivalent Import command in the current interface. Select the KMZ.
4. If asked how to add the data, choose **Map features**. The file has 66 features and 68,427 vertices including points, below Earth’s documented 10,000-feature / 250,000-vertex map-feature import thresholds.
5. Name the project **The Baltic Loop**. Check its daily riding, overnight ferry, seven-park and stop/accommodation folders. A north-facing whole-trip LookAt camera is supplied; if the importer resets it, set the opening view manually to show the full loop.
6. Check all days and ferry lines, then set sharing to **Anyone with the link → Viewer**. Confirm that the URL opens the cloud project, not only a local-file view.
7. Test the shared link in a second browser and on your phone. The selected setting is anyone-with-the-link, view-only access. Confirm that the link opens the route without requiring an account-specific access request.
8. Provide the shared Earth URL for V11.

Earth opens separately from the HTML. Satellite imagery and cloud sharing require internet. Earth Engine is a different analysis service and is not required. KML lines have no dashed-stroke setting; the two ferries use blue lines and explicit names. No external icon images are included.

## Validation and synchronization

- Authoritative source SHA-256: cf565224438f29dcc2eff9e2803875ad5f3f8ff500854827174112a9bba1df85.
- All 68,373 original route vertices are retained in order. Three shared split-boundary vertices occur in both adjacent segments: 68,376 displayed entries across 15 lines. Reconstructing the original lines removes only those boundary duplicates.
- All 49 original distinct waypoint entries are retained. Two existing park-area markers reuse existing coordinates, for 51 marker features overall. Matsalu/Gauja area markers are not independently supplied park entrances.
- 13 riding segments, two ferry segments, seven national parks; no new routes, locations or overnights.
- Ferry kilometres describe mapped connections, including terminal access where present, not verified sailing-only distances. Accommodation stays remain unconfirmed route references.
- The imports have no NetworkLink or external icons. XML namespaces are schema identifiers, not loaded resources.
- The same ZIP and KMZ bytes are embedded as offline download links in V11. Copying the HTML alone preserves access to them. On phones, downloaded files may need to be saved or shared through the browser/Files interface.
- Google projects are snapshots. Changes in Git do not update them automatically. After geographic or accommodation changes, regenerate both imports and embedded downloads, reimport/update the projects and verify their shared links.
- V11’s online-project-data contains the connected fullMapId and earthProjectUrl. Update those values and static link/status text together when links change. The former two-map selector is removed.
- The public My Maps export was checked after import: all five layers, all 15 route segments with exact geometry, and all 51 named point markers are present. Google rounds marker coordinates to six decimal places; maximum observed displacement is about 0.065 metres. Original source/offline precision remains unchanged.
- The Earth shared link and its public Drive project page resolve to The Baltic Loop. The rendered Earth project contents and physical-phone experience have not been independently verified.

Official references: [My Maps imports](https://support.google.com/mymaps/answer/3370982?hl=en), [My Maps layers](https://support.google.com/mymaps/answer/3024933?hl=en), [Google Earth imports](https://support.google.com/earth/answer/7365595?hl=en).
