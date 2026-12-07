---
title: Characters Reference (/characters)
parent: API Reference
nav_order: 2
---

# Characters reference (`/characters`)

The `/characters` endpoint provides access to mythological deities, heroes, heroines, kami, orisha, monsters, underworld rulers, and other figures across all eight cultural traditions in `mythmap-db.json`.

## Endpoints

* `GET /characters`—Retrieve a list of all characters.
* `GET /characters/{id}`—Retrieve a single character by its slug `id`.
* `POST /characters`—Create a new character record.
* `PUT /characters/{id}`—Replace an existing character record.
* `PATCH /characters/{id}`—Update one or more fields on an existing character record.
* `DELETE /characters/{id}`—Remove a character record.

## Schema fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | string | Yes | Unique lowercase ASCII slug identifier (for example, `"zeus"`, `"jormungandr"`). |
| `name` | string | Yes | Primary display name in UTF-8 (for example, `"Ọbàtálá"`, `"Jörmungandr"`). |
| `cultureId` | string | Yes | Foreign key referencing `/cultures/{id}` (for example, `"greek"`, `"yoruba"`). |
| `role` | string | Yes | Archetype or title within the tradition (for example, `"King of the Gods"`, `"Trickster"`, `"Hero"`). |
| `domain` | array of strings | Yes | Spheres of influence, attributes, or associations (for example, `["Sky", "Thunder"]`). |
| `description` | string | Yes | Concise summary of the figure's significance and attributes. |
| `aliases` | array of strings | Yes | Alternative names, epithets, or variant spellings. Use `[]` if none exist. |

## Query parameters

Filter `/characters` by appending any schema field as a query parameter:

* `cultureId` — Filter by cultural tradition (for example, `/characters?cultureId=norse`).
* `role` — Filter by character role (for example, `/characters?role=Goddess`).
* `name` — Filter by exact UTF-8 display name (for example, `/characters?name=Thor`).
* `_sort` and `_limit` — Sort or cap returned results (for example, `/characters?cultureId=greek&_sort=name&_limit=5`).

## Example request and response

### Request

```bash
curl http://localhost:3000/characters/zeus
```

### Response (`200 OK`)

```json
{
  "id": "zeus",
  "name": "Zeus",
  "cultureId": "greek",
  "role": "King of the Gods",
  "domain": [
    "Sky",
    "Thunder",
    "Lightning",
    "Justice"
  ],
  "description": "Ruler of Mount Olympus and supreme deity of the Greek pantheon.",
  "aliases": [
    "Jupiter",
    "Dias"
  ]
}
```
