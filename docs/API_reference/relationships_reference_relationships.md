---
title: Relationships Reference (/relationships)
parent: API Reference
nav_order: 5
---

# Relationships reference (`/relationships`)

The `/relationships` endpoint models familial, adversarial, romantic, and narrative connections between two characters within a cultural tradition.

## Endpoints

* `GET /relationships`—Retrieve a list of all character relationships.
* `GET /relationships/{id}`—Retrieve a single relationship by its slug `id`.
* `POST /relationships`—Create a new relationship record.
* `PUT /relationships/{id}`—Replace an existing relationship record.
* `PATCH /relationships/{id}`—Update one or more fields on an existing relationship record.
* `DELETE /relationships/{id}`—Remove a relationship record.

## Schema fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | string | Yes | Unique lowercase snake_case slug identifier (for example, `"zeus_hera_marriage"`). |
| `cultureId` | string | Yes | Foreign key referencing `/cultures/{id}`. |
| `sourceCharacterId` | string | Yes | Foreign key referencing the primary character in `/characters/{id}`. |
| `targetCharacterId` | string | Yes | Foreign key referencing the related character in `/characters/{id}`. |
| `relationshipType` | string | Yes | Category of connection (for example, `"spouse"`, `"parent"`, `"sibling"`, `"rival"`, `"enemy"`). |
| `description` | string | Yes | Concise explanation of how the two figures are connected. |
| `mythId` | string or `null` | Yes | Foreign key referencing `/myths/{id}` when tied to a specific story, or `null` for general tradition ties. |

## Query parameters

Filter `/relationships` by character, culture, relationship type, or associated myth:

* `cultureId`—Filter relationships by cultural tradition (for example, `/relationships?cultureId=greek`).
* `sourceCharacterId`—Find relationships originating from a character (for example, `/relationships?sourceCharacterId=zeus`).
* `targetCharacterId`—Find relationships targeting a character (for example, `/relationships?targetCharacterId=hera`).
* `relationshipType`—Filter by connection category (for example, `/relationships?relationshipType=parent`).
* `mythId`—Filter relationships linked to a specific myth (for example, `/relationships?mythId=binding_of_fenrir`).

## Example Request and Response

### Request

```bash
curl http://localhost:3000/relationships/zeus_hera_marriage
```

### Response (`200 OK`)

```json
{
  "id": "zeus_hera_marriage",
  "cultureId": "greek",
  "sourceCharacterId": "zeus",
  "targetCharacterId": "hera",
  "relationshipType": "spouse",
  "description": "Zeus and Hera rule Mount Olympus as king and queen of the gods.",
  "mythId": null
}
```
