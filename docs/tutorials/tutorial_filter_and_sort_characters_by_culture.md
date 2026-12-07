---
title: Filter and sort characters by culture
parent: Tutorials
nav_order: 1
---

# Filter and sort characters by culture

In this tutorial, you query the `/characters` endpoint to filter mythological figures by cultural tradition, narrow results by role, and sort the output alphabetically.

## Before you begin

* Start the local JSON Server using `npx json-server mythmap-db.json` so the API is running at `http://localhost:3000`.
* Open a terminal window to run `curl` commands, or test the URLs directly in your web browser.

## 1. Filter characters by `cultureId`

Every record in `/characters` includes a `cultureId` field that links the figure to one of the eight cultural traditions (`greek`, `norse`, `egyptian`, `hindu`, `mesopotamian`, `japanese`, `yoruba`, or `kiche_maya`).

Append `?cultureId=<id>` to `/characters` to return only figures from a single tradition. For example, retrieve all Norse characters:

```bash
curl "http://localhost:3000/characters?cultureId=norse"
```

The API returns a JSON array (`200 OK`) containing matching records such as `odin`, `thor`, `loki`, `fenrir`, and `jormungandr`.

## 2. Combine multiple query filters

You can chain multiple query parameters with `&` to narrow your results further. For example, retrieve all Greek deities whose `role` is `"God"`:

```bash
curl "http://localhost:3000/characters?cultureId=greek&role=God"
```

## 3. Sort filtered results

JSON Server supports sorting through the `_sort` query parameter. Pass a field name such as `name` or `id` to sort matching characters alphabetically:

```bash
curl "http://localhost:3000/characters?cultureId=egyptian&_sort=name"
```

To sort in reverse alphabetical order, prefix the field name with a hyphen (`-`) or use `_order=desc` depending on your JSON Server version:

```bash
curl "http://localhost:3000/characters?cultureId=egyptian&_sort=-name"
```

## 4. Limit and paginate results

When building a user interface or inspecting a subset of records, use `_limit` (or `_per_page` in JSON Server v1) to cap the number of returned items:

```bash
curl "http://localhost:3000/characters?cultureId=greek&_limit=3"
```

## Next steps

* Continue to [Create, Update, and Delete Records](https://ilovelibraries.github.io/mythmap/manage-characters-myths.md) to practice `POST`, `PATCH`, and `DELETE` requests.
* Review the [Data Model and Resource Relationships](https://ilovelibraries.github.io/mythmap/data_model.html) for a full list of supported `cultureId` slugs.
