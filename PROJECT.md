# The Baltic Loop — project context

Start here for the current itinerary, source hierarchy, structure and editing constraints.

This is a solo BMW R 1300 GS trip from Berlin through Sweden, Estonia, Latvia, Lithuania and Poland, returning to Berlin. The current guide is **V11**, a self-contained offline HTML document with an interactive SVG map and an optional complete Google My Maps overview, a shared Google Earth link and embedded import downloads.

**Double-click [V11](index.html) to open it in a browser.** No server, npm, installation, build or deployment is required. The HTML works independently of every other repository file.

## Active files and source authority

| File | Role |
| --- | --- |
| [index.html](index.html) | Current complete itinerary and embedded offline map |
| [Baltic_loop_Full_Trip.kml](Baltic_loop_Full_Trip.kml) | Authoritative combined Google geometry, stops and overnight endpoints for all Days 0–12 |
| [netlify.toml](netlify.toml) | Optional hosting configuration; publishes index.html only |
| [Archive](Archive/README.md) | Historical guides and geometry, plus archived Google import packages; not needed to open V11 |

The user authorized synchronization with both Google exports and their combination into one full-trip KML. The combined file is now the only active geographic source; both original exports are preserved unchanged in Archive. Do not restore an archived itinerary as the current route. The newer source replaces the provisional Giżycko/Brodnica final-day outline and its unrouted connector. The user specifically requested V11; earlier instructions to stay on V10 no longer apply.

The original Days 11–12 download contained only a Google NetworkLink. Its referenced geographic KML was downloaded before combination. The original 400-byte wrapper and both geographic exports are preserved in Archive. The combined KML contains no NetworkLink, preserves all original route layers and waypoint coordinates, and deduplicates six identical shared style definitions. Its ExtendedData records the original filenames, document titles and SHA-256 hashes.

There are 12 Google layers, 60 point entries at 49 distinct exact coordinates and 68,373 route vertices. The final-day source contributes 15,323 vertices. NOTERA's arrival/departure point coordinates differ by about 2 cm; both entries are preserved, with one overnight marker and one departure waypoint. The route lines themselves join exactly at NOTERA.

## Structure

    baltic_loop/
    ├── PROJECT.md
    ├── netlify.toml
    ├── index.html
    ├── Baltic_loop_Full_Trip.kml
    └── Archive/
        ├── README.md
        ├── Google_Imports/
        │   ├── README.md
        │   ├── Baltic_loop_MyMaps_Import.zip
        │   └── Baltic_loop_Google_Earth.kmz
        ├── 22.07.grand_circle_V10_Mockeln.html
        ├── 22.07.grand_circle_V9_Mockeln.html
        ├── 22.07.grand_circle_V8_Mockeln.html
        ├── 22.07.grand_circle_12day_final_Mockeln.kml
        ├── 22.07.grand_circle_12day_final_Mockeln.kml.txt
        ├── Baltic_loop_Day 1-10_05.12.26.kml
        ├── Baltic_loop_Day 11-12.kml
        ├── Baltic_loop_Day 11-12_NETWORKLINK.kml
        └── earlier versions and TET material

Git-ignored .local-notes/ holds local changelog, review and validation documents. Keep them out of main. Git metadata is omitted from this tree. Local IDE configuration (.idea/) and Finder metadata (.DS_Store) are ignored and not tracked. Redundant extracted Google import KMLs were removed after verifying they matched the archived ZIP byte-for-byte.

## Current trip

| Day | Country / transition | Route / overnight |
| --- | --- | --- |
| 0 | Germany; ferry to Sweden | BMW Motorrad Berlin → Rostock; TT-Line ferry cabin |
| 1 | Sweden | Trelleborg → Söderåsen → Store Mosse → Lakeview Glamping |
| 2 | Sweden | Lakeview → Karlsborg → Tiveden → Karlskoga; property unspecified |
| 3 | Sweden | Karlskoga → Kopparberg → Solmyra 56 Gästhem |
| 4 | Sweden; ferry to Estonia | Solmyra → Uppsala → Kapellskär; DFDS ferry cabin |
| 5 | Estonia | Paldiski → Pakri → Rummu → Nõva → Haapsalu → Keemu → Fishing Village, Pärnu |
| 6 | Estonia → Latvia | Fishing Village → Soomaa → Viljandi → Tõrva → Cēsis → Ezerkalni, Raiskums |
| 7 | Latvia → Lithuania | Ezerkalni → Hill of Crosses → Yurtos.LT |
| 8 | Lithuania | Yurtos → Kaunas → Trakai Castle → Vilnius → TonyResort |
| 9 | Lithuania → Poland | TonyResort → Budzisko → Suwałki Landscape Park → Siedlisko Morena |
| 10 | Poland | Local loop: Wolf’s Lair → Glamila → Wilkasy → Siedlisko Morena, second night |
| 11 | Poland | Siedlisko Morena → Mikołajki → Mrągowo → Olsztyn → Ostróda → Grudziądz → Tuchola → NOTERA Hotel SPA, Charzykowy |
| 12 | Poland → Germany | NOTERA → Wałcz → Drawno → Drawieński National Park → Riller & Schnauck, Berlin |

