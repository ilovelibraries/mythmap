---
title: Explore myths and character relationships
parent: Tutorials
nav_order: 3
---

# Explore myths and character relationships

The MythMap API models narrative connections in two ways: `/myths` records list participating characters in a `characterIds` array, and `/relationships` records define directed links between two characters. In this tutorial, you query both endpoints to trace how figures interact within a cultural tradition.

## Query parameters

Append these URL options after `?` to filter `/relationships` or `/myths` collections (separate multiple parameters with `&`):

| Endpoint | Parameter | Example | Purpose |
| :--- | :--- | :--- | :--- |
| `/relationships` | `sourceCharacterId` | `?sourceCharacterId=zeus` | Filters relationships where the specified character ID is the origin/source. |
| `/relationships` | `targetCharacterId` | `?targetCharacterId=hera` | Filters relationships where the specified character ID is the target. |
| `/relationships` | `mythId` | `?mythId=binding_of_fenrir` | Isolates relationships tied to a specific myth ID. |
| `/myths` | `cultureId` | `?cultureId=yoruba` | Filters myths belonging to a specific cultural tradition. |

*(Note: Looking up a single record directly by ID—such as `/myths/binding_of_fenrir` or `/characters/tyr`—uses a **path parameter**, not a query parameter.)*

## Before you begin

* Verify that `npx json-server mythmap-db.json` is running at `http://localhost:3000`.
* Review the [Data Model and Resource Relationships](https://ilovelibraries.github.io/mythmap/data_model.html) if you are unfamiliar with `characterIds`, `sourceCharacterId`, and `targetCharacterId`.

## 1. Retrieve a myth and inspect `characterIds`

Request a specific myth by its slug `id` in the URL path to see its summary, source text, and participating characters:

```bash
curl http://localhost:3000/myths/binding_of_fenrir
```

The response includes a `characterIds` array listing each figure involved in the narrative (for example, `["fenrir", "tyr", "odin"]`). Look up any listed ID directly at `/characters/{id}`:

```bash
curl http://localhost:3000/characters/tyr
```

## 2. Query relationships for a specific character

To find how a character relates to others, add `?sourceCharacterId=<id>` or `?targetCharacterId=<id>` to `/relationships`. For example, retrieve all relationships where `zeus` is the source character:

```bash
curl "http://localhost:3000/relationships?sourceCharacterId=zeus"
```

Each returned object describes the `relationshipType` (such as `"parent"`, `"spouse"`, or `"sibling"`), a short `description`, and an optional `mythId`.

## 3. Filter relationships tied to a specific myth

Some entries in `/relationships` reference a specific narrative through `mythId`, while broader familial or ongoing ties set `mythId` to `null`. Add `?mythId=<id>` to `/relationships` to isolate links from a single story:

```bash
curl "http://localhost:3000/relationships?mythId=binding_of_fenrir"
```

## 4. List all myths within a culture

Add `?cultureId=<id>` to `/myths` to browse every myth recorded for a cultural tradition:

```bash
curl "http://localhost:3000/myths?cultureId=yoruba"
```

## Next steps

* Return to the [MythMap API Overview](https://ilovelibraries.github.io/mythmap/) to explore the reference pages for `/characters`, `/myths`, `/cultures`, and `/relationships`.
* Review the [Quick Start](https://ilovelibraries.github.io/mythmap/quick_start.html) guide if you need to restart your local JSON Server environment.
