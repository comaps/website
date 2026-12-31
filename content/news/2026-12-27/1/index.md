---
title: "Release 2026.12.27 - Improved dark mode clarity and Android Auto perspective/UI improvements"
description:
date: 2026-12-27T10:43:33-00:00
slug: "Release-2026.12.27-release-notes"
taxonomies:
    category: ["Release"]
---

**Available on**: [App Store](https://apps.apple.com/app/comaps/id6747180809) | [F-Droid](https://f-droid.org/packages/app.comaps.fdroid/) (update pending) | [Google Play](https://play.google.com/store/apps/details?id=app.comaps.google) | [Flathub](https://flathub.org/en/apps/app.comaps.comaps) | [Codeberg](https://codeberg.org/comaps/comaps/releases/tag/v2026.12.27-9).

## Highlights

Some of the highlights of this release are:

- Indoor mapping: See indoor maps and switch between levels of a building - by @zyphlar and @eisa01
- Further improve contrast in dark mode - by @eisa01
- New navigation arrow design by @Brokenpeas, model by @not-available-username
- Reduced input lag when dragging map - by @mistenman
- Fixing bugs in vehicle style - by @pastk
- New POIs and styles: Ziplines, updated tattoo & defibrillator icons 

## Full release notes

These release notes are also [available on Codeberg](https://codeberg.org/comaps/comaps/releases/tag/v2026.12.27-9).

### General/Map:

- OpenStreetMap data as of December 25 (make sure to update for all changes to have effect)
- Indoor mapping: find indoor-mapped places with https://indoorequal.org/ -- remember to update the maps first! - by @zyphlar and @eisa01 
- Higher-contrast dark mode: further improvements from last month by @eisa01 
- Improved OSM login security by @zyphlar and @eisa01 
- New navigation arrow design by @Brokenpeas, based on a model by @not-available-username
- Reduce input lag when starting to drag the map by @mistenman 
- Add ziplines by Rawdyrathaur via OM and @patepelo 
- Add emergency escape lanes by @patepelo 
- Add scrap yards by @scarcekoi 
- Add new roadshields colors by @matheusgomesms 
- Use gray color for all subway station labels consistently by @pastk 
- Fix disappearing/drifting metro station names by vng via OM and @dmlls 
- Fix entrance icons and other vehicle style bugs by @pastk 
- New tattoo parlour icon by @scarcekoi 
- Filled defibrillator icon by @Viktor06 
- Show Christmas trees earlier when zooming in, with their names, by @matheusgomesms, with a new icon by @Viktor06 
- Improve search categories by @bmgru 
- Find ice rinks in search by @Brokenpeas 
- Recognize more Irish postcodes (Eircodes) by @kvanrooyen 
- Edit the name and level of subway entrances by @matheusgomesms 
- Stop favorites from losing their POI's details (Wiki articles, opening hours, etc) by @gekeleda 
- Fix KML import of names in multiple languages by @DimitriiTrater 
- Fix some places showing as a more general type than they should by @zyphlar 
- Try the next map server when downloading the map list fails by @zyphlar 
- Revert to the current map version when checking for updates fails by @pastk 
- Fix a crash when a route doubles back on itself by @mvglasow 
- Groundwork for live traffic, no visible changes yet by @mvglasow 

### Android:

- Show the comaps.at URL in place's coordinates list by @dmlls 
- Add Esperanto, Croatian and Lao as language options by @Bovi887 
- Esperanto voice instructions by @Bovi887 
- Add a crash handler by @hackintosh5 
- Restrict the navigation content provider to safer Android versions by @LMBishop and @zyphlar 

### Android Auto:

- Keep keyboard open while searching by @kvanrooyen , with help from Lauri Aarnio and vng via OM
- Show road shields for the turn after next by @kvanrooyen, @LMBishop, and @zyphlar 
- Keep the phone screen blank while connected to Android Auto by @zyphlar 
- Fix place page opening on reconnect after it was closed previously by @kvanrooyen 
- Add a subtle outline to the speed widget by @kvanrooyen 

### iOS:

- Add Esperanto and other missing languages by @matheusgomesms 
- Fix missing operator icon in editor by @matheusgomesms 
- Modernize alert dialogs by @eisa01 

### Qt / desktop:

- Open geo: links on Linux by @DimitriiTrater 

### Translators

Thank you to everyone who translated CoMaps since the November release!

Release notes and store descriptions:

Bovi887 desoter dmlls Growebis justbispo mmakowski sgued shuuji3 Viktor06

App translations on Codeberg Translate (Weblate):

alexgabi, andrewharvey, Andrij Mizyk, AnPi27m, Arasshu, Bemoz, Benitardem, Bovi887, codebergian42, Coehill, Diabolo68, dmlls, dobridabar, Ethan Grobin, Fjuro, gallegonovato, gethyn123, gideone, hiencv, hugobr, hungtran31, impromptux, Ivana47, JanezPavelZebovec, javnik, jerry-ne, jmontane, KalininN, Kito, ldmpub, Lefteris T., LiveTracks, matheusgomesms, McCio, metehan, Mickael81, mrpjl, ojppe, oshurkov, osmuser63783, ovl-005, patepelo, Priit Jõerüüt, RegularWater, scarcekoi, shuuji3, sma3in, Stephan-P, Supaplextw, Taba, thesupertechie, tomtomberg, TraBolTra, uptuu, 玄枵
