# MythMap API Overview

The **MythMap API** is a REST API providing structured mythology data—including cultural traditions, mythological figures, stories/myths, and character relationships—for students, teachers, researchers, mythology enthusiasts, and educational application developers.

> **Prototype vs. Planned v1 Note:** This documentation covers the local **JSON Server** prototype backed by `mythmap-db.json`. Where the Subject Matter Expert (SME) notes describe planned v1 production behavior (such as bearer token authentication or custom error codes), those details are explicitly labeled as **planned** rather than guaranteed by JSON Server out of the box.

## Base URLs and Format

* **Data format:** JSON (`application/json`)
* **Local base URL (HTTP):** `http://localhost:3000`
* **Proposed production base URL (HTTPS):** `https://api.mythmap.example/v1` (planned)
* **API version:** `v1`

## Resources in `mythmap-db.json`

The database currently includes four linked resources across eight cultural traditions (`greek`, `norse`, `egyptian`, `hindu`, `mesopotamian`, `japanese`, `yoruba`, and `kiche_maya`)[cite: 3]:

| Resource | Endpoint | What It Represents | Key Fields |
| :--- | :--- | :--- | :--- |
| **Cultures** | `/cultures` | Civilizations and traditions associated with myths | `id`, `name`, `region`, `period`, `description`, `primarySources`[cite: 3] |
| **Characters** | `/characters` | Gods, heroes, heroines, kami, orisha, monsters, underworld lords, and other figures | `id`, `name`, `cultureId`, `role`, `domain`, `description`, `aliases`[cite: 3] |
| **Myths** | `/myths` | Stories, legends, and narratives | `id`, `title`, `cultureId`, `summary`, `characterIds`, `themes`, `textSource`[cite: 3] |
| **Relationships** | `/relationships` | Connections between characters, optionally tied to a myth | `id`, `cultureId`, `sourceCharacterId`, `targetCharacterId`, `relationshipType`, `description`, `mythId`[cite: 3] |

## Key Data Conventions to Know

* **Linked identifiers:** `characters` and `myths` link to a culture via `cultureId`. `myths` list participating characters in `characterIds`. `relationships` connect `sourceCharacterId` and `targetCharacterId` within a `cultureId` and may have a `null` `mythId` when not tied to a single myth entry[cite: 3].
* **Alternate names and diacritics:** Characters may include alternative names in `aliases` (for example, `"Inanna"` for Ishtar or `"Midgard Serpent"` for Jörmungandr) and use UTF-8 characters (such as `Ọbàtálá`, `Èṣù`, and `Jörmungandr`)[cite: 3].
* **Variant traditions:** Source fields (`primarySources` and `textSource`) often note multiple texts, authors, or oral traditions rather than a single authoritative version[cite: 3].

## Where to Go Next

* **Quick Start:** Start JSON Server locally with `mythmap-db.json` and send your first `GET` request[cite: 3].
* **Tutorials:** Follow step-by-step guides to filter and sort characters, explore myths and relationships, and create or update records.
* **API Reference:** Look up endpoints, query parameters (`cultureId`, `role`, `name`, `_sort`, `_page`, `_per_page`), status codes, and full JSON schemas.