The trip is 13 calendar days, 17–29 May. **The user confirmed 2027.** The 17–29 May dates are a planning baseline and may shift together by up to a week; the two ferry departures remain four days apart. Days 11–12 now have explicit dates in the Google layer labels.

There are 12 travel days including Day 0, plus one easy local riding day in Masuria. A rest day permits shorter riding and its mileage is included. Nights 9–10 remain at Siedlisko Morena. Night 11 is NOTERA Hotel SPA, Wczasowa 1, 89-606 Charzykowy.

**Pickup and return differ:** pickup is BMW Motorrad Zentrum Berlin, Kaiserdamm 90; return is Riller & Schnauck MietMe, Hindenburgdamm 68, 12203 Berlin. The user permits return by 16:00–17:00 on Day 12; V11 recommends aiming for 15:00 to leave a buffer.

Seven national parks are represented: Söderåsen, Store Mosse, Tiveden, Matsalu, Soomaa, Gauja and Drawieński. Matsalu/Gauja markers reuse Keemu/Ezerkalni coordinates and are area markers, not independently supplied entrances. Drawieński now uses the Google park waypoint near Drawno. Suwałki is a landscape park, not an eighth national park.

Concentration-camp visits were discussed but **were not selected or added to the Google route**. Do not add Stutthof, Soldau or Treblinka without a further request.

## Mileage and planning limits

Rounded riding kilometres, Days 0–12:

    226, 335, 196, 192, 242, 253, 265, 261, 304, 306, 183, 389, 434

**Full trip: ~3,586 km riding + ~452 km mapped ferry connections = ~4,038 km.** Totals sum rounded daily segments so the header, tables and map details agree. Day 12 is the longest riding day, ~434 km.

Ferry connections measure ~164 km Rostock–Trelleborg and ~288 km Kapellskär–Paldiski. These follow KML lines between port waypoints, including terminal access sections. **The export does not identify kilometres aboard the ship separately.** Do not relabel them as verified sailing-only distances. Blue ferry icons accompany those distances in the overview and the links beside riding figures in the detailed table. Each crossing is counted once on Day 0 or Day 4.

Original Google layer titles remain unchanged in the combined KML and in a collapsed reference table. Day 11 says 400 km / 6h and Day 12 says 430 km / 6h; line measurements are ~389 km and ~434 km. Those time labels are not live traffic predictions.

TT-Line 21:30–~07:30 remains a carried-forward plan requiring operator confirmation. DFDS Kapellskär → Paldiski was checked directly on 6 December 2026 for 21 May 2027: departure 21:00 Sweden, arrival 08:00 Estonia the next morning (ten hours), check-in closes 20:00 Sweden. The verified private 2-bed sea-view bunk cabin quote is €172.40 for one adult and one motorcycle, including ETS and the current 15% cabin/vehicle discount; meals/extras excluded, not booked. The same quote was verified for 14 and 28 May. Prices and availability can change; the promotion's booking deadline is 1 February 2027.

V11 saves the detailed DFDS quote in the Day 4 ferry block and geographic-data ferry-2.fareQuote, with matching map notes, ferry-summary/checklist links and a prefilled official booking URL. Select the private cabin explicitly because the booking site may default to a shared berth. The Google import packages and online projects retain their original import-time descriptions; the current quote and timetable are authoritative in V11. The exports do not verify bookings, road surfaces or accommodation facilities.

## Implementation

V11 embeds inline CSS, system fonts, native JavaScript, SVG and geographic-data, itinerary-data, summary-data and basemap-data JSON blocks. Every route vertex is retained. The embedded geographic-data points to Baltic_loop_Full_Trip.kml and its SHA-256; originalSources records the archived provenance. Source layer indexes remain 0–11 in original order. The SVG combines all 13 days, blue dashed ferries, a purple Day 10 loop, parks and overnights. There are no provisional route outlines or connectors.

The offline SVG now includes embedded Natural Earth 1:50 million country land polygons, coastlines and international boundary lines, projected and clipped to the existing map viewport. Six country labels identify Germany, Sweden, Estonia, Latvia, Lithuania and Poland. Basemap-data records public-domain licensing, source URLs/digests, projection and label anchors. This data supplies reference context only; KML remains authoritative for routes/stops. No geographic files are loaded at runtime. Country label text scales for phone/zoom viewing; basemap paths do not intercept map pointer events. Light/dark/print colours are defined inline.

