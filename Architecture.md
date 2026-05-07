# Architecture

[← Home](Home)

---

## Overview

PangyaSharp replicates the multi-server infrastructure of Pangya JP. The system consists of **5 independent TCP servers** plus a shared **PangyaAPI** library layer. All servers connect to a single **SQL Server (MSSQL)** database via ODBC.

---

## Server Diagram

```
[Pangya JP Client]
       │
  [LoginServer :10103]      ──► Authenticates users, provides server list
       │
  [AuthServer :7777]        ──► Validates session keys between servers (internal)
       │
  [GameServer :20201]       ──► Core game logic: rooms, modes, inventory, events
       │
  [RankingServer :4774]     ──► Player / character / guild rankings
       │
  [MessengerServer :30303]  ──► Friends, online status, messaging
       │
  [SQL Server / MSSQL]      ──► Single shared database (ODBC DSN "pangya")
```

---

## Login Flow

```
Client                LoginServer          AuthServer        GameServer
  │                       │                    │                 │
  │── connect :10103 ────►│                    │                 │
  │                       │── validate DB ─────────────────►     │
  │◄── server list ───────│                    │                 │
  │                       │                    │                 │
  │── connect :20201 ─────────────────────────────────────────►  │
  │                       │                    │◄── validate key ─│
  │                       │                    │─── OK ──────────►│
  │◄──────────────────────────────── enter channels & rooms ──────│
```

1. Client connects to **LoginServer** (port 10103).
2. LoginServer validates credentials in the database and generates a session key.
3. LoginServer returns the list of available GameServers.
4. Client connects directly to the chosen **GameServer**.
5. GameServer validates the session key with **AuthServer**.
6. Player enters channels and game rooms.

---

## Solution Files

| File | Description |
|------|-------------|
| `PangyaSharp.sln` | Main solution — all projects |
| `Auth.sln` | Standalone AuthServer |
| `Game.sln` | Standalone GameServer |
| `Login.sln` | Standalone LoginServer |
| `Messenger.sln` | Standalone MessengerServer |
| `Rank.sln` | Standalone RankingServer |

---

## Port & ID Reference

| Server | TCP Port | GUID | Role |
|--------|----------|------|------|
| AuthServer | 7777 | 8888 | Internal key validation |
| LoginServer | 10103 | 10103 | Client entry point |
| GameServer | 20201 | 20201 | Core game logic |
| RankingServer | 4774 | 4774 | Leaderboards |
| MessengerServer | 30303 | 30303 | Friends & chat |
| SQL Server | 1433 | — | Database |

---

**Next:** [Servers](Servers) — detailed config for each server
