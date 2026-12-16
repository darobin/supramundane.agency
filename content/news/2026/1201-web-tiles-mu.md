---
title: Web Tiles arrive on mu
date: '2026-12-01'
description: >-
  mu.social now runs Web Tiles: small, self-contained apps that can be embedded
  in a post and run safely right in your timeline. I edit the Tiles
  specification and wrote the code that brings them to mu.
location: online
url: 'https://mu.social/profile/robin.berjon.com/post/3n3mboxrmy22q'
image: 1201-web-tiles-mu.png
imageAlt: >-
  A pink tile from mu reading “This is not a video. Nothing here is recorded.
  Throw it about.”, with a play button and player controls tumbled along the
  bottom.
tags:
  - dasl
  - atproto
  - infrastructure
people:
  - robin
atUri: 'at://did:plc:piwl4w3haqco46y37flufjcv/site.standard.document/3n3rec35x6x2c'
bskyUri: 'at://did:plc:piwl4w3haqco46y37flufjcv/app.bsky.feed.post/3n3rec3hrrn2u'
bskyCid: bafyreifrdlygov34v4hmzzrycg4wumwr6xikvhyujsr63im2ibrp2lojky
---

[Web Tiles](https://dasl.ing/tiles.html) are composable web documents and apps that can safely be used in arbitrary contexts. A tile carries all of its own files, is addressed by its content, and is cut off from the network, which is what makes it safe to run something a stranger posted in the middle of your timeline. Tiles are published on the AT Protocol, so anyone can make one and any app can render them.

As of 1 December they work in [mu](https://mu.social/): [a post can embed a mini-app](https://mu.social/profile/robin.berjon.com/post/3n3mboxrmy22q), and within a day people were posting games, an advent calendar, and teaching material. I edit the Tiles specification, which is part of [DASL](https://dasl.ing/), and wrote the code that integrates tiles into mu.

To make your own, start at [webtil.es](https://webtil.es/). To see what everyone else has made, browse [appmosphe.re](https://appmosphe.re/), which lists the tiles published on the Atmosphere.