The header keeps V8’s statistics/vertical separators, with a softer sky/mint/sand gradient in light mode, a subdued blue/teal gradient in dark mode, a bold system-font title and alternating coral/teal/purple figures. Statistics show 13 calendar days, 12 travel days, 1 easy riding day, riding kilometres, ferry-connection kilometres, 7 parks and 6 countries. The provisional header dates now correctly say 2027. Section summaries use muted pastel bars with dark text in light mode and muted dark bars with light text in dark mode; explicit per-section dark selectors prevent ID-specific backgrounds from overriding them. Day headers, overview badges and map riding routes use cheerful coastal colours; each day’s route, badge and card share an accent. Ferries remain separately dashed blue, parks green and the easy loop purple. The body/map use pale blue water and warm land, with a brighter navy/teal dark variant. Print keeps its existing paper-friendly palette. Country context remains in headers and tables. Tables stack on phones and portrait tablets.

Native controls support day/park/ferry/location selection, overlapping-marker choice, keyboard focus, zoom/pan, text sizing and print. Ferry booking ticks apply only to the open document; accommodation plans are saved in the HTML. getScreenCTM() is guarded against null during orientation changes. Initialization errors log and show “Map interaction unavailable — itinerary below.” while retaining static reading. The map viewport is capped at 75vh on screen and uncapped in print. Selected days show their distances in a larger, bold, highlighted panel: “~242 km riding + ~288 km ferry crossing”. Distance labels omit “mapped”; the source/measurement explanations remain in the supporting notes.

The default view has no external scripts/styles/fonts/images/tiles, Leaflet, APIs, fetch, XMLHttpRequest, localStorage or sessionStorage. CSP blocks parent connections and allows only the explicitly selected Google iframe as an external exception. No localhost is required.

The optional online button creates one iframe after selection, using the complete Days 0–12 My Maps project. There is no section selector or two-map fallback. Returning offline removes the iframe; itinerary selection returns offline. Printing always uses the complete SVG. Never load an iframe on initial opening or restore it from storage.

## Complete online map and shared Google Earth project

Both projects were created by the user in their Google account, with **anyone-with-the-link, view-only access**:

