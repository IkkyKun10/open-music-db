<div align="center">

# 🎵 OpenMusic API (`open-music-db`)

**A scalable, production-ready RESTful Music Database & Playlist Management API built with Hapi.js, PostgreSQL, Redis, and RabbitMQ.**

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Hapi.js](https://img.shields.io/badge/Hapi.js-20.1-orange?style=for-the-badge&logo=hapi&logoColor=white)](https://hapi.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Latest-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-Caching-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3.10-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Code Style](https://img.shields.io/badge/Code%20Style-StandardJS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://standardjs.com/)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue?style=for-the-badge)](https://opensource.org/licenses/ISC)

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Database Schema (ERD)](#-database-schema-erd)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Reference](#-api-reference)
- [Error Handling](#-error-handling)
- [License](#-license)

---

## 🌟 Overview

**OpenMusic API** is a modular backend service designed to power music streaming and catalog management applications. It follows a clean plugin-based architecture using **Hapi.js**, enforces strict schema validation with **Joi**, secures user sessions via **JWT access & refresh tokens**, accelerates read-heavy endpoints with **Redis** caching, and offloads playlist export jobs asynchronously using **RabbitMQ**.

---

## ✨ Key Features

- **Albums & Songs Management**: Full CRUD operations for albums and tracks, including query filtering by `title` and `performer` on `/songs` and nested song listings on `/albums/{id}`.
- **JWT Authentication & Session Lifecycle**: Secure password hashing with `bcrypt`, short-lived access tokens, and persistent refresh tokens stored in PostgreSQL for token rotation and logout.
- **Collaborative Playlists**: Users can create playlists, add/remove songs, and invite collaborators with role-verified access control (owner vs. collaborator permissions).
- **Playlist Activity Audit Log**: Automatically records every `add` and `delete` song action in a playlist with timestamps and user attribution.
- **Redis Caching (`X-Data-Source: cache`)**: High-frequency endpoints like album likes (`GET /albums/{id}/likes`), songs, and playlists are cached in Redis and automatically invalidated on writes.
- **Album Cover Art Uploads**: Multipart image upload (`maxBytes: 512000`, validated MIME types via `@hapi/inert`) served statically at `/assets/{params*}`.
- **Asynchronous Playlist Export**: Publishes playlist export requests (`export:songsInPlaylist`) to a **RabbitMQ** message queue for decoupled email delivery.
- **Containerized Infrastructure**: Ready-to-run `docker-compose.yml` provisioning PostgreSQL, Adminer, Redis, and RabbitMQ.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    Client["Client / Postman / Frontend"]

    subgraph API["Hapi.js REST API Server"]
        Auth["JWT Auth & Joi Validation"]
        Handlers["Plugin Handlers & Services"]
    end

    PG[("PostgreSQL\nPrimary Data & Migrations")]
    Redis[("Redis\nCache Layer")]
    RMQ[["RabbitMQ\nexport:songsInPlaylist Queue"]]
    FS[("Local Storage\nsrc/api/uploads/assets/images")]
    Worker["External Consumer Worker\n(Email / Nodemailer)"]

    Client -->|"HTTP / REST + Bearer JWT"| Auth
    Auth --> Handlers
    Handlers -->|"pg Pool"| PG
    Handlers <-->|"Cache Read / Invalidate"| Redis
    Handlers -->|"Publish Message"| RMQ
    Handlers -->|"Stream Write & Static Serve"| FS
    RMQ -->|"Consume"| Worker
```

---

## 🛠 Tech Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Runtime & Framework** | Node.js, `@hapi/hapi` | Modular plugin-based REST API server |
| **Database & Migrations** | PostgreSQL (`pg`), `node-pg-migrate` | Relational persistence & versioned schema migrations |
| **Caching** | Redis (`redis`) | Read-through caching & automatic cache invalidation |
| **Message Broker** | RabbitMQ (`amqplib`) | Asynchronous job queueing for playlist exports |
| **Authentication & Security** | `@hapi/jwt`, `bcrypt` | Stateless JWT verification & password hashing |
| **Validation & File Handling** | `joi`, `@hapi/inert` | Payload/header validation & multipart/static file serving |
| **Tooling & Style** | `nodemon`, `standard`, `dotenv`, `nanoid` | Dev hot-reload, StandardJS linting, env config, unique IDs |

---

## 🗄 Database Schema (ERD)

```mermaid
erDiagram
    albums {
        VARCHAR(50) id PK
        TEXT name
        INTEGER year
        TEXT cover_url
    }
    songs {
        VARCHAR(50) id PK
        TEXT title
        INTEGER year
        TEXT performer
        TEXT genre
        INTEGER duration
        VARCHAR(50) album_id FK
    }
    users {
        VARCHAR(50) id PK
        VARCHAR(50) username UK
        TEXT password
        TEXT fullname
    }
    authentications {
        TEXT token
    }
    playlists {
        VARCHAR(50) id PK
        TEXT name
        VARCHAR(50) owner FK
    }
    playlists_songs {
        VARCHAR(50) id PK
        VARCHAR(50) song_id FK
        VARCHAR(50) playlist_id FK
    }
    collaborations {
        VARCHAR(50) id PK
        VARCHAR(50) playlist_id FK
        VARCHAR(50) user_id FK
    }
    playlist_activities {
        VARCHAR(50) id PK
        VARCHAR(50) playlist_id FK
        VARCHAR(50) song_id FK
        VARCHAR(50) user_id FK
        VARCHAR(30) action
        TIMESTAMP time
    }
    user_album_likes {
        VARCHAR(50) id PK
        VARCHAR(50) user_id FK
        VARCHAR(50) album_id FK
    }

    albums ||--o{ songs : "contains"
    users ||--o{ playlists : "owns"
    playlists ||--o{ playlists_songs : "includes"
    songs ||--o{ playlists_songs : "added to"
    playlists ||--o{ collaborations : "shared via"
    users ||--o{ collaborations : "collaborates on"
    playlists ||--o{ playlist_activities : "logs"
    songs ||--o{ playlist_activities : "referenced in"
    users ||--o{ playlist_activities : "performed by"
    users ||--o{ user_album_likes : "likes"
    albums ||--o{ user_album_likes : "liked by"
```

---

## 📂 Project Structure

<details>
<summary><strong>Click to expand repository directory tree</strong></summary>

```text
open-music-db/
├── docker-compose.yml              # PostgreSQL, Adminer, Redis, and RabbitMQ services
├── package.json                    # Dependencies & npm scripts
├── migrations/                     # node-pg-migrate schema migration files
│   ├── 1687688290422_create-table-albums.js
│   ├── 1687688320763_create-table-songs.js
│   ├── 1688892461030_create-table-users.js
│   ├── 1688896660583_create-table-authentications.js
│   ├── 1688984208009_create-table-playlists.js
│   ├── 1688984243860_create-table-playlists-songs.js
│   ├── 1688990957793_create-collaborations-table.js
│   ├── 1689256163953_create-table-playlist-activities.js
│   ├── 1689888948109_create-table-user-album-likes.js
│   └── 1690126999585_add-column-cover-url-to-table-albums.js
└── src/
    ├── server.js                   # Hapi server bootstrap, JWT strategy & plugin registration
    ├── api/                        # Route definitions & request handlers per domain
    │   ├── activities/
    │   ├── albums/
    │   ├── authentications/
    │   ├── collab/
    │   ├── exports/
    │   ├── likes/
    │   ├── playlists/
    │   ├── songs/
    │   ├── uploads/
    │   └── users/
    ├── exceptions/                 # Custom error hierarchy (ClientError, NotFoundError, etc.)
    ├── service/
    │   ├── postgres/               # PostgreSQL, Redis, RabbitMQ & Storage services
    │   └── tokenize/               # JWT TokenManager
    ├── utils/                      # Environment config & response mappers
    └── validator/                  # Joi validation schemas
```

</details>

---

## 🚀 Getting Started

### 1. Prerequisites

- **Node.js** `>= 18.x` & **npm**
- **Docker** & **Docker Compose** (or local PostgreSQL, Redis, and RabbitMQ instances)

### 2. Clone & Install Dependencies

```bash
git clone https://github.com/IkkyKun10/open-music-db.git
cd open-music-db
npm install
```

### 3. Start Infrastructure Services (Docker)

The included `docker-compose.yml` spins up **PostgreSQL** (`5432`), **Adminer** (`8090`), **Redis** (`6379`), and **RabbitMQ** (`5672` / Management UI `15672`):

```bash
docker compose up -d
```

> [!NOTE]
> The default PostgreSQL credentials in `docker-compose.yml` are `POSTGRES_USER=developer` and `POSTGRES_PASSWORD=supersecretpassword`. Create a database (e.g., `openmusic`) via Adminer at `http://localhost:8090` or `psql` before running migrations.

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Server Configuration
HOST=localhost
PORT=5000

# PostgreSQL Configuration (used by pg & node-pg-migrate)
PGUSER=developer
PGHOST=localhost
PGPASSWORD=supersecretpassword
PGDATABASE=openmusic
PGPORT=5432

# JWT Configuration
ACCESS_TOKEN_KEY=your_super_secret_access_token_key
REFRESH_TOKEN_KEY=your_super_secret_refresh_token_key
ACCESS_TOKEN_AGE=1800

# Redis & RabbitMQ
REDIS_SERVER=localhost
RABBITMQ_SERVER=amqp://localhost
```

> [!IMPORTANT]
> Make sure `ACCESS_TOKEN_KEY` and `REFRESH_TOKEN_KEY` are strong, unique secrets. `ACCESS_TOKEN_AGE` is measured in seconds (e.g., `1800` = 30 minutes).

### 5. Run Database Migrations & Start Server

```bash
# Apply all PostgreSQL migrations
npm run migrate up

# Start the development server with nodemon
npm run start-dev
```

Once running, the server logs: `Server listening on http://localhost:5000`.

---

## 📚 API Reference

> [!TIP]
> Protected routes require the `Authorization: Bearer <accessToken>` header. All endpoints return JSON with `"status": "success"` on `2xx` responses.

<details>
<summary><strong>👤 Users — <code>/users</code></strong></summary>

#### `POST /users` — Register a new user
- **Auth**: None
- **Payload**:
```json
{
  "username": "dicoding",
  "password": "secretpassword",
  "fullname": "Dicoding Indonesia"
}
```
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "data": {
    "userId": "user-xxxxxxxxxxxxxxxx"
  }
}
```

#### `GET /users/{id}` — Get user by ID
- **Auth**: None
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "user": {
      "id": "user-xxxxxxxxxxxxxxxx",
      "username": "dicoding",
      "fullname": "Dicoding Indonesia"
    }
  }
}
```

#### `GET /users?username={username}` — Search users by username
- **Auth**: None
- **Query Params**: `username` (optional string)
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "users": [
      {
        "id": "user-xxxxxxxxxxxxxxxx",
        "username": "dicoding",
        "fullname": "Dicoding Indonesia"
      }
    ]
  }
}
```

</details>

<details>
<summary><strong>🔐 Authentications — <code>/authentications</code></strong></summary>

#### `POST /authentications` — Login (obtain access & refresh tokens)
- **Auth**: None
- **Payload**:
```json
{
  "username": "dicoding",
  "password": "secretpassword"
}
```
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "message": "Authentication berhasil ditambahkan",
  "data": {
    "accessToken": "<jwt_access_token>",
    "refreshToken": "<jwt_refresh_token>"
  }
}
```

#### `PUT /authentications` — Refresh access token
- **Auth**: None
- **Payload**:
```json
{
  "refreshToken": "<jwt_refresh_token>"
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Access token berhasil diperbaharui",
  "data": {
    "accessToken": "<new_jwt_access_token>"
  }
}
```

#### `DELETE /authentications` — Logout (revoke refresh token)
- **Auth**: None
- **Payload**:
```json
{
  "refreshToken": "<jwt_refresh_token>"
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Refresh token berhasil dihapus"
}
```

</details>

<details>
<summary><strong>💿 Albums — <code>/albums</code></strong></summary>

#### `POST /albums` — Create an album
- **Auth**: None
- **Payload**:
```json
{
  "name": "Viva la Vida",
  "year": 2008
}
```
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "message": "Album berhasil ditambahkan",
  "data": {
    "albumId": "album-xxxxxxxxxxxxxxxx"
  }
}
```

#### `GET /albums` — Get all albums
- **Auth**: None
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "albums": [
      {
        "id": "album-xxxxxxxxxxxxxxxx",
        "name": "Viva la Vida",
        "year": 2008
      }
    ]
  }
}
```

#### `GET /albums/{id}` — Get album details & its songs
- **Auth**: None
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "album": {
      "id": "album-xxxxxxxxxxxxxxxx",
      "name": "Viva la Vida",
      "year": 2008,
      "coverUrl": "http://localhost:5000/assets/images/cover.jpg",
      "songs": [
        {
          "id": "song-xxxxxxxxxxxxxxxx",
          "title": "Viva La Vida",
          "performer": "Coldplay"
        }
      ]
    }
  }
}
```

#### `PUT /albums/{id}` — Update an album
- **Auth**: None
- **Payload**:
```json
{
  "name": "Viva la Vida or Death and All His Friends",
  "year": 2008
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Album berhasil diperbaharui"
}
```

#### `DELETE /albums/{id}` — Delete an album
- **Auth**: None
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Album berhasil dihapus"
}
```

</details>

<details>
<summary><strong>🎶 Songs — <code>/songs</code></strong></summary>

#### `POST /songs` — Add a song
- **Auth**: None
- **Payload** (`duration` and `albumId` are optional):
```json
{
  "title": "Life in Technicolor",
  "year": 2008,
  "genre": "Alternative Rock",
  "performer": "Coldplay",
  "duration": 150,
  "albumId": "album-xxxxxxxxxxxxxxxx"
}
```
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "data": {
    "songId": "song-xxxxxxxxxxxxxxxx"
  }
}
```

#### `GET /songs` — List / search songs
- **Auth**: None
- **Query Params**: `title` (optional), `performer` (optional)
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "songs": [
      {
        "id": "song-xxxxxxxxxxxxxxxx",
        "title": "Life in Technicolor",
        "performer": "Coldplay"
      }
    ]
  }
}
```

#### `GET /songs/{id}` — Get song by ID
- **Auth**: None
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "song": {
      "id": "song-xxxxxxxxxxxxxxxx",
      "title": "Life in Technicolor",
      "year": 2008,
      "performer": "Coldplay",
      "genre": "Alternative Rock",
      "duration": 150,
      "albumId": "album-xxxxxxxxxxxxxxxx"
    }
  }
}
```

#### `PUT /songs/{id}` — Update a song
- **Auth**: None
- **Payload**: Same schema as `POST /songs`
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Lagu berhasil diperbaharui"
}
```

#### `DELETE /songs/{id}` — Delete a song
- **Auth**: None
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Lagu berhasil dihapus"
}
```

</details>

<details>
<summary><strong>📻 Playlists — <code>/playlists</code></strong></summary>

#### `POST /playlists` — Create a playlist
- **Auth**: Bearer JWT (`albumsongapp_jwt`)
- **Payload**:
```json
{
  "name": "Late Night Coding"
}
```
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "message": "Succes menambahkan playlist",
  "data": {
    "playlistId": "playlist-xxxxxxxxxxxxxxxx"
  }
}
```

#### `GET /playlists` — Get owned & collaborated playlists
- **Auth**: Bearer JWT
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "playlists": [
      {
        "id": "playlist-xxxxxxxxxxxxxxxx",
        "name": "Late Night Coding",
        "username": "dicoding"
      }
    ]
  }
}
```

#### `DELETE /playlists/{id}` — Delete a playlist (Owner only)
- **Auth**: Bearer JWT
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Berhasil menghapus playlist"
}
```

#### `POST /playlists/{id}/songs` — Add a song to a playlist
- **Auth**: Bearer JWT (Owner or Collaborator)
- **Payload**:
```json
{
  "songId": "song-xxxxxxxxxxxxxxxx"
}
```
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "message": "Lagu berhasil ditambah ke playlist"
}
```

#### `GET /playlists/{id}/songs` — Get songs in a playlist
- **Auth**: Bearer JWT (Owner or Collaborator)
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "playlist": {
      "id": "playlist-xxxxxxxxxxxxxxxx",
      "name": "Late Night Coding",
      "username": "dicoding",
      "songs": [
        {
          "id": "song-xxxxxxxxxxxxxxxx",
          "title": "Life in Technicolor",
          "performer": "Coldplay"
        }
      ]
    }
  }
}
```

#### `DELETE /playlists/{id}/songs` — Remove a song from a playlist
- **Auth**: Bearer JWT (Owner or Collaborator)
- **Payload**:
```json
{
  "songId": "song-xxxxxxxxxxxxxxxx"
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Berhasil menghapus lagu dari playlist"
}
```

</details>

<details>
<summary><strong>🤝 Collaborations — <code>/collaborations</code></strong></summary>

#### `POST /collaborations` — Add a collaborator to a playlist (Owner only)
- **Auth**: Bearer JWT
- **Payload**:
```json
{
  "playlistId": "playlist-xxxxxxxxxxxxxxxx",
  "userId": "user-yyyyyyyyyyyyyyyy"
}
```
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "message": "Collaborasi ditambahkan",
  "data": {
    "collaborationId": "collab-xxxxxxxxxxxxxxxx"
  }
}
```

#### `DELETE /collaborations` — Remove a collaborator from a playlist (Owner only)
- **Auth**: Bearer JWT
- **Payload**:
```json
{
  "playlistId": "playlist-xxxxxxxxxxxxxxxx",
  "userId": "user-yyyyyyyyyyyyyyyy"
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Collaborator dihapus"
}
```

</details>

<details>
<summary><strong>📜 Playlist Activities — <code>/playlists/{id}/activities</code></strong></summary>

#### `GET /playlists/{id}/activities` — Get playlist activity history (Owner only)
- **Auth**: Bearer JWT
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "playlistId": "playlist-xxxxxxxxxxxxxxxx",
    "activities": [
      {
        "username": "dicoding",
        "title": "Life in Technicolor",
        "action": "add",
        "time": "2023-07-20T09:30:00.000Z"
      }
    ]
  }
}
```

