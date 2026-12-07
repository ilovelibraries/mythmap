---
title: Index/Overview
nav_order: 1
---

# MythMap API overview

The **MythMap API** is a REST API providing structured mythology data—including cultural traditions, mythological figures, stories/myths, and character relationships—for students, teachers, researchers, mythology enthusiasts, and educational app developers.

This documentation covers the local **JSON Server** prototype backed by `mythmap-db.json`.

## Base URL and format

* **Data format:** json (`application/json`)
* **Local base URL (HTTP):** `http://localhost:3000`
* **Access:** open local read and write access via JSON Server (no authentication required)

## Resources in `mythmap-db.json`

The database includes four linked resources across eight cultural traditions (`greek`, `norse`, `egyptian`, `hindu`, `mesopotamian`, `japanese`, `yoruba`, and `kiche_maya`):

| Resource | Endpoint | What It Represents | Key Fields |
| :--- | :--- | :--- | :--- |
| **Cultures** | `/cultures` | Civilizations and traditions associated with myths | `id`, `name`, `region`, `period`, `description`, `primarySources` |
| **Characters** | `/characters` | Gods, heroes, heroines, kami, orisha, monsters, underworld lords, and other figures | `id`, `name`, `cultureId`, `role`, `domain`, `description`, `aliases` |
| **Myths** | `/myths` | Stories, legends, and narratives | `id`, `title`, `cultureId`, `summary`, `characterIds`, `themes`, `textSource` |
| **Relationships** | `/relationships` | Connections between characters, optionally tied to a myth | `id`, `cultureId`, `sourceCharacterId`, `targetCharacterId`, `relationshipType`, `description`, `mythId` |

## Key data conventions

* **Linked identifiers:** `characters` and `myths` link to a culture via `cultureId`. `myths` list participating characters in `characterIds`. `relationships` connect `sourceCharacterId` and `targetCharacterId` within a `cultureId` and may have a `null` `mythId` when not tied to a single myth entry.
* **Alternate names and diacritics:** characters may include alternative names in `aliases` (for example, `"Inanna"` for Ishtar or `"Midgard Serpent"` for Jörmungandr) and use UTF-8 characters (such as `Ọbàtálá`, `Èṣù`, and `Jörmungandr`).
* **Variant traditions:** source fields (`primarySources` and `textSource`) note multiple texts, authors, or oral traditions rather than treating a single version as definitive.

## Documentation navigation

* **Getting Started:**
  * [Quick Start](https://ilovelibraries.github.io/mythmap/quick_start.html)—Start JSON Server locally with `mythmap-db.json` and send your first `GET` request.
* **Concepts:**
  * [Data Model & Resource Relationships](https://ilovelibraries.github.io/mythmap/data_model.html)—Understand entity links, ID conventions, aliases, and UTF-8 support.
* **Tutorials:**
  * [Filter and Sort Characters by Culture](https://ilovelibraries.github.io/mythmap/tutorials/tutorial_filter_and_sort_characters_by_culture.html)
  * [Create, Update, and Delete Records](https://ilovelibraries.github.io/mythmap/tutorials/tutorial_create_update_and_delete_records.html)
  * [Explore Myths and Character Relationships](https://ilovelibraries.github.io/mythmap/tutorials/tutorial_explore_myths_and_character_relationships.html)
* **API Reference:**
  * [REST Operations, Filtering & Errors](https://ilovelibraries.github.io/mythmap/API_reference/rest_operations_filtering_errors.html)
  * [Characters Reference (`/characters`)](https://ilovelibraries.github.io/mythmap/API_reference/characters_reference_characters.html)
  * [Myths Reference (`/myths`)](https://ilovelibraries.github.io/mythmap/API_reference/myths_reference_myths.html)
  * [Cultures Reference (`/cultures`)](https://ilovelibraries.github.io/mythmap/API_reference/cultures_reference_cultures.html)
  * [Relationships Reference (`/relationships`)](https://ilovelibraries.github.io/mythmap/API_reference/relationships_reference_relationships.html)
  