- [Complete Google My Maps overview](https://www.google.com/maps/d/viewer?mid=1iZvSYizV3PPBA8GvlQD4_N2LY9e3C8k), map ID 1iZvSYizV3PPBA8GvlQD4_N2LY9e3C8k.
- [Shared Google Earth project](https://earth.google.com/earth/d/1pZKbKfIg5gNcBYBGxHRNibU8-Pgv5HMA?usp=sharing), project ID 1pZKbKfIg5gNcBYBGxHRNibU8-Pgv5HMA.

V11 connects both in online-project-data and matching static links/status text. My Maps is embedded lazily when selected. Earth opens separately; no Earth iframe or new API integration is used. Earth's share link and public Drive project page resolve to The Baltic Loop, but rendered Earth project contents have not been independently verified in this session.

The complete My Maps KML export is anonymously accessible. It contains all five layers, all 15 original day/ferry segments with exactly matching route vertices, and all 51 named point markers. Google rounds marker coordinates to six decimal places (maximum observed displacement about 0.065 metres). Do not copy that rounding back into the authoritative source or offline map.

Original display import packages are archived in [Archive/Google_Imports](Archive/Google_Imports/README.md):

- Archive/Google_Imports/Baltic_loop_MyMaps_Import.zip contains five standalone KMLs: riding Days 0–4, 5–8 and 9–12; stops/accommodation; parks/ferries. Import each file into a separate layer. Existing lines are displayed without recalculating directions, avoiding the waypoint restriction and fitting below the ten-layer ceiling.
- Archive/Google_Imports/Baltic_loop_Google_Earth.kmz contains doc.kml with daily riding, ferry, seven-park and stop folders, distinct day colours, blue ferries and a north-facing whole-trip LookAt camera. It is for cloud-project import; a local KMZ alone is not a shared project. Google may reset the camera.
- Every original vertex and waypoint coordinate is preserved in these files. The 68,373 original route vertices become 68,376 entries across 15 lines because three split boundaries appear in adjacent segments. Reconstructing the original twelve lines removes only those duplicated boundaries. There are 49 original distinct waypoint entries plus two existing park-area markers.
- Neither import contains a NetworkLink or external icon URL. KML does not support dashed strokes: ferry lines are blue and explicitly named.
- V11 embeds both compressed downloads in native data-URL links, available offline without JavaScript. Earth requires internet for imagery. Its section is responsive and printable, inside a native HTML details dropdown that is closed by default and works without JavaScript.

All primary sections are now native collapsible disclosures. The map is open initially; online exploration, overview, day-by-day itinerary, parks, ferries and accommodation/booking are closed initially. Existing heading IDs are retained inside summaries. Navigation/hash links open the target's containing disclosure, including links to the DFDS quote and individual nights. Map selection reopens the map if necessary. Printing expands every disclosure temporarily and restores their previous open/closed states afterward. Static/native disclosure controls work without JavaScript.

The online-project-data JSON holds fullMapId and earthProjectUrl. Update those authoring-time values and static links/status text together if a project URL changes. Never insert credentials or load online content by default.

Account projects are snapshots and do not synchronize automatically with Git. After geography or accommodation changes, regenerate both derived imports and embedded downloads, reimport/update the account projects and validate their links. Keep source metadata current. Maps MCP/API tools, Earth Engine and an embedded 3D map remain deferred; no new API, hosting or runtime dependencies are introduced.

## Accommodation planning

Every land night (1, 2, 3, 5, 6, 7, 8, 9, 10 and 11) has an accommodation-plan section with name, exact location / coordinates and website. Nights 0 and 4 remain ferry cabins; Day 12 has no overnight. Nights 9–10 share one two-night plan, displayed in both day cards.

The traveller will provide either a locked choice to book before departure or several options to decide during the trip. Planning mode and reservation status are separate: a chosen stay is not labelled booked until the traveller confirms its reservation. The initial mode is pending for every stay; existing Google properties are labelled route references with reservations unconfirmed. Missing websites are explicitly marked to be supplied; the previously verified NOTERA website is linked. Karlskoga remains a town reference, not an invented property address.

The embedded accommodation-data JSON contains nine stay plans with nights, country, decisionMode (pending / locked / options), reservationStatus (unconfirmed / booked), lockedStay, options and routeReference. Entries contain name, location and website, with optional coordinates/mapPointId. Update the static night sections, booking summary and embedded JSON together when the traveller supplies the list. Day highlighting includes the planning status. The land-night summary replaces individual land booking tickboxes; the two ferry confirmation tickboxes remain separate.

Accommodation website links open online only when clicked; they are not loaded as dependencies. All plan information remains readable offline and in print, including without JavaScript. No editor, persistent storage or automatic selection of accommodation is introduced.

## Editing and checks

- Modify V11 in place unless the user requests another version.
- Preserve trip design, source coordinates/geometry, waypoint order, overnights, ferries and daily structure unless authorized or correcting a clear technical error.
- Synchronize cards, tables, markers, JSON, totals and source hashes.
- Keep KML sources self-contained and archive superseded files without overwriting historical copies.
- Keep this project context current and QA notes local-only.
- Validate file:/// with networking disabled, zero normal errors/requests, source reconstruction, touch/keyboard selections, no horizontal overflow, the complete optional online map, embedded downloads, shared Earth link and full-map printing.
- Chrome layout coverage spans 320–1440 px at 100%/150% text. Native macOS WebKit is checked at phone width. This is not physical-phone acceptance testing.

The HTML has no runtime build tooling. Temporary authoring/testing scripts are development artifacts. Phone Files/Quick Look previews can restrict JavaScript differently from a full browser.


## Interactive map legend

The short legend labels are native buttons: Coastline, Border, Riding, Ferries, Easy ride, National parks, Landscape park, Overnights, Ports and Stops. Each highlights its own geometry/markers; clicking an active legend item again resets the map. National parks exclude the separate landscape park; Overnights selects land stays, while Ferries selects both crossings and ports. Riding includes the Day 10 loop; Easy ride selects that day alone. Coastline/border highlights use the embedded reference layers. Other controls clear those highlights. On phones, legend selection scrolls the map into view. Buttons work with keyboard activation and remain a static disabled legend without JavaScript. Printing restores full visibility of map features.


## Netlify publishing

netlify.toml prepares a dedicated .netlify-publish directory by copying index.html only, then publishes that directory. This is a file-copy step for optional hosting, not a compilation requirement for opening the guide. No npm, framework, server or dependency installation is required. The generated folder is ignored by Git. Archive, source KML and project documentation are not included in the Netlify publish directory; the HTML's embedded downloads remain available.

Commit and push the configuration with the guide. When connecting the GitHub repository to Netlify, select main and leave the base directory blank. Netlify reads the build command and publish directory from netlify.toml. If the UI requires them, use the command from that file and .netlify-publish as the publish directory. Re-deploy an existing site after changing these settings; an older deployment published from the repository root can still contain source/archive files until replaced. Production updates follow pushes to the configured branch. No deployment was performed from this workspace.
