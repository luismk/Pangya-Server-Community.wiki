# Welcome to the PangyaSharp Wiki ⛳

PangyaSharp is a full private server implementation for **Pangya JP**, written in **C# / .NET**. This wiki covers everything you need to understand, configure, and run the project.

---

## 📚 Wiki Pages

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System overview, server diagram, and login flow |
| [Servers](Servers) | All 5 servers: AuthServer, LoginServer, GameServer, RankingServer, MessengerServer |
| [PangyaAPI](PangyaAPI) | Shared libraries: Network, SQL, Utilities, IFF.JP, Discord |
| [Database & ODBC Setup](Database-and-ODBC-Setup) | Database layer, connection config, and step-by-step ODBC DSN setup |
| [Configuration](Configuration) | server.ini reference, channels, anti-DDoS, building and running |
| [Game-Modes](Game-Modes) | All supported game modes and GameServer systems |
| [Security](Security) | Anti-bot, DDoS filter, bans, and capability flags |

---

## ⚡ Quick Start

```
1. Install SQL Server + ODBC Driver 17
2. Create System DSN named "pangya"  →  see Database & ODBC Setup
3. Restore NuGet packages in Visual Studio
4. Build solution (Release | Any CPU)
5. Start servers in order: Auth → Login → Game → Ranking → Messenger
```

---

## 🔗 Community

- **Discord:** [Retreev Community](https://discord.gg/HwDTssf)
- **Server:** [Pangya Fun Community](https://discord.gg/DEwj7DnBHb)
- **YouTube:** [@devluismk](https://www.youtube.com/@devluismk)
