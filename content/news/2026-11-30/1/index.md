---
title: "This Month in CoMaps: November 2026"
description: " A roundup of all the latest news from this month in CoMaps "
date: 2026-11-30T17:31:31-00:00
slug: this-month-in-comaps-november-2026
taxonomies:
    category: ["Blog"]
authors: ["Leonardo Bishop"]
extra:
    authors_codeberg:
         "Leonardo Bishop": "LMBishop"
    keywords: ["This Month in CoMaps"]
---

Welcome to the November 2026 edition of *This Month in CoMaps*! 

This month saw a [new release](https://www.comaps.app/news/2026-11-07/Release-2026.11.07-release-notes/) 
on the 7th, focused on night mode and car improvements, and there has been further 
iteration to the night mode, iOS code modernisation, and a complete rewrite of 
comaps.at.
Unfortunately the latest release (and any map updates since, as they depend on it) 
is still unavailable to Google Play users as Google Play rejected it for 
Android Auto. A new version submitted on the 23rd of November is still in 
review.

Unfortunately, the review times for Google Play have been increasing 
over the past months, so we cannot give an estimate for when the release 
will be approved.
If you are eager for CoMaps updates and do not require Android
Auto, we recommend you install CoMaps from [F-Droid](https://f-droid.org/packages/app.comaps.fdroid/), 
[IzzyOnDroid](https://apt.izzysoft.de/fdroid/index/apk/app.comaps), or straight 
from [Codeberg](https://codeberg.org/comaps/comaps/releases) via Obtanium.


## Features

[@eisa01](https://codeberg.org/eisa01) has been continuing to modernise the iOS app by completely rewriting
the search sheet and place page to use Swift and new modern iOS frameworks. To
the user, this means these parts of the app should fit in with the rest of the
system better. These changes are currently being tested in TestFlight, if you
have an iPhone and want to join the TestFlight to give feedback, then please
do so on [Codeberg](https://codeberg.org/comaps/comaps/issues/5731).

{{ <image_fig src="02-ios-modernisation.png" caption="Work-in-progress screens of new modernised place page and search sheet in iOS" alt="Work-in-progress screens of new modernised place page and search sheet in iOS" /> }}

Additionally, [@eisa01](https://codeberg.org/eisa01) has been iterating on [last month's](https://www.comaps.app/news/2026-10-31/this-month-in-comaps-october-2026/#features) 
night mode improvements, this time focusing on general contrast and brightness. 
These changes are also available for test in iOS TestFlight, and will be 
available for Android testing soon.

{{ <image_fig src="03-night-mode.png" caption="Further improvements to night mode" alt="Further improvements to night mode" /> }}

A [few contributors](https://codeberg.org/comaps/webapp/activity/contributors) 
have completely rewritten the CoMaps link sharing service (comaps.at) from the
ground up, featuring a new UX and our own styles. Right now it is serving as a
drop-in replacement for the former service, but there are plans to expand it
into a fully-fledged service which can better complement the CoMaps app, and
is a foundation for new features such as bookmarks and location sharing. You
can read more about this work in [@CubeOfCheese](https://codeberg.org/CubeOfCheese)'s 
post [*A New Look for CoMaps Web*](https://www.comaps.app/news/2026-11-23/new-comaps-web/).


## Governance

Seeding for the initial membership pool of the CoMaps organisation has concluded, 
with a total of 47 members having signed up. Applications for new memberships will
soon open up per the [procedure and eligibility criteria set out in the Constitution](https://codeberg.org/comaps/Governance/src/branch/main/CONSTITUTION.md#members).

Negotiations for joining the Software Freedom Conservancy as a member project
are still in progress.


## Community news

Mangrove now provide a way to import your place reviews from Google Maps and 
Foursquare. If you made many reviews on either of these platforms and wish to 
see them in CoMaps, then you can import them at [mangrove.reviews/import](https://mangrove.reviews/import) 
and they will appear in the next map update.

Finally, if you want to help improve OpenStreetMap data (and therefore CoMaps), 
then [StreetComplete](https://apps.apple.com/us/app/streetcomplete/id6808344816)
was released for iOS this month! StreetComplete makes it very simple to improve 
your local area and is suitable even if you have never contributed to OpenStreetMap 
before.


## New contributors

⭐ [@manasvini](https://coodeberg.org/manasvini) made their first contribution in [#5518](https://codeberg.org/comaps/comaps/pulls/5518)  
⭐ [@hugobr](https://codeberg.org/hugobr) made their first contribution in [#5679](https://codeberg.org/comaps/comaps/pulls/5679)   
⭐ [@Gusted](https://codeberg.org/Gusted) made their first contribution in [#5795](https://codeberg.org/comaps/comaps/pulls/5795)   

----
	
Thank you for reading this edition of *This Month in CoMaps*! Consider [subscribing to our RSS feed](https://www.comaps.app/rss.xml) to stay updated with our latest news.

If you enjoy using CoMaps, also consider [donating](https://www.comaps.app/donate/) or [getting involved with the community](https://www.comaps.app/community/).

