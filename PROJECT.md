# The Baltic Loop — project context

Start here for the current itinerary, source hierarchy, folder structure and editing constraints.

The project is a solo BMW R 1300 GS journey from Berlin through Sweden, Estonia, Latvia, Lithuania and Poland, returning to Berlin. The current document is a self-contained offline travel guide with an interactive SVG route map and an optional online Google My Maps view.

**Open [V10](22.07.grand_circle_V10_Mockeln.html) directly in a browser.** No server, npm, installation, build or deployment is required. The HTML works independently of every other file in this repository.

## Current source hierarchy

| File | Role |
| --- | --- |
| [22.07.grand_circle_V10_Mockeln.html](22.07.grand_circle_V10_Mockeln.html) | Current travel document and interactive offline map |
| [Baltic_loop_Day 1-10_05.12.26.kml](<Baltic_loop_Day 1-10_05.12.26.kml>) | Primary source for Google-mapped Days 0–10: route geometry, waypoint sequence and accommodation endpoints |
| [22.07.grand_circle_12day_final_Mockeln.kml](22.07.grand_circle_12day_final_Mockeln.kml) | Active retained source for provisional Days 11–12 and carry-forward ferry planning notes |
| [Archive](Archive/README.md) | Superseded HTML versions, earlier route designs and redundant exports; historical context only |

The original V9 itinerary was the starting point for V10. The user subsequently requested synchronization with the downloaded Google route. **Do not restore the archived V9 route as the current Days 0–10 plan.** The older full-route KML remains active only for its retained final-day geometry and ferry planning notes.

## Folder structure

    baltic_loop/
    ├── PROJECT.md
    ├── 22.07.grand_circle_V10_Mockeln.html
    ├── Baltic_loop_Day 1-10_05.12.26.kml
    ├── 22.07.grand_circle_12day_final_Mockeln.kml
    └── Archive/
        ├── README.md
        ├── 22.07.grand_circle_V9_Mockeln.html
        ├── 22.07.grand_circle_V8_Mockeln.html
        ├── 22.07.grand_circle_12day_final_Mockeln.kml.txt
        ├── earlier HTML/KML versions
        └── TET/ — superseded off-road route material

Local development notes in .local-notes/ are Git-ignored and omitted from this tree, along with Git, IDE and operating-system metadata.

## Current route and coverage

Google supplies 10 route layers covering **Days 0–10**. Days 0–1 share one source layer; the other layers cover Days 2–10. The file contains **47 point entries at 37 unique coordinates** and **53,050 route vertices**.

Current overnight sequence:

1. Night 0: Rostock–Trelleborg ferry cabin.
2. Night 1: Lakeview Glamping.
3. Night 2: Karlskoga; a particular property is not selected in Google.
4. Night 3: Solmyra 56 Gästhem, Kolsva.
5. Night 4: Kapellskär–Paldiski ferry cabin.
6. Night 5: Fishing Village, Pärnu.
7. Night 6: Ezerkalni, Raiskums.
8. Night 7: Yurtos.LT, Panūdžiai.
9. Night 8: TonyResort, Anupriškės / Trakai.
10. Nights 9–10: Siedlisko Morena, Jeziorowskie.
11. Night 11: The Enclave, Brodnica Lake District — provisional retained plan.
12. Day 12: Berlin return — provisional retained plan.

Vilnius is on Day 8. Day 10 is a local riding loop via Wolf’s Lair, Glamila and Wilkasy, returning to Siedlisko Morena; it is not a zero-riding day. Do not substitute the earlier Giżycko overnight base.

**Days 11–12 are absent from the Google export.** Their older route outlines remain dashed amber. A separate unrouted connector links Siedlisko Morena to the old Giżycko start. That connector is a schematic, not a verified road route.

Google’s date labels are 17–27 May with no explicit trip year. V10 infers 28–29 May for the retained final days; do not silently assign a year.

## Distances and planning limits

The current summary is **~2,763 km mapped riding + ~452 km mapped crossings = ~3,215 km through Day 10**. It includes the Day 10 local loop and excludes the provisional final days.

These values measure exported geometry. Ferry connection lengths follow the KML lines between saved port waypoints, including any terminal access sections. The export does not separately identify kilometres aboard the ferry. Original Google distance labels remain in a collapsed reference table because several disagree with the exported geometry. The daily distance table has one row per day, with Days 0 and 1 separated. Its four columns show day, country/transition, mapped riding and combined kilometres; ferry links beside Day 0/4 riding values lead to the two crossing notes below the table.

