---
title: Myths Reference (/myths)
parent: API Reference
nav_order: 3
---

# Myths reference (`/myths`)

The `/myths` endpoint provides access to mythological narratives, creation accounts, quests, and legends linked to specific cultures and participating characters.

## Endpoints

* `GET /myths`—Retrieve a list of all myths.
* `GET /myths/{id}`—Retrieve a single myth by its slug `id`.
* `POST /myths`—Create a new myth record.
* `PUT /myths/{id}`—Replace an existing myth record.
* `PATCH /myths/{id}`—Update one or more fields on an existing myth record.
* `DELETE /myths/{id}`—Remove a myth record.

## Schema fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | string | Yes | Unique lowercase snake_case slug identifier (for example, `"binding_of_fenrir"`). |
| `title` | string | Yes | Narrative title in UTF-8. |
| `cultureId` | string | Yes | Foreign key referencing `/cultures/{id}`. |
| `summary` | string | Yes | Concise overview of the plot and mythological significance. |
| `characterIds` | array of strings | Yes | List of participating character `id` slugs referencing `/characters/{id}`. |
| `themes` | array of strings | Yes | Recurring motifs or concepts (for example, `["Fate", "Sacrifice", "Betrayal"]`). |
| `textSource` | string | Yes | Classical text, translation, or oral tradition documenting the narrative. |

## Query parameters

Filter `/myths` using top-level scalar fields or JSON Server sorting parameters:

* `cultureId`—Filter myths by cultural tradition (for example, `/myths?cultureId=norse`).
* `title`—Filter by exact myth title.
* `_sort` and `_limit`—Sort or limit results (for example, `/myths?cultureId=greek&_sort=title`).

## Example request and response

### Request

```bash
curl http://localhost:3000/myths/binding_of_fenrir
```

### Response (`200 OK`)

```json
{
  "id": "binding_of_fenrir",
  "title": "The Binding of Fenrir",
  "cultureId": "norse",
  "summary": "Fearing prophecies of destruction at Ragnarök, the Aesir gods bind the monstrous wolf Fenrir with the magical ribbon Gleipnir, costing Tyr his right hand.",
  "characterIds": [
    "fenrir",
    "tyr",
    "odin"
  ],
  "themes": [
    "Fate",
    "Sacrifice",
    "Deception"
  ],
  "textSource": "Prose Edda (Gylfaginning)"
}
```
