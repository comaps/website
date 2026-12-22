---
title: "Our new CDN Usage Policy"
description: "Working on a CoMaps fork? Here's how you can use CoMaps map files."
date: 2026-12-21
slug: "cdn-usage-policy"
taxonomies:
  category: ["Blog"]
authors: ["Maciek Makowski"]
extra:
  authors_codeberg:
    "Maciek Makowski": "mmakowski"
  keywords: ["governance", "policy", "cdn"]
---

CoMaps recently adopted a [CDN Usage
Policy](https://codeberg.org/comaps/Governance/src/branch/main/CDN_USAGE.md). In
this post we explain what it is, why it was necessary, and what it means for you
as a user, donor, or fork author.

## The Context

With the recent advances in large language models (LLMs) for coding, customising
an application to suit your needs is easier than ever. Even with no prior
experience in programming, one can ask a coding agent to develop a feature, and
chances are that will succeed. Since the bar for contributions to CoMaps is that
[a human must
understand](https://codeberg.org/comaps/Governance/src/branch/main/AI_USAGE.md)
the submitted code, such "vibe-coded" changes have little chance of being
adopted into CoMaps and are likely to remain (soft) forks.

CoMaps code being licensed under Apache 2.0 licence means fork authors may
distribute their apps, even commercially. In the recent weeks we saw evidence of
that starting to happen: we received a handful of questions from fork authors
about their apps using CoMaps map file servers. As a project, we have not
previously established a standard approach to these types of requests, and
defining it required some consideration.

Many CoMaps users enjoy fast map downloads thanks to a world-wide network of
servers (the Content Delivery Network; CDN). Running these servers costs
volunteer time and donor money. A large part of the financial donations that
CoMaps receives are spent on providing the map servers for CoMaps users. Some of
our community members are even donating their own server capacities to provide
map mirrors to help CoMaps users close to them download maps more quickly.
Depending on the local hosting arrangements, this bandwidth is not free, either.
As a result, we want to be mindful of how people's financial and in-kind
donations are utilised, while still supporting people who want to base work on
CoMaps.

## The Spectrum of Approaches

To start with, we ran a poll among CoMaps Members:

{{ <image_fig src='zulip-poll.png' caption="Straw poll results in Zulip. A single participant could choose multiple options." alt="A screenshot with results of a Zulip poll, with participant names redacted. Question: What policy for using CoMaps CDN by forks should we adopt? A1: Total ban - only CoMaps (official and development builds) are permitted - 3 votes. A2: Okay, but only for personal forks - once the forked app is distributed in any form it needs to host map files - 11 votes. A3: Okay for non-commercial, FOSS apps, as long as the load is below a certain threshold - 12 votes. Okay for any app, as long as the load is below certain threshold - 0 votes." /> }}

In this straw poll many members were okay with any FOSS fork using the CDN, as
long as it does not add significant load to CoMaps infrastructure that we and
our volunteers host. That said, we felt it is safer to start with a
conservative, locked-down-by-default approach, and possibly relax it in the
future. Permitting a wide range of usage and then trying to patch up the policy
and implement enforcement once it starts affecting the infrastructure
would be more disruptive for our users and volunteers. It would also require
developing load monitoring infrastructure and processes that would use up
volunteer capacity at the expense of more useful work.

## The Policy

[The
policy](https://codeberg.org/comaps/Governance/src/branch/main/CDN_USAGE.md) was
adopted through a Members vote, with 27 votes for, none against, and two
abstentions. It can be summarised as:

- Personal projects are allowed to use the CDN, as long as they are not
  published in binary form.
- Published applications can use the MWM files published by CoMaps, but must
  distributed them from their own infrastructure.

The distinction is drawn at publishing binaries, because that significantly
lowers the barrier to installation and has much higher potential for explosive user
growth that could impact the stability of CoMaps CDN. We are still happy to
share the resources with like-minded projects, so if you feel the default
requirements are unnecessarily burdensome, please [get in
touch](https://www.comaps.app/community/) and we can discuss it.

## How to Comply

If you created a fork for your own use, and do not distribute the binaries, you
can use the CoMaps CDN without restrictions. We only ask that the app identifies
itself using appropriate headers when making requests to the map servers and the
meta server. The headers are not yet set consistently in the CoMaps codebase and
we aim to improve that, so fork authors will only need to adjust a single
constant to be compliant. Until that happens, we ask the authors to modify their
code so that the headers are set.

If you do want to distribute your app in the binary form, whether for free or
commercially, we ask that by default it connects to your own map file
distribution servers. The setup for these is described in the [technical
documentation](https://codeberg.org/comaps/comaps/src/branch/main/docs/DEPLOY_OWN_MAP_SERVER.md).
The map files should be copied from CoMaps CDN only for the purpose of setting
up own maps distribution.

If you feel your use case is not adequately covered by the policy, please
contact us on any of the community or support channels.

## What This Means for You

If you are a casual CoMaps user, the policy will, hopefully, ensure continued
fast map downloads. If you are a donor, you can be assured that your donations
go primarily towards supporting CoMaps and not applications you do not care
about. For the application authors, this clarifies how to respectfully use the
maps we publish.

We hope these requirements strike the right balance between supporting the fork
authors and ensuring sustainability of CoMaps infrastructure. If you are
involved with CoMaps and would like to help shape future policies and community
decisions, consider [becoming a CoMaps
Member](https://codeberg.org/comaps/Governance/src/branch/main/MEMBERS.md).
