# Game Modes

[← Home](Home) | [Configuration](Configuration)

---

## Supported Game Modes

| Mode | File | Description |
|------|------|-------------|
| Match | `GameModes/Match.cs` | Standard scoring match |
| Stroke | `GameModes/Match.cs` | Stroke play mode |
| Practice | `GameModes/Practice.cs` | Solo practice |
| Grand Prix | `GameModes/GrandPrix.cs` | GP tournament |
| Grand Zodiac | `GameModes/GrandZodiac.cs` | Grand Zodiac event |
| Guild Battle | `GameModes/GuildBattle.cs` | Guild vs. guild battle |
| Pang Battle | `GameModes/PangBattle.cs` | Pang currency battle |
| Versus | `GameModes/Versus.cs` | 1v1 versus mode |
| Tourney | `GameModes/Tourney.cs` | Official tournament |
| Approach | `GameModes/Approach.cs` | Approach mission |
| Chip-In Practice | `GameModes/ChipInPractice.cs` | Chip-in practice |
| Special Shuffle Course | `GameModes/SpecialShuffleCourse.cs` | Random special course |

---

## GameServer Systems

Feature systems that run alongside game modes:

| System | File | Function |
|--------|------|----------|
| AchievementSystem | `System/AchievementSystem.cs` | Player achievements |
| AttendanceRewardSystem | `System/AttendanceRewardSystem.cs` | Daily attendance reward |
| BoxSystem | `System/BoxSystem.cs` | Loot box opening |
| CardSystem | `System/CardSystem.cs` | Special card system |
| DropSystem | `System/DropSystem.cs` | In-match item drops |
| GameMasterSystem | `System/GameMasterSystem.cs` | GM commands |
| GoldenTimeSystem | `System/GoldenTimeSystem.cs` | Item raffle event |
| GrandZodiacEvent | `System/GrandZodiacEvent.cs` | Grand Zodiac event |
| LoginRewardSystem | `System/LoginRewardSystem.cs` | Daily login reward |
| MapSystem | `System/MapSystem.cs` | Course/map management |
| PapelSystem | `System/PapelSystem.cs` | Papel Shop |
| PremiumSystem | `System/PremiumSystem.cs` | Premium features |
| TreasureHunterSystem | `System/TreasureHunterSystem.cs` | Treasure Hunter |
| UCCSystem | `System/UCCSystem.cs` | User Created Content |
| CubeCoinSystem | `System/CubeCoinSystem.cs` | Cube Coin system |
| CometRefillSystem | `System/CometRefillSystem.cs` | Comet refill |
| MemorialSystem | `System/MemorialSystem.cs` | Memorial Shop |
| BotGMEventSystem | `System/BotGMEventSystem.cs` | Bot GM event |

---

## Enabling / Disabling Events

Events are toggled in the `[OPTION]` section of `GameServer/server.ini`:

```ini
GP_EVENT          = 1   ; Grand Prix (1=ON)
GZ_EVENT          = 0   ; Grand Zodiac (0=OFF)
GOLDEN_TIME_EVENT = 1   ; Item raffle (1=ON)
LOGIN_REWARD      = 0   ; Daily login reward (0=OFF)
ANGEL_EVENT       = 1   ; Reduces quit counter (1=ON)
```

---

**Next:** [Security](Security)
