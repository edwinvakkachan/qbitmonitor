# qbitmonitor

A Node.js service that monitors torrents in qBittorrent and records failure state in MongoDB. When a torrent meets the configured failure conditions, the service can remove it and its files. Deleted audit records are retained for 30 minutes, then cleaned up automatically.

## Requirements

- Node.js
- A qBittorrent instance with Web UI access enabled
- A MongoDB deployment and database

## Setup

1. Install dependencies:

   ```sh
   npm install
   ```

2. Copy `.env.sample` to `.env` and fill in your connection details:

   ```sh
   cp .env.sample .env
   ```

   On Windows PowerShell, use `Copy-Item .env.sample .env`.

3. Set the following environment variables:

   | Variable | Required | Default | Description |
   | --- | --- | --- | --- |
   | `QBIT_URL` | Yes | — | qBittorrent Web UI base URL, such as `http://localhost:8080` |
   | `QBIT_USERNAME` | Yes | — | qBittorrent Web UI username |
   | `QBIT_PASSWORD` | Yes | — | qBittorrent Web UI password |
   | `MONGO_URI` | Yes | — | MongoDB connection string |
   | `MONGO_DB` | Yes | — | MongoDB database name |
   | `MONGO_COLLECTION` | No | `torrent_monitor` | Collection for monitor records |
   | `DATABASE_URL` | No | — | Supabase PostgreSQL direct connection or pooler URL. After a successful qBittorrent deletion, a matching row in `public.magnets` is marked `status = 'deleted'`. |
   | `CHECK_INTERVAL_SECONDS` | No | `30` | Time between monitor cycles |
   | `FAILURE_THRESHOLD_MINUTES` | No | `20` | Continuous failure time before removal |
   | `STALLED_THRESHOLD_MINUTES` | No | value of `FAILURE_THRESHOLD_MINUTES` | Time before removing a genuinely dead stalled torrent |
   | `HTTP_TIMEOUT_SECONDS` | No | `15` | HTTP request timeout |


## Run

```sh
node server.js
```

The service connects to MongoDB and qBittorrent, runs a monitor cycle immediately, then repeats at the configured interval. Logs are written to the console.

## MongoDB cleanup

The monitor stores records for torrents it is tracking. Records marked `deleted: true` have a `deletedAt` timestamp. Each monitor cycle removes those deleted records once they are at least 30 minutes old.