Country labels appear in every day header, the route overview, daily distance table, original-title reference and map selection details. Days 0 and 4 distinguish the country ridden from the overnight ferry destination. The sequence is Germany → Sweden → Estonia → Latvia → Lithuania → Poland → Germany. Day 6 crosses Estonia → Latvia, Day 7 Latvia → Lithuania, Day 9 Lithuania → Poland, and provisional Day 12 Poland → Germany. Tables stack into labelled cards on phones and portrait tablets.

The earlier TT-Line 21:30–~07:30 and DFDS 21:00–08:30 local-time plans are retained as carry-forward notes. Google does not confirm their schedules. Bookings, road surfaces and accommodation facilities are not verified by the KML.

The legacy Day 11 estimate excludes the new connection, and the legacy Day 12 estimate is shorter than its geographic outline. Both days show road distance pending. The old Day 11 estimate excludes the connection from Siedlisko Morena; the old ~270 km Day 12 estimate is below its ~428 km schematic line length.

The retained KML's description explicitly labels its earlier distance totals as legacy planning estimates, not current V10 totals. Its coordinates and route geometry remain unchanged. The archived .kml.txt copy is preserved at its historical metadata revision.

## HTML implementation

Everything is embedded in V10:

- Inline CSS with system fonts, light/dark appearance, responsive layouts and print styling.
- Native SVG with detailed riding routes, separately dashed blue ferry segments, the purple Day 10 loop and dashed amber provisional outlines.
- Embedded geographic-data, itinerary-data and summary-data JSON blocks. Geographic data includes source filenames, hashes, source layer/range metadata and all route coordinates.
- Native JavaScript for day/park/ferry/location selection, overlapping-marker choice, keyboard focus, zoom/pan, text sizing and print handling.
- Booking checkboxes whose state applies to the current open document only.

Marker activation skips events while getScreenCTM() is unavailable, allowing the next activation to work after an orientation change. Initialization failures log to the console and show “Map interaction unavailable — itinerary below.” while restoring static reading. The SVG scroll viewport is limited to 75vh on screen and uncapped for printing. The optional Google embed is centered at 56.214485°N, 19.070600°E, the midpoint of the mapped Days 0–10 route bounds.

The default offline view has no external CSS/JavaScript/fonts/images/tiles, Leaflet, remote APIs, fetch, XMLHttpRequest, localStorage or sessionStorage. Content Security Policy blocks parent-page network connections and external resources, with one explicit exception for the user-authorized Google iframe. No localhost is required.

The “Google Maps · online” button creates an iframe for the shared map only after selection. Returning to the offline view removes it. The Google map requires internet and currently covers Days 0–10; its own controls are independent of the offline day/park/ferry controls. Selecting itinerary controls returns to the offline SVG. Printing always uses the offline SVG, even when the online view is selected. A direct Google Maps link provides a fallback if embedding is unavailable. Do not load the iframe on initial opening or restore it from storage.

Matsalu and Gauja area markers reuse the Google Keemu and Ezerkalni coordinates; they are not separately supplied park entrances. Drawieński and the Brodnica landscape park belong to the provisional final-day outline.

## Editing and validation conventions

- Modify **V10 in place**; do not create V11 unless the user requests a new version.
- Follow the source hierarchy above. Do not redesign the trip or replace inputs without authorization.
- Keep input KML files intact unless asked to edit them. Preserve every source coordinate/vertex when updating embedded map data; split ferry legs without discarding shared vertices.
- Keep route cards, overview, overnight/booking notes, source labels, map markers, embedded JSON, totals and source checksums synchronized.
- Keep provisional final-day geometry and unverified planning information clearly distinguished from Google-mapped data.
- Keep this project guide current when source roles, structure or behavior change. Review, validation and changelog notes are local-only in the Git-ignored .local-notes/ folder; do not add them to main.
- Archive superseded trip versions and redundant exports instead of deleting them. Keep active source files in the project root.
- Validate default file:/// loading with networking disabled, no document errors or external requests, correct map selections, touch/keyboard controls, no horizontal scrolling, and full-map printing with zoom restored afterward. Separately check the explicitly selected online iframe, switching back, and printing from either mode.
- Check phone, tablet and desktop layouts, including enlarged text. Current coverage includes Chrome touch emulation from 320 to 1440 px and macOS WebKit at phone width; this is not physical-phone acceptance testing.

The repository has no required authoring/build tooling. Prior generation and browser-check scripts were temporary development artifacts; the HTML itself is the deliverable. A phone’s Files/Quick Look preview may restrict JavaScript differently from a full browser.
