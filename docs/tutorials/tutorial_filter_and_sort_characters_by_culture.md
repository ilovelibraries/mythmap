---
title: Filter and sort characters by culture
parent: Tutorials
nav_order: 1
---

# Filter and sort characters by culture

In this tutorial, you query the `/characters` endpoint to filter mythological figures by cultural tradition, narrow results by role, and sort or limit the output.

## Query parameters

Append these URL options to the end of `GET http://localhost:3000/characters` starting with `?`, and separate multiple options with `&`:

| Parameter | Example | Purpose |
| :--- | :--- | :--- |
| `cultureId` | `?cultureId=norse` | Filters characters to a specific cultural tradition (`greek`, `norse`, `egyptian`, `hindu`, `mesopotamian`, `japanese`, `yoruba`, or `kiche_maya`). |
| `role` | `?role=God` | Filters characters by their mythological role or title. |
| `_sort` | `?_sort=name` | Sorts matching results ascending by a field name (such as `name` or `id`). Prefix with `-` (`_sort=-name`) to sort descending. |
| `_order` | `?_order=desc` | Sets sort direction (`asc` or `desc`) when paired with `_sort` in older JSON Server versions. |
| `_limit` | `?_limit=3` | Caps the maximum number of returned records. |
| `_per_page` | `?_per_page=3` | Caps returned records per page (JSON Server v1 syntax). |

## Before you begin

* Start the local JSON Server using `npx json-server mythmap-db.json` so the API is running at `http://localhost:3000`.
* Open a terminal window to run `curl` commands, or test the URLs directly in your web browser.

## 1. Filter characters by `cultureId`

Every record in `/characters` includes a `cultureId` field that links the figure to one of the eight cultural traditions. Append `?cultureId=<id>` to `/characters` to return only figures from a single tradition:

```bash
curl "http://localhost:3000/characters?cultureId=norse"
```
