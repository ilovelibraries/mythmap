---
title: Cultures Reference (/cultures)
parent: API Reference
nav_order: 4
---

# Cultures reference (`/cultures`)

The `/cultures` endpoint defines the eight civilizations and mythological traditions represented in `mythmap-db.json`: `greek`, `norse`, `egyptian`, `hindu`, `mesopotamian`, `japanese`, `yoruba`, and `kiche_maya`.

## Endpoints

* `GET /cultures`—Retrieve all eight cultural traditions.
* `GET /cultures/{id}`—Retrieve a single culture by its slug `id`.
* `POST /cultures`—Create a new culture record.
* `PUT /cultures/{id}`—Replace an existing culture record.
* `PATCH /cultures/{id}`—Update one or more fields on an existing culture record.
* `DELETE /cultures/{id}`—Remove a culture record.

## Schema fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | string | Yes | Unique lowercase slug identifier (for example, `"norse"`, `"kiche_maya"`). |
| `name` | string | Yes | Display name of the culture or tradition in UTF-8 (for example, `"K'iche' Maya"`). |
| `region` | string | Yes | Geographic area associated with the tradition (for example, `"Scandinavia and Northern Europe"`). |
| `period` | string | Yes | Historical timeframe or era of primary attestation. |
| `description` | string | Yes | Overview of the tradition's cosmology, pantheon structure, and cultural context. |
| `primarySources` | array of strings | Yes | Foundational texts, codices, inscriptions, or oral traditions. |

## Query parameters

* `region`—Filter by exact `region` string.
* `name`—Filter by exact `name` string.
* `_sort` and `_limit`—Sort or cap results (for example, `/cultures?_sort=name`).

## Example request and response

### Request

```bash
curl http://localhost:3000/cultures/norse
```

### Response (`200 OK`)

```json
{
  "id": "norse",
  "name": "Norse",
  "region": "Scandinavia and Northern Europe",
  "period": "Viking Age (c. 793–1066 CE) and earlier Germanic traditions",
  "description": "Mythological tradition of the North Germanic peoples featuring the Aesir and Vanir deities, nine realms connected by Yggdrasil, and the prophecy of Ragnarök.",
  "primarySources": [
    "Poetic Edda",
    "Prose Edda"
  ]
}
```