</details>

<details>
<summary><strong>❤️ Album Likes (Redis Cached) — <code>/albums/{id}/likes</code></strong></summary>

#### `POST /albums/{id}/likes` — Like an album
- **Auth**: Bearer JWT
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "message": "Success menyukai album"
}
```

#### `DELETE /albums/{id}/likes` — Unlike an album
- **Auth**: Bearer JWT
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "message": "Success menghapus favorite album"
}
```

#### `GET /albums/{id}/likes` — Get total album likes
- **Auth**: None
- **Response Header**: `X-Data-Source: cache` when served from Redis
- **Response (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "likes": 42
  }
}
```

</details>

<details>
<summary><strong>🖼 Album Cover Uploads & Static Assets — <code>/albums/{id}/covers</code></strong></summary>

#### `POST /albums/{id}/covers` — Upload album cover image
- **Auth**: None
- **Content-Type**: `multipart/form-data`
- **Constraints**: Field name `cover`, max size `512000` bytes (~500 KB), allowed MIME types: `image/apng`, `image/avif`, `image/gif`, `image/jpeg`, `image/png`, `image/webp`.
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "message": "Cover berhasil diunggah"
}
```

#### `GET /assets/{params*}` — Serve uploaded static cover assets
- **Auth**: None
- **Example**: `GET /assets/images/1690127000000cover.jpg`

