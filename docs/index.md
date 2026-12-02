# MythMap API Overview

The **MythMap API** is a REST API providing structured mythology data—including cultural traditions, mythological figures, stories/myths, and character relationships—for students, teachers, researchers, mythology enthusiasts, and educational application developers.

> **Prototype vs. Planned v1 Note:** This documentation covers the local **JSON Server** prototype backed by `mythmap-db.json`. Where Subject Matter Expert (SME) specifications describe planned v1 production behavior (such as bearer token authentication or custom error codes), those details are explicitly labeled as **planned** rather than guaranteed by JSON Server out of the box.

## Base URLs and Format

* **Data format:** JSON (`application/json`)
* **Local base URL (HTTP):** `http://localhost:3000`
* **Proposed production base URL (HTTPS):** `https://api.mythmap.example/v1` *(planned)*
* **API version:** `v1`

## Resources in `mythmap-db.json`

The database includes four linked resources across eight cultural traditions (`greek`, `norse`, `egyptian`, `hindu`, `mesopotamian`, `japanese`, `yoruba`, and `kiche_maya`):

| Resource | Endpoint | What It Represents | Key Fields |
| :--- | :--- | :--- | :--- |
| **Cultures** | `/cultures` | Civilizations and traditions associated with myths | `id`, `name`, `region`, `period`, `description`, `primarySources` |
| **Characters** | `/characters` | Gods, heroes, heroines, kami, orisha, monsters, underworld lords, and other figures | `id`, `name`, `cultureId`, `role`, `domain`, `description`, `aliases` |
| **Myths** | `/myths` | Stories, legends, and narratives | `id`, `title`, `cultureId`, `summary`, `characterIds`, `themes`, `textSource` |
| **Relationships** | `/relationships` | Connections between characters, optionally tied to a myth | `id`, `cultureId`, `sourceCharacterId`, `targetCharacterId`, `relationshipType`, `description`, `mythId` |

## Key Data Conventions

* **Linked identifiers:** `characters` and `myths` link to a culture via `cultureId`. `myths` list participating characters in `characterIds`. `relationships` connect `sourceCharacterId` and `targetCharacterId` within a `cultureId` and may have a `null` `mythId` when not tied to a single myth entry.
* **Alternate names and diacritics:** Characters may include alternative names in `aliases` (for example, `"Inanna"` for Ishtar or `"Midgard Serpent"` for Jörmungandr) and use UTF-8 characters (such as `Ọbàtálá`, `Èṣù`, and `Jörmungandr`).
* **Variant traditions:** Source fields (`primarySources` and `textSource`) note multiple texts, authors, or oral traditions rather than treating a single version as definitive.

## Documentation Navigation

* **Getting Started:**
  * [Quick Start](quick-start.md) — Start JSON Server locally with `mythmap-db.json` and send your first `GET` request.
  * [Authentication & Access Model](authentication.md) — Compare open local JSON Server access with planned v1 Bearer token authentication.
* **Concepts:**
  * [Data Model & Resource Relationships](concepts/data-model.md) — Understand entity links, ID conventions, aliases, and UTF-8 support.
* **Tutorials:**
  * [Filter and Sort Characters by Culture](tutorials/filter-sort-characters.md)
  * [Create, Update, and Delete Records](tutorials/manage-characters-myths.md)
  * [Explore Myths and Character Relationships](tutorials/explore-myths-relationships.md)
* **API Reference:**
  * [REST Operations, Filtering & Errors](reference/conventions-and-errors.md)
  * [Characters Reference (`/characters`)](reference/characters.md)
  * [Myths Reference (`/myths`)](reference/myths.md)
  * [Cultures Reference (`/cultures`)](reference/cultures.md)
  * [Relationships Reference (`/relationships`)](reference/relationships.md)
  