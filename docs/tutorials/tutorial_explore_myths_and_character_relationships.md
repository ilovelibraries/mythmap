---
title: Explore myths and character relationships
parent: Tutorials
nav_order: 3
---

# Explore myths and character relationships

The MythMap API models narrative connections in two ways: `/myths` records list participating characters in a `characterIds` array, and `/relationships` records define directed links between two characters. In this tutorial, you query both endpoints to trace how figures interact within a cultural tradition.

## Before you begin

* Verify that `npx json-server mythmap-db.json` is running at `http://localhost:3000`.
* Review the [Data Model and Resource Relationships](https://ilovelibraries.github.io/mythmap/data_model.html) if you are unfamiliar with `characterIds`, `sourceCharacterId`, and `targetCharacterId`.

## 1. Retrieve a myth and inspect `characterIds`

Request a specific myth by its slug `id` to see its summary, source text, and participating characters:

```bash
curl http://localhost:3000/myths/binding_of_fenrir
```

The response includes a `characterIds` array listing each figure involved in the narrative (for example, `["fenrir", "tyr", "odin"]`). You can look up any listed ID directly at `/characters/{id}`:

```bash
curl http://localhost:3000/characters/tyr
```

## 2. Query relationships for a specific character

To find how a character relates to others, filter `/relationships` by `sourceCharacterId` or `targetCharacterId`. For example, retrieve all relationships where `zeus` is the source character:

```bash
curl "http://localhost:3000/relationships?sourceCharacterId=zeus"
```

Each returned object describes the `relationshipType` (such as `"parent"`, `"spouse"`, or `"sibling"`), a short `description`, and an optional `mythId`.

## 3. Filter relationships tied to a specific myth

Some entries in `/relationships` reference a specific narrative through `mythId`, while broader familial or ongoing ties set `mythId` to `null`. Filter by `mythId` to isolate relationships linked to a single story:

```bash
curl "http://localhost:3000/relationships?mythId=binding_of_fenrir"
```

## 4. List all myths within a culture

Combine your `cultureId` knowledge from the first tutorial to browse every myth recorded for a cultural tradition:

```bash
curl "http://localhost:3000/myths?cultureId=yoruba"
```

## Next steps

* Return to the [MythMap API Overview](https://ilovelibraries.github.io/mythmap/) to explore the reference pages for `/characters`, `/myths`, `/cultures`, and `/relationships`.
* Review the [Quick Start](https://ilovelibraries.github.io/mythmap/quick_start.html) guide if you need to restart your local JSON Server environment.