</details>

<details>
<summary><strong>📤 Playlist Export (RabbitMQ) — <code>/export/playlists/{playlistId}</code></strong></summary>

#### `POST /export/playlists/{playlistId}` — Queue playlist export job (Owner only)
- **Auth**: Bearer JWT
- **Payload**:
```json
{
  "targetEmail": "listener@example.com"
}
```
- **Response (`201 Created`)**:
```json
{
  "status": "success",
  "message": "Permintaan Anda sedang kami proses"
}
```

</details>

---

## 🛡 Error Handling

All client and server errors are intercepted centrally via Hapi's `onPreResponse` lifecycle extension in `src/server.js`:

| Error Type | HTTP Status | JSON `status` | Description |
| :--- | :---: | :---: | :--- |
| `InvariantError` | `400` | `"fail"` | Joi validation failure or invalid business rule |
| `AuthenticationError` | `401` | `"fail"` | Invalid credentials or missing/invalid JWT |
| `AuthorizationError` | `403` | `"fail"` | Insufficient permissions (not owner/collaborator) |
| `NotFoundError` | `404` | `"fail"` | Requested resource ID does not exist |
| `ServerError` | `500` | `"error"` | Unexpected internal server error |

### Linting

This project uses **StandardJS** for consistent formatting:

```bash
npx standard
```

---

## 📄 License

Distributed under the **ISC License**. See [`package.json`](package.json) for details.

---

<div align="center">
  Built with ❤️ by <a href="https://github.com/IkkyKun10">IkkyKun10</a>
</div>
