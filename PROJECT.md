# The Baltic Loop — project context

Start here for the current itinerary, source hierarchy, structure and editing constraints.

This is a solo BMW R 1300 GS trip from Berlin through Sweden, Estonia, Latvia, Lithuania and Poland, returning to Berlin. The current guide is **V11**, a self-contained offline HTML document with an interactive SVG map and optional online Google My Maps views.

**Double-click [V11](22.07.grand_circle_V11_Mockeln.html) to open it in a browser.** No server, npm, installation, build or deployment is required. The HTML works independently of every other repository file.

## Active files and source authority

| File | Role |
| --- | --- |
| [22.07.grand_circle_V11_Mockeln.html](22.07.grand_circle_V11_Mockeln.html) | Current complete itinerary and embedded offline map |
| [Baltic_loop_Full_Trip.kml](Baltic_loop_Full_Trip.kml) | Authoritative combined Google geometry, stops and overnight endpoints for all Days 0–12 |
| [Archive](Archive/README.md) | Superseded guides, geometry and historical exports; context only |

The user authorized synchronization with both Google exports and their combination into one full-trip KML. The combined file is now the only active geographic source; both original exports are preserved unchanged in Archive. Do not restore an archived itinerary as the current route. The newer source replaces the provisional Giżycko/Brodnica final-day outline and its unrouted connector. The user specifically requested V11; earlier instructions to stay on V10 no longer apply.

The original Days 11–12 download contained only a Google NetworkLink. Its referenced geographic KML was downloaded before combination. The original 400-byte wrapper and both geographic exports are preserved in Archive. The combined KML contains no NetworkLink, preserves all original route layers and waypoint coordinates, and deduplicates six identical shared style definitions. Its ExtendedData records the original filenames, document titles and SHA-256 hashes.

There are 12 Google layers, 60 point entries at 49 distinct exact coordinates and 68,373 route vertices. The final-day source contributes 15,323 vertices. NOTERA's arrival/departure point coordinates differ by about 2 cm; both entries are preserved, with one overnight marker and one departure waypoint. The route lines themselves join exactly at NOTERA.

## Structure

    baltic_loop/
    ├── PROJECT.md
    ├── 22.07.grand_circle_V11_Mockeln.html
    ├── Baltic_loop_Full_Trip.kml
    └── Archive/
        ├── README.md
        ├── 22.07.grand_circle_V10_Mockeln.html
        ├── 22.07.grand_circle_V9_Mockeln.html
        ├── 22.07.grand_circle_V8_Mockeln.html
        ├── 22.07.grand_circle_12day_final_Mockeln.kml
        ├── 22.07.grand_circle_12day_final_Mockeln.kml.txt
        ├── Baltic_loop_Day 1-10_05.12.26.kml
        ├── Baltic_loop_Day 11-12.kml
        ├── Baltic_loop_Day 11-12_NETWORKLINK.kml
        └── earlier versions and TET material

Git-ignored .local-notes/ holds local changelog, review and validation documents. Keep them out of main. Git, IDE and operating-system metadata are omitted from this tree.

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

The trip is 13 calendar days, 17–29 May. **The trip year remains unspecified.** Days 11–12 now have explicit dates in the Google layer labels.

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

TT-Line 21:30–~07:30 and DFDS 21:00–08:30 local-time plans are carried forward from the older itinerary. The exports do not verify sailings, bookings, surfaces or accommodation facilities.

## Implementation

V11 embeds inline CSS, system fonts, native JavaScript, SVG and geographic-data, itinerary-data and summary-data JSON blocks. Every route vertex is retained. The embedded geographic-data points to Baltic_loop_Full_Trip.kml and its SHA-256; originalSources records the archived provenance. Source layer indexes remain 0–11 in original order. The SVG combines all 13 days, blue dashed ferries, a purple Day 10 loop, parks and overnights. There are no provisional route outlines or connectors.

The V8-inspired header uses a dark background, gold numbers and vertical separators. Statistics show 13 calendar days, 12 travel days, 1 easy riding day, riding kilometres, ferry-connection kilometres, 7 parks and 6 countries. The overview uses warm cream rows, blue ferry accents/icons and distinct local-loop/final-day colours. Country context remains in headers and tables. Tables stack on phones and portrait tablets. Light/dark appearance and print styling remain available.

Native controls support day/park/ferry/location selection, overlapping-marker choice, keyboard focus, zoom/pan, text sizing and print. Ferry booking ticks apply only to the open document; accommodation plans are saved in the HTML. getScreenCTM() is guarded against null during orientation changes. Initialization errors log and show “Map interaction unavailable — itinerary below.” while retaining static reading. The map viewport is capped at 75vh on screen and uncapped in print.

The default view has no external scripts/styles/fonts/images/tiles, Leaflet, APIs, fetch, XMLHttpRequest, localStorage or sessionStorage. CSP blocks parent connections and allows only the explicitly selected Google iframe as an external exception. No localhost is required.

The optional online button creates one iframe after selection. A native selector switches between the two maps:

- Days 0–10: 1MAYmsFmxwaELv8dI37vXjI8NFIP7BQc
- Days 11–12: 1ylwh2efcj6-PZMiU34Q0WfLbzJ81j6g

The online maps are separate; the offline SVG combines the full trip. Changing sections replaces the iframe and updates the fallback link. Returning offline removes it. Itinerary selection returns offline. Printing always uses the complete offline SVG. Never load an iframe on initial opening or restore it from storage.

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
- Validate file:/// with networking disabled, zero normal errors/requests, source reconstruction, touch/keyboard selections, no horizontal overflow, both optional online sections and full-map printing.
- Chrome layout coverage spans 320–1440 px at 100%/150% text. Native macOS WebKit is checked at phone width. This is not physical-phone acceptance testing.

The HTML has no runtime build tooling. Temporary authoring/testing scripts are development artifacts. Phone Files/Quick Look previews can restrict JavaScript differently from a full browser.
