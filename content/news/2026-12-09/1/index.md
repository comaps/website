---
title: "Why and how CoMaps is archived in the National Library of France"
description: "Ensuring that future generations see how people interacted with digital maps in the past"
date: 2026-12-09T17:58:18-00:00
slug: "why-and-how-comaps-is-archived-in-the-national-library-of-france"
taxonomies:
    category: ["Blog"]
authors: ["Bastian Greshake Tzovaras", "thesupertechie"]
extra:
    authors_codeberg:
         "Bastian Greshake Tzovaras": "gedankenstuecke",
         "thesupertechie": "thesupertechie"
    keywords: ["french national library", "bnf", "archiving", "maps", "library"]
---

<small>Header image: The *Salle Ovale* at the Richelieu site of the French National Library. Image: [Kévin Gachie, Unsplash](https://unsplash.com/@kevingachie)</small>

When we think of libraries and archives, we tend to mostly think of written texts instead of maps: Shelves full of printed books, neatly organised next to reading rooms. Or maybe of the archives with stacks of old magazines and newspapers (and maybe even microfiche reels) that are waiting to be used by researchers. But just as digitization has changed how the written word is archived and preserved, it has changed how people consume—and archive—maps as well.

Digital content, especially interactive content, tends to be a lot more ephemeral in comparison to other media forms. While for printed text, archiving a full copy of the text, including is presentation has a clear boundary, websites increasingly rely on hundreds of moving parts: That can be external content delivery networks for styling or loading JavaScript libraries to make them interactive, or interacting with remote APIs to load in data.

As printed paper maps have mostly been replaced by interactive maps delivered via web platforms, the same problems apply to them, creating a challenge in long-term preservation regarding how people used and interacted with these digital maps in the past. As part of wanting to overcome this problem, the French National Library, *[Bibliothèque nationale de France](https://www.bnf.fr/fr)* or *BnF*, has been archiving CoMaps and the corresponding map files since November 2025.

A couple of times a year, the CoMaps team submits the APK files along with the then-current map files to the BnF. This will allow them to preserve them in a way that will be accessible and useful for people, allowing them to not just view the older map files, but also experience them in a CoMaps version as was used at this time point.

To help us explain why the archiving of maps is important, and how it works technically, we talked via email with Pierre Bonneau, who is a curator at the BnF and responsible for the preservation of printed and digital maps currently available in France. He was so kind to share a look behind the scenes:

**CoMaps: Why is the BnF interested in archiving CoMaps and its map files?**

Pierre Bonneau: CoMaps is very interesting to the BnF because it is a rare opportunity to archive a complete interactive map in a context where digital interactive mapping is now dominant but hard to preserve. Indeed, over the past 10 years, printed map publishing has dropped sharply. Slippy, interactive and mobile maps are now the dominant form of cartography in everyday use. As the BnF’s mission is to archive present as well as past maps, preserving interactive cartography is now of central interest to us, even though we do not neglect spatial databases or the remaining printed production.

In the 1990s and early 2000s, interactive maps were published on physical media (floppy disks, CD-ROMs) for standalone use. This meant that the BnF could ingest the whole map’s data and software and render it with full autonomy in its reading rooms. The difficulty in the long run is to recreate the computer environment by emulation, but the BnF masters this technique.

By contrast, the new wave of interactive mapping has spread across the internet. For long-term preservation, any online dependency is excluded and libraries must collect material that can be replayed entirely offline. The method used by libraries to ‘freeze’ the internet is web harvesting by crawler. The BnF uses the Heritrix crawler, as does the Internet Archive. Nevertheless, this technique is not suited to dynamic websites. First, as the number of possible requests is infinite, it is theoretically impossible to reproduce the whole service using this method. Second, when some requests are programmed, for example for tile generation alone, the collection of data and rendering fail (because of JavaScript and vector tiles), except for OSM raster tiles (see below). As a result, the Wayback Machines of the Internet Archive or national libraries display blank screens when one tries to access snapshots of map services. The situation is very concerning for us, since we have not held the most widely used maps for more than a decade.

**CM: Are there particular characteristics that make CoMaps a good fit for archiving?**

PB: The difficulty of the long-term preservation of interactive maps is no longer just rendering but the capture of data and programs themselves. That is why free, open-source and offline interactive projects like CoMaps are extremely valuable. Because it is free and open-source, there is no legal or commercial barrier to archiving. Because it is designed to work offline, there is an existing standalone package that can be archived with little or no modification. Thanks to the cooperation of the CoMaps team and these characteristics, CoMaps was in 2025 the first complete interactive map that the BnF has preserved since the last publication of ViaMichelin on CD-ROMs in 2005. Until then, we had only made extensive screen recordings of online services and collected some OSM tiles *(see more details below)*. In 2025 we also restarted preserving marine electronic navigational charts (ENC), which can be displayed offline, though not in a full ECDIS environment.

In particular, a great strength of CoMaps for preservation is the possibility of recreating the main functions of everyday interactive maps, notably search and route calculation, thanks to the properties of the MWM format. Archiving copies of the application and the contemporary data regularly, twice a year, makes it possible to create long series to compare different states of the application and geographic data, just as we archive all the editions of a printed map. The aim is to provide the future reader with the most authentic state of the application at a given date.

We expect CoMaps to be a nearly complete and usable testimony of the interactive maps that the general public genuinely used in 2026, particularly on smartphones. In most other cases, preservation will be partial (only tiles or videos). The intended future audience consists of researchers in cartography or in any science concerned with the historical impact of digital cartography, as well as members of the general public who are curious about what a map was in 2026.

**CM: Are there limits to what can be preserved in this way?**

PB: There are only two things that we cannot preserve with CoMaps emulation alone in the long run:

1. the actual interaction between users and hardware, since we emulate the hardware. For example: touch zooming and panning on a smartphone. It seems obvious nowadays, but not necessarily in the future. Zooming on a map meant nothing to the public before the 1990s and was still extremely different in the 2000s. It has to be documented.
2. the use of the application on the move: we will statically emulate the application in a reading room.

To record these, the best tool is video: if videos already exist, we could archive them; otherwise, we must produce them.

**CM: Are there other free/libre/open source software projects that you archive in similar ways?**

PB: OpenStreetMap (OSM) is the main open mapping project we aim to archive. It was via the French OSM forum that we got in touch with the CoMaps team. We would like to preserve OSM as a spatial database and as an interactive map. Yet the preservation objects are not directly and freely available. As a spatial database, we need to archive OSM PBFs but also a comprehensive export in a generic, standardized GIS format. The latter implies a conversion that requires the creation of an ontology and rules to convert geometries.

Similarly, for the interactive map, the ideal would be to preserve a virtual machine (VM) of the service for each year. It would be the equivalent of the CoMaps deposit for a PC web service. Additionally, it would be complex to build a full VM of the service, including not only multi-scale navigation but also geocoding and route calculation, since different VMs with different arrangements of the spatial database would be needed. We hope to make progress on this topic in the coming months or years, depending on possible cooperation, as our expertise is not in building cartographic objects but only in receiving and preserving them.

Yet we have already harvested OSM tiles (up to LOD 13) within the limits set for us by the OSM Foundation, which bans scraping. They can be rendered in our Wayback Machine, unlike other services.

With ViaMichelin, there is another project involving partially open software, soon to be completed. Michelin will provide the BnF with MVT tiles in PMTiles format and a viewer based on MapLibre to render the multi-scale navigation. Yet the map data and styles are under copyright, and they will be available only at the BnF. We have thus studied archiving other projects working with PMTiles, such as Protomaps, and found it feasible to make small viewers. This makes it possible to reproduce basic functionality, such as clickable maps.

More broadly, the BnF is committed to the use of free and open solutions as far as possible in all its IT developments.

**CM: How does the long-term storage of that type work from a technical aspect?**

PB: Physically, data is [stored on tape at different locations](https://ipres2024.pubpub.org/pub/7vz1p6qr/release/1). The BnF holds about 8 PB of data, both digitized and born digital. Yet this physical storage is not enough to ensure preservation. We also have to guarantee that we own all the software and the documentation needed to understand the data correctly. To achieve this, the archive is managed in accordance with the [OAIS standard](https://www.oais.info/). There are two strategies to counter the inevitable disappearance of hardware and the continuous evolution of data formats, software or operating systems. Both are in use at the BnF. First, migration: the conversion of data in order to adapt it to new environments. Second, emulation: keeping old software with its data and recreating its former environment on new machines.

Emulation is suited to documents made of programs specifically designed to read data in particular formats on specific platforms. That is why the BnF uses it for the preservation of interactive maps (and video games) and, in particular, CoMaps. Today we use an Android emulator to display CoMaps directly on a PC. In the future, we may encapsulate this emulation in a preconfigured VM (we use QEMU) to facilitate its installation in new environments. Conversely, the advantage of migration is that it is software-independent, but it implies a potential loss of information in conversion. It entails handling a limited number of generic, standardized formats that the institution masters. The BnF has published its [formats policy since 2021](https://bnf.hal.science/hal-03374030).

Concretely, readers can order documents through their bibliographic record in our catalogue. [Gallica](https://gallica.bnf.fr), our digital library, can directly display generic content. For composite, platform-dependent content, we install data and software on a dedicated PC within a few hours. Content under copyright can be displayed only in reading rooms, to accredited readers. No copies are possible. Content in the public domain is available in the online version of Gallica.

**CM: Thanks so much for sharing these details with us! Is there anything else you'd like the CoMaps and wider mapping community to know?**

PB: First, I would like to thank the CoMaps team for making this preservation project possible.

Second, I would like to encourage other mapmakers to follow the CoMaps team’s example! We are open to discussing and preserving other digital mapping projects. As I have already pointed out, we do not have the capacity to produce the objects ourselves, but we have the resources, processes and expertise to ensure their preservation over the very long term.

Digital mapping heritage vanishes quickly because it is hard to capture. The only way to preserve material in the long run is to deposit it in public, non-profit archives.
