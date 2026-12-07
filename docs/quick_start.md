---
title: Quick start
nav_order: 2
---
# Quick start

Follow this guide to run the MythMap API locally using [JSON Server](https://github.com/typicode/json-server) and send your first `GET` request against `mythmap-db.json`.

## Prerequisites

Before you start, install [Node.js](https://nodejs.org/) (version 18 or later), which includes `npm` and `npx`.

Verify your installation by running the following command in your terminal:

```bash
node --version
```

## 1. Clone the repository

Download the MythMap repository to your local machine and navigate into the project directory:

```bash
git clone https://github.com/<your-username>/mythmap-api.git
cd mythmap-api
```

## 2. Start the local API server

Run JSON Server using `npx` to serve `mythmap-db.json` on port `3000`:

```bash
npx json-server mythmap-db.json
```

When the server starts, your terminal displays the local base URL (`http://localhost:3000`) and lists the four available resources:

* `http://localhost:3000/cultures`
* `http://localhost:3000/characters`
* `http://localhost:3000/myths`
* `http://localhost:3000/relationships`

Leave this terminal window open while you test the API.

## 3. Send your first request

Open a second terminal window and use `curl` to retrieve a character record by ID, or open the URL directly in your web browser:

```bash
curl http://localhost:3000/characters/zeus
```

The API returns a JSON object (`200 OK`) for Zeus:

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

## 4. Filter records by culture

You can filter any collection using query parameters. For example, run the following command to list all Norse mythological figures:

```bash
curl "http://localhost:3000/characters?cultureId=norse"
```

## Next steps

* Review the [Data Model and Resource Relationships](https://ilovelibraries.github.io/mythmap/data_model.html) to learn how `cultureId` and `characterIds` connect records across the database.
* Return to the [MythMap API Overview](https://ilovelibraries.github.io/mythmap/) to browse all available endpoints.
