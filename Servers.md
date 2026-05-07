# Servers

[← Home](Home) | [Architecture](Architecture)

---

## AuthServer

Internal server — validates session keys between other servers. The game client **never connects** to it directly.

| Parameter | Default | Description |
|-----------|---------|-------------|
| Port | 7777 | TCP listen port |
| GUID | 8888 | Unique server identifier |
| Version | AS.Release.2.0 | Server version |
| Packet Version | 2024100800 | Packet protocol version |
| Client Version | JP.R7.983.01 | Compatible client version |
| MaxUser | 100 | Max simultaneous connections |
| TTL | 60000 ms | Disconnect timeout |

---

## LoginServer

Client entry point. Handles authentication, IP blocking, account creation control, and server listing.

| Parameter | Default | Description |
|-----------|---------|-------------|
| Port | 10103 | TCP listen port |
| GUID | 10103 | Unique identifier |
| Version | LS.Release.2.0 | Server version |
| MaxUser | 2001 | Max simultaneous users |
| CREATEUSER | 0 | Allow new account creation (1=ON) |
| ACCESSFLAG | 0 | 0=everyone, 1=GM/whitelisted IPs only |
| MANUTENTION | 0 | 1=server under maintenance |
| TTL | 60000 ms | Disconnect timeout |
| ANTIBOTTTL | 10000 ms | Anti-bot detection timeout |

---

## GameServer

The main game server. Manages channels, rooms, game modes, inventory, missions, events, guilds, and all gameplay logic. It is the most complex server in the system.

| Parameter | Default | Description |
|-----------|---------|-------------|
| Port | 20201 | TCP listen port |
| GUID | 20201 | Unique server identifier |
| Version | GameServer.JP.983.00 | Server version |
| MaxUser | 2001 | Max simultaneous users |
| EXPRATE | 300 | EXP multiplier (300 = 3×) |
| PANGRATE | 100 | Pang multiplier (100 = 1×) |
| CLUBMASTERYRATE | 200 | Club mastery multiplier |
| PROPERTY | 2048 | Grand Prix mode flag |
| GZ_EVENT | 0 | Grand Zodiac Event (0=OFF, 1=ON) |
| GP_EVENT | 1 | Grand Prix Event (0=OFF, 1=ON) |
| GOLDEN_TIME_EVENT | 1 | Item raffle event (0=OFF, 1=ON) |
| LOGIN_REWARD | 0 | Daily login reward (0=OFF, 1=ON) |
| ANGEL_EVENT | 1 | Reduces quit counter per completed game |
| GAMEGUARDAUTH | 0 | GameGuard authentication (0=OFF) |
| SAME_ID_LOGIN | 0 | Allow duplicate logins — **testing only** |

### Channels

Channels are configured in `server.ini` under `[CHANNEL1]`, `[CHANNEL2]`, etc.

| Channel | Name | MaxUser | Min Level | Max Level | Flag |
|---------|------|---------|-----------|-----------|------|
| Channel 1 | Channel (Rookies) | 500 | 0 | 16 | 0 |
| Channel 2 | Channel (All) | 500 | 0 | 70 | 0 |

### GameServer Managers

Managers are Singleton classes that control in-memory state:

| Manager | Responsibility |
|---------|----------------|
| PlayerManager | Connected players list |
| RoomManager | Active game rooms |
| CharacterManager | Player characters |
| CaddieManager | Equipped caddies |
| ItemManager | Item inventory |
| CardManager | Player cards |
| GuildRoomManager | Guild rooms |
| MailBoxManager | Mailbox system |
| DailyQuestManager | Daily quests |
| AchievementManager | Achievements |
| BroadcastManager | Broadcast messages |
| PersonalShopManager | Personal shop |
| WarehouseManager | Item warehouse |
| LoginManager | Login session control |
| DuplaManager | Duo system |
| BlockMemoryManager | Block memory management |

---

## RankingServer

Manages player, character, and guild ranking registries.

| Parameter | Default | Description |
|-----------|---------|-------------|
| Port | 4774 | TCP listen port |
| GUID | 4774 | Unique identifier |
| Version | RS.Release.2.0 | Server version |
| MaxUser | 2001 | Max connections |
| PROPERTY | 4096 | Relay server flag |

---

## MessengerServer

Handles the friend list, online/offline status, and player messaging.

| Parameter | Default | Description |
|-----------|---------|-------------|
| Port | 30303 | TCP listen port |
| GUID | 30303 | Unique identifier |
| Version | MS.Release.2.0 | Server version |
| MaxUser | 2001 | Max connections |
| TTL | 0 | TTL disabled for messenger |

---

**Next:** [PangyaAPI](PangyaAPI) — shared libraries
