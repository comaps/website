---
title: "Why is the Indoor Map not showing for a building or train station?"
description: "Frequently asked questions for CoMaps application"
taxonomies:
  supportcategory: ["Map Editing"]
extra:
  tags: ["Android", "iPhone & iPad"]
  order: 100
---

With our December 2026 release, CoMaps began displaying indoor-mapped areas like malls and train stations. However, since OpenStreetMap's indoor coverage is still relatively low and CoMaps is one of the first open source apps to support indoor mapping, you may not notice the indoor features and level picker appearing as often as you'd expect. You might also want to edit OpenStreetMap to support indoor mode for your favorite areas.

## Basic requirements
- Zoom in relatively close to the building; indoor rooms only appear at the most detailed map level.
- Make sure "Show indoor rooms" is turned on under Map appearance (this is the default.)
- Indoor mode is disabled when in motion, during car navigation, and on CarPlay / Android Auto. If you can't stop (like a passenger in a car or train) your phone or tablet will let you touch and drag the map off your current location to see an indoor area. 
- Any recent edits to OpenStreetMap will only show up in CoMaps after the next map update.

## Mapping requirements
Indoor mode only activates under certain conditions. The app needs to be zoomed in and centered over map features that fit all these requirements:

- Indoor areas (polygons): `indoor=room`, `corridor`, `area` or `level`. Points like POIs or doors, and lines like roads/footways/walls, may be filtered in indoor mode but won't activate it by themselves.
  - CoMaps does support tagging a `building=*` or `building:part` with `indoor=level` so you don't always need to draw a redundant overlapping polygon.
- A `level=*` tag on every indoor area. For example: `0`, `-1`, `0.5`, `0;1` or `0-2`. Letters like `G` aren't supported. Tagging `min_level` or `max_level` on a building doesn't affect indoor mode.
  - If you've added an `indoor=level` tag to a building, you can just add a `level=0` tag to indicate that it has one ground-level floor (or `level=0-4`, for a five-story building, if all floors span the whole building.)
- Enough coverage. A building won't be considered "indoor" without at least 5% of its area covered by indoor features. We also avoid bugging users by only activating indoor mode when the app finds more than 400 square meters of indoor space in a building complex (about 20x20 meters, or 65x65 feet, or 4200 square feet.)

### Subway station notes
- When mapping, make sure to cover the whole station in indoor areas or platforms. CoMaps will detect underground platforms, but since there's no "underground building" it's hard to detect if nearby shops or staircases should count or not without the benefit of an enclosing polygon.
- Make sure all platforms, rails, footways, and indoor areas have the correct `level=*` tag. Stairs and elevators usually span multiple levels, like `level=-1;0`.
  - Please avoid inventing levels just for stairs, landings, and slightly raised/lowered areas: some mappers like to get extremely detailed with staircase segments like `level=0.5` to indicate landings, but CoMaps needs to filter these out to reduce clutter and frustration for users.

### Points of Interest (shop points, etc.)
- A `level=*` on a POI doesn't activate indoor mode by itself. This is intentional, because many are mapped with a normal single-layer map in mind and may look weird or activate the level picker unnecessarily if CoMaps counted them as "indoor".
- Once an area is mapped as indoors, POIs will be included in that area's level filtering as you'd expect.
- POIs without a level tag are assumed to be `level=0`. Indoor areas without a level are hidden if there's more than one floor.

## Still not working?
- Check the place in <a href="https://indoorequal.org">Indoor Equal</a> to see if it's mapped correctly.
- Check for missing `level=*` tags first, then look for indoor areas that only cover a small part of a building or transit platforms that don't have indoor areas covering the whole station. CoMaps won't count a shop as indoors if it's not actually inside an indoor area or detected building.
  - Above-ground buildings only count as an indoor area for underground areas when they're actually tagged as indoor areas themselves, so we don't merge offices and shops with unrelated subway stations that happen to be underneath.
  - CoMaps currently shows some building entrances on all floors even when tagged with a `level=*`, so that outdoor footways don't just end at the edge of a building confusingly. The lack of a connecting indoor footway should help indicate that you can't walk out the second floor.
- Always map what really exists, don't map weird things just to make indoor mode work.
- If the map was edited recently, you may need to wait for new map updates and then update your downloaded maps in CoMaps.

We're always available in chat and via <a href="mailto:support@comaps.app">support@comaps.app</a> to help!
