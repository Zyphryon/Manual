---
name: zyphryon-online
description: Use when a game built on the Zyphryon engine talks to Steam through Zyphryon Online (ZyOnline, ZyPlugin::Online) — opening `steam://` addresses with Online::Open or Online::Host, polling a Service or Server, overriding Handler events, unlocking achievements and storing statistics (Progress), leaderboards (Ranking), friends, avatars and rich presence (Roster), cloud saves (Cloud), ownership and downloadable content (Catalog), items, drops and purchases (Inventory), lobbies and their search (Matchmaker), relayed messages between players and servers (Relay), tickets that prove a player (Passport), masking chat and names with Steam's text filter (Service::Filter), running a dedicated or player-hosted game server, a server reading or awarding its guests' achievements (Referee), or debugging a session that will not open, callbacks that never run, or an achievement that does not unlock.
---

# Zyphryon Online

Zyphryon Online is the online services library for games built on the Zyphryon engine. It puts Steam behind a
small set of plain C++ classes, so the game never includes the Steamworks SDK.

Requests do not wait for Steam. The game asks, carries on with its frame, and the answer reaches a callback inside
a later `Poll()`. What Steam says without being asked (a friend came online, a peer connected) reaches a `Handler`
the game derives from, inside the same `Poll()`.

## How the pieces fit

```
Online::Open("steam://480", Handler)                 Online::Host("steam://480?port=27015", Handler)
          |                                                      |
          v                                                      v
   Service  (the player's session)                        Server  (this process as a game server)
     Poll()            once a frame                         Poll()            once a frame
     GetCatalog()      ownership, DLC                       Admit / Dismiss   check guests' tickets
     GetRoster()       friends, presence                    GetRelay()        the same relay class
     GetProgress()     achievements, statistics             GetReferee()      guests' achievements
     GetRanking()      leaderboards                         GetIdentity()     who players connect to
     GetCloud()        save files
     GetInventory()    items and purchases
     GetPassport()     tickets
     GetMatchmaker()   lobbies
     GetRelay()        messages to players and servers
          |                                                      |
          +----------------------> Handler <---------------------+
                     OnFriend, OnLobbyEnter, OnConnect, OnMessage, OnVerdict, ...
```

| Type | Header | Role |
|------|--------|------|
| `Online` | `Source/Online/Online.hpp` | `Relaunch`, `Open` and `Host`, which pick the service by address prefix |
| `Service` | `Module/Online.Core/Source/Online.Core/Service.hpp` | The player's session and the areas below |
| `Server` | `.../Online.Core/Server.hpp` | This process signed in as a game server |
| `Handler` | `.../Online.Core/Handler.hpp` | The events the game overrides |
| `Catalog` | `.../Online.Core/Catalog.hpp` | What the player owns and has installed |
| `Roster` | `.../Online.Core/Roster.hpp` | Friends, avatars, rich presence, game invitations |
| `Progress` | `.../Online.Core/Progress.hpp` | Achievements and statistics |
| `Ranking` | `.../Online.Core/Ranking.hpp` | Leaderboards |
| `Cloud` | `.../Online.Core/Cloud.hpp` | Files Steam carries between the player's machines |
| `Inventory` | `.../Online.Core/Inventory.hpp` | Items, drops, crafting, prices and purchases |
| `Passport` | `.../Online.Core/Passport.hpp` | Tickets that prove who a player is |
| `Matchmaker` | `.../Online.Core/Matchmaker.hpp` | Lobbies |
| `Relay` | `.../Online.Core/Relay.hpp` | Messages through Steam's relays, with or without a connection |
| `Referee` | `.../Online.Core/Referee.hpp` | A server's hold on the achievements and statistics of its guests |
| `Player`, `Lobby`, `Link`, `Verdict` | `.../Online.Core/Common.hpp` | The identifiers every area shares |

Everything lives in the namespace `ZyPlugin::Online`. You include one header:

```cpp
#include <Online/Online.hpp>

using namespace ZyPlugin::Online;
```

## The smallest program

```cpp
// Started outside Steam, the game asks Steam to start it again and this run ends.
if (Online::Relaunch("steam://480"))
{
    return;
}

const Unique<Service> Session = Online::Open("steam://480", Retainer<Handler>::Create());

if (Session)
{
    LOG_I("Signed in as {0}", Session->GetName());

    Session->GetProgress().Unlock("ACH_WIN_ONE_GAME");
    Session->GetProgress().Store(Progress::Reply([](Bool Kept)
    {
        LOG_I("Steam kept the achievement: {0}", Kept);
    }));
}

// Once a frame, on the game thread.
if (Session)
{
    Session->Poll();
}
```

`480` is Spacewar, Valve's public test application. Use your own application number once you have one.

## Chapters

Read the one that matches the task.

