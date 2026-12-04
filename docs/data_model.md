---
title: Data Model
---

# Data model and resource relationships

The **MythMap API** organizes world mythology into four linked REST resources backed by `mythmap-db.json`: **`/cultures`**, **`/characters`**, **`/myths`**, and **`/relationships`**. Understanding how these entities connect helps you query and cross-reference records accurately.

## Core entity map

Every record in the MythMap dataset anchors to one of eight cultural traditions (`greek`, `norse`, `egyptian`, `hindu`, `mesopotamian`, `japanese`, `yoruba`, and `kiche_maya`) using a shared `cultureId` key.

```text
+---------------+
|   /cultures   |
|  (id: string) |
+-------+-------+
        |
        |  referenced via cultureId
        +-----------------------+-----------------------+
        |                       |                       |
        v                       v                       v
+---------------+       +---------------+       +-------------------+
|  /characters  |       |    /myths     |       |   /relationships  |
|  (id: string) |<------+ (characterIds)|       | (sourceCharacterId|
+-------+-------+       +-------+-------+       |  targetCharacterId|
        ^                       ^               |  mythId: nullable)|
        |                       |               +---------+---------+
        +-----------------------+-------------------------+
```

### How the four resources link together

| Resource | Primary Key (`id`) | Foreign Keys & Links | Relationship Behavior |
| :--- | :--- | :--- | :--- |
| **`/cultures`** | Slug string (for example, `"greek"`, `"kiche_maya"`) | None (top-level parent) | Defines the civilization, region, time period, and `primarySources` for linked characters, myths, and relationships. |
| **`/characters`** | Slug string (for example, `"zeus"`, `"jormungandr"`) | `cultureId` → `/cultures/{id}` | Belongs to one primary `cultureId`. Characters do not store a `mythIds` array; instead, myths reference characters. |
| **`/myths`** | Slug string (for example, `"binding_of_fenrir"`) | `cultureId` → `/cultures/{id}`<br>`characterIds` → `/characters/{id}` | Links to one `cultureId` and includes an array of participating character IDs in `characterIds`. |
| **`/relationships`** | Slug string (for example, `"zeus_hera_marriage"`) | `cultureId` → `/cultures/{id}`<br>`sourceCharacterId` → `/characters/{id}`<br>`targetCharacterId` → `/characters/{id}`<br>`mythId` → `/myths/{id}` (optional) | Connects two characters within a `cultureId` and describes their `relationshipType`. `mythId` is `null` when a relationship spans multiple myths or general tradition. |

## Identifier and text conventions

* **Slug-based IDs:** all `id` values use lowercase snake_case or single-word ASCII slugs (such as `"kiche_maya"`, `"binding_of_fenrir"`, or `"jormungandr"`), making them safe to use directly in URL paths like `/characters/jormungandr`.
* **Alternate names (`aliases`):** c character records include an `aliases` array of strings for variant spellings, epithets, or cross-cultural equivalents (for example, `"Inanna"` for Ishtar or `"Midgard Serpent"` for Jörmungandr). If a character has no recorded aliases, the field is an empty array (`[]`).
* **UTF-8 diacritics:** display fields (`name`, `title`, `description`, `summary`) preserve original diacritics and non-Latin transliterations in UTF-8 (such as `Ọbàtálá`, `Èṣù`, `Jörmungandr`, and `K'iche' Maya`).
* **Source attribution:** culture records store source citations in `primarySources` (array of strings), while myth records use `textSource` (string) to note classical texts, translations, or oral traditions.
* **Alternate names (`aliases`):** character records include an `aliases` array of strings for variant spellings, epithets, or cross-cultural equivalents (for example, `"Inanna"` for Ishtar or `"Midgard Serpent"` for Jörmungandr). If a character has no recorded aliases, the field is an empty array (`[]`).
* **UTF-8 diacritics:** display fields (`name`, `title`, `description`, `summary`) preserve original diacritics and non-Latin transliterations in UTF-8 (such as `Ọbàtálá`, `Èṣù`, `Jörmungandr`, and `K'iche' Maya`).
* **Source attribution:** culture records store source citations in `primarySources` (array of strings), while myth records use `textSource` (string) to note classical texts, translations, or oral traditions.
