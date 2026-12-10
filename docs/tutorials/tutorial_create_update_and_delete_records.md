---
title: Create, update, and delete records
parent: Tutorials
nav_order: 2
---

# Create, update, and delete records

Because the MythMap prototype runs on JSON Server, you can create, modify, and delete records in `mythmap-db.json` using standard HTTP methods (`POST`, `PATCH`, `PUT`, and `DELETE`) without authentication.

## Query parameters

**None.** Write operations (`POST`, `PATCH`, `PUT`, and `DELETE`) do not use URL query parameters (`?key=value`). Instead:

* **Record targeting** uses a **path parameter** at the end of the URL (`/characters/{id}`).
* **Record data** is sent inside a **JSON request body** (`-d '{...}'`).

## Before you begin

* Confirm that `npx json-server mythmap-db.json` is running at `http://localhost:3000`.
* Back up `mythmap-db.json` if you want to restore the original dataset after testing write operations.

## 1. Create a new character with `POST`

Send a `POST` request to `/characters` with a `Content-Type: application/json` header and a JSON request body. Include a lowercase slug `id` and a valid `cultureId`:

```bash
curl -X POST http://localhost:3000/characters \
  -H "Content-Type: application/json" \
  -d '{
    "id": "persephone",
    "name": "Persephone",
    "cultureId": "greek",
    "role": "Goddess",
    "domain": [
      "Spring",
      "Underworld",
      "Vegetation"
    ],
    "description": "Queen of the Underworld and daughter of Zeus and Demeter.",
    "aliases": [
      "Kore",
      "Proserpina"
    ]
  }'
```

JSON Server writes the record to `mythmap-db.json` and returns `201 Created` along with the saved JSON object.

## 2. Update specific fields with `PATCH`

Use `PATCH` to modify one or more fields on an existing record without replacing the entire object. Include the record `id` in the URL path (for example, `/characters/persephone`):

```bash
curl -X PATCH http://localhost:3000/characters/persephone \
  -H "Content-Type: application/json" \
  -d '{
    "aliases": [
      "Kore",
      "Proserpina",
      "Despoina"
    ]
  }'
```

The server returns `200 OK` with the updated character record.

## 3. Replace an entire record with `PUT`

If you want to overwrite every field on an existing record, send a `PUT` request to `/characters/{id}` containing the complete JSON object:

```bash
curl -X PUT http://localhost:3000/characters/persephone \
  -H "Content-Type: application/json" \
  -d '{
    "id": "persephone",
    "name": "Persephone",
    "cultureId": "greek",
    "role": "Queen of the Underworld",
    "domain": [
      "Underworld",
      "Spring"
    ],
    "description": "Co-ruler of the Underworld alongside Hades.",
    "aliases": [
      "Kore"
    ]
  }'
```

## 4. Delete a record with `DELETE`

Remove a test record by sending a `DELETE` request to its resource path (`/characters/{id}`):

```bash
curl -X DELETE http://localhost:3000/characters/persephone
```

JSON Server removes the entry from `mythmap-db.json` and returns `200 OK` (or `204 No Content`). Verify the deletion by requesting `http://localhost:3000/characters/persephone`, which now returns `404 Not Found`.

## Next steps

* Proceed to [Explore Myths and Character Relationships](https://ilovelibraries.github.io/mythmap/tutorials/tutorial_explore_myths_and_character_relationships.html) to trace connections across `/myths` and `/relationships`.
* Return to the [MythMap API Overview](https://ilovelibraries.github.io/mythmap/) to review all four resources.