| Chapter | Read it when |
|---------|--------------|
| [getting-started.md](references/getting-started.md) | Adding ZyOnline to a CMake program, the Steam runtime file, `steam_appid.txt`, opening a session, `Poll`, the `Handler` |
| [player.md](references/player.md) | Reading who the player is, what they own (`Catalog`), their friends and presence (`Roster`), filtering what players write (`Service::Filter`), and cloud saves (`Cloud`) |
| [progress.md](references/progress.md) | Achievements, statistics and their icons (`Progress`), and leaderboards (`Ranking`) |
| [inventory.md](references/inventory.md) | Items, playtime drops, consuming, crafting, prices and purchases (`Inventory`) |
| [lobbies.md](references/lobbies.md) | Creating, searching and joining lobbies, lobby data and chat, invitations (`Matchmaker`) |
| [relay.md](references/relay.md) | Sending messages between players and servers, connections and posts (`Relay`) |
| [server.md](references/server.md) | Running a dedicated or player-hosted game server, address options, checking tickets (`Server`, `Passport`), a server reading and awarding its guests' achievements (`Referee`) |

## Top traps

1. **Nothing arrives without `Poll()`.** Callbacks and `Handler` events run only inside `Service::Poll()` or
   `Server::Poll()`. Call it once a frame.
2. **`Open` can return nothing.** Steam may not be running, or the runtime file may be missing. Check the session
   before every use and let the game run without one.
3. **Ship the Steam runtime beside the executable.** The library loads `steam_api64.dll`, `libsteam_api.so` or
   `libsteam_api.dylib` when a session opens. Without it `Open` logs a warning and returns nothing.
4. **A run started from the IDE needs `steam_appid.txt`.** Steam must know which application the process is. See
   [getting-started.md](references/getting-started.md).
5. **The handler must not be null.** `Open` and `Host` assert on it. Pass `Retainer<Handler>::Create()` when you
   need no events.
6. **Achievements and statistics change locally until `Store`.** `Unlock`, `SetInteger` and `SetReal` only reach
   Steam when you call `Progress::Store`.
7. **Names come from the Steamworks settings.** An achievement, statistic or leaderboard the application never
   declared there is refused. `Progress` logs a warning that names it.
8. **Callbacks run later.** Do not capture references to stack values that will be gone by the next frame.
   Capture by value, or capture something that outlives the session.
9. **Views live until the next call.** A `Text` or `ConstSpan` a getter returns is a view. Copy it into a `Str`
   or `Sequence` to keep it.
10. **Message bytes live only during the event.** The span handed to `OnMessage`, `OnPost` and `OnLobbyMessage`
    is gone when the function returns. Copy what you keep.
11. **The side that closes is not told.** `Relay::Close` and `Relay::Shut` do not raise `OnDisconnect` on the
    side that called them.
12. **One listening port at a time.** A second `Relay::Listen` without `Shut` asserts.
13. **Dismiss every guest you admitted.** Each `Admit` needs one `Dismiss` when the guest leaves, and the guest
    revokes its ticket.
14. **`OnProgress` is a "read again" notice.** It fires only when the player's progress arrives after the session
    opened. Read at start as well.
15. **Cloud files answer later.** `Cloud::Write` and `Cloud::Read` hand their outcome to a callback inside a later
    `Poll()`, never in place.
16. **A server loads a guest's progress late, not at once.** `Referee::Load` asked within about two seconds of the
    ticket being trusted is refused, and stays refused for that guest. See [server.md](references/server.md).

## Gaps in the current code

These are not there; do not look for them:

- Steam is the only service. An address with another prefix opens nothing.
- No Workshop, screenshots, timeline, Steam Input, Remote Play, on-screen keyboard or voice.
- No calls that open the overlay. `Handler::OnOverlay` only tells you it opened or closed, so the game can pause.
- No server browser. A `Server` signs in, checks its guests and is reached by relay.
- No Steam groups, group chat or friend messages.
- `Cloud` reads and writes whole files. There is no streaming and no reading part of a file.
- `Relay` has one channel, no direct IP addresses and no tuning of rates or timeouts.
- Only Windows has been built and run. `Inventory` has only been run against an application without items, and
  `Referee` has only read a guest's progress, never changed it.

## Where it lives

| Path | Holds |
|------|-------|
| `CMakeLists.txt` | The `ZyOnline` target and the option `ZY_ONLINE_STEAM` |
| `Source/Online/` | `Online::Relaunch`, `Online::Open`, `Online::Host` |
| `Module/Online.Core/` | The interfaces a game uses: `Service`, `Server`, `Handler` and every area |
| `Module/Online.Steam/` | The Steam link, which loads Valve's runtime and needs no SDK to compile |
| `README.md` | Short setup and the address options |
