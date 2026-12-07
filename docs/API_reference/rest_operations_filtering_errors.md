---
title: REST Operations, Filtering & Errors
parent: API Reference
nav_order: 1
---

# REST operations, filtering, & errors

The MythMap API runs on **JSON Server** backed by `mythmap-db.json` at `http://localhost:3000`. All endpoints accept and return JSON (`application/json`) and require no authentication.

## Supported HTTP methods

Every collection resource (`/cultures`, `/characters`, `/myths`, and `/relationships`) supports standard REST operations:

| Method | Endpoint Pattern | Action | Typical Status Code |
| :--- | :--- | :--- | :--- |
| `GET` | `/{resource}` | Retrieve all records in a collection (supports query parameters) | `200 OK` |
| `GET` | `/{resource}/{id}` | Retrieve a single record by its slug `id` | `200 OK` |
| `POST` | `/{resource}` | Create a new record (requires `Content-Type: application/json`) | `201 Created` |
| `PUT` | `/{resource}/{id}` | Replace an entire existing record | `200 OK` |
| `PATCH` | `/{resource}/{id}` | Update specific fields on an existing record | `200 OK` |
| `DELETE` | `/{resource}/{id}` | Delete a record by its slug `id` | `200 OK` or `204 No Content` |

## Query parameters for filtering, sorting, and pagination

Append query parameters to any collection `GET` request to filter or shape the returned array:

| Parameter | Example | Description |
| :--- | :--- | :--- |
| `{field}={value}` | `/characters?cultureId=greek` | Filters records where the field exactly matches the given value. Combine multiple filters with `&`. |
| `_sort={field}` | `/characters?_sort=name` | Sorts results by the specified field. Prefix with `-` (for example, `_sort=-name`) or append `&_order=desc` to sort in descending order. |
| `_limit={number}` | `/myths?_limit=5` | Caps the maximum number of items returned in the response array. |
| `_page={number}` | `/characters?_page=2&_limit=5` | Returns a specific page of results when combined with `_limit` (or `_per_page` in newer JSON Server releases). |

## HTTP status codes and error responses

JSON Server uses standard HTTP status codes to indicate whether a request succeeded or failed:

| Status Code | Meaning | Common Cause in MythMap API |
| :--- | :--- | :--- |
| `200 OK` | Request succeeded | Returned for successful `GET`, `PUT`, `PATCH`, and `DELETE` requests. |
| `201 Created` | Resource created | Returned after a successful `POST` request writes a new record to `mythmap-db.json`. |
| `404 Not Found` | Resource does not exist | The requested endpoint path is invalid or no record matches `{id}` (for example, `/characters/unknown_id`). Returns an empty JSON object (`{}`). |
| `500 Internal Server Error` | Server or JSON parsing error | Malformed JSON syntax in a `POST`, `PUT`, or `PATCH` request body, or a syntax error in `mythmap-db.json`. |

## Request header requirements

For `POST`, `PUT`, and `PATCH` requests, include the JSON content-type header so JSON Server parses the request body into `mythmap-db.json`:

```http
Content-Type: application/json
```
