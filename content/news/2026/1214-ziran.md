---
title: 'Ziran, the universal document app, is in beta'
date: '2026-12-14'
description: >-
  Ziran is a collaborative editor for a universal document format: documents
  that carry their own editor, live on your own server, and can be text, tables,
  decks, games, or anything else.
location: online
url: 'https://ziran.space/'
image: 1214-ziran.png
imageAlt: >-
  The Ziran card: a pink Z logo and “All your documents are belong to you. The
  Universal Document App” in white on near-black.
tags:
  - dasl
  - atproto
  - infrastructure
people:
  - robin
atUri: 'at://did:plc:piwl4w3haqco46y37flufjcv/site.standard.document/3n4sdxafgpy2c'
bskyUri: 'at://did:plc:piwl4w3haqco46y37flufjcv/app.bsky.feed.post/3n4sdxb5psf24'
bskyCid: bafyreibfmjac2lbo36yskohm3y3lbdohqixvf2jwk6gfim6i3a54gskx74
---

The document stack is fragmented: PDF, Word, Google Docs, Excel, PowerPoint, Keynote, each with its own tool, its own lock-in, and more often than not someone else's cloud. It doesn't have to be.

[Ziran](https://ziran.space/) is a universal document app built on [Web Tiles](https://dasl.ing/tiles.html). A Ziran document packs its content and its editor together, so any document can always be edited, however new or wild its type, without installing anything. Text, tables, decks, games: when someone shares a new kind of document with you, you can install it as a model and make your own.

Documents are kept on your PDS, the server that hosts your Atmosphere account, and they run in strict isolation: a document can edit itself, but it cannot touch the network or your device. Collaboration happens between copies that each person owns, synced through their own servers over the Spaces protocol, with no Ziran server in the middle. Each document defines its own roles, be that an editor and a reviewer or one chess opponent and any number of watchers.

Ziran [runs in the browser](https://app.ziran.space/) and is still pretty beta. Expect rough edges, and note that for now your server can read what it syncs: end-to-end encryption is on the roadmap.
