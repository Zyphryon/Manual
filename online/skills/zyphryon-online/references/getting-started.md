# Getting started

This chapter adds Zyphryon Online to a CMake program, opens a first session with Steam, shows where `Poll()` goes
and how events reach the game.

## What you need

- A C++ program that builds against the Zyphryon engine (`ZyEngine` target). The library uses the engine's base
  types (`Str`, `Text`, `Sequence`, `ConstSpan`, `Unique`, `Retainer`, `Delegate`) and its logger.
- CMake 3.26 or newer.
- The Steam client, running and signed in, on the machine you test on.
- The Steam runtime file from the Steamworks SDK 1.65 (its `redistributable_bin` folder), placed beside your
  executable. You do not need the SDK's headers or import libraries.
- An application number. `480` is Spacewar, Valve's public test application, and works for trying things out.

| Platform | Runtime file |
|----------|--------------|
| Windows | `steam_api64.dll` |
| Linux | `libsteam_api.so` |
| macOS | `libsteam_api.dylib` |

Only Windows has been built and run so far.

## Adding the library

```cmake
INCLUDE(FetchContent)

FetchContent_Declare(ZyOnline GIT_REPOSITORY https://github.com/Zyphryon/Online GIT_TAG main)
FetchContent_MakeAvailable(ZyOnline)

TARGET_LINK_LIBRARIES(MyGame PRIVATE ZyOnline)
```

Linking `ZyOnline` brings the rest in through `PUBLIC` links:

```
ZyOnline            (Source/Online, Online::Open and Online::Host)
 ├── ZyOnline_Core      (Service, Server, Handler and every area) -> ZyEngine
 └── ZyOnline_Steam     (when ZY_ONLINE_STEAM)
```

The library declares the engine itself under the name `External_ZyEngine`. With CMake's `FetchContent` the first
declaration of a name wins, so if your program already builds the engine, declare `External_ZyEngine` yourself
**before** you make `ZyOnline` available and both will use the same copy.

| Option | Default | Effect |
|--------|---------|--------|
| `ZY_ONLINE_STEAM` | `ON` | Builds the Steam link and defines `ZY_ONLINE_STEAM` for users |

The Steam link compiles without the Steamworks SDK. It finds Valve's functions by name in the runtime file when a
session opens.

## The one header

```cpp
#include <Online/Online.hpp>

using namespace ZyPlugin::Online;
```

`Online/Online.hpp` includes `Handler`, `Server` and `Service`, and `Service` includes every area. You never
include a Steam header yourself.

## Development runs and `steam_appid.txt`

Steam has to know which application a process is. When the player starts the game from their library, Steam
already knows. When you start it from an IDE or a build folder, tell Steam with a text file named
`steam_appid.txt` beside the executable, holding only the application number:

```
480
```

Do not ship this file. A shipped game is started by Steam, or restarts itself through `Relaunch`.

## Relaunch

```cpp
static Bool Relaunch(Text Address);
```

Call `Relaunch` first thing at start. When the game was started outside Steam (the player ran the executable
directly), Steam starts it again through its client and `Relaunch` returns `true`: end this run. It returns `false`
when the run may carry on. With a `steam_appid.txt` present it always returns `false`, so development runs are not
restarted.

```cpp
if (Online::Relaunch("steam://480"))
{
    return;
}
```

## Opening a session

```cpp
static Unique<Service> Open(Text Address, ConstRetainer<Handler> Listener);
```

| Address | Opens |
|---------|-------|
| `steam://480` | Steam as application 480. Opening fails when Steam started another application |
| `steam://` | Steam as whichever application its client started |

`Open` returns the session, or an empty `Unique` when it could not open. It never blocks and never throws. The
log says why:

| Log line | Cause |
|----------|-------|
| `Online: No service answers the address '...'` | The address does not start with `steam://`, or the Steam link was built off |
| `Steam: The runtime 'steam_api64.dll' is not beside the executable` | The runtime file is missing |
| `Steam: The runtime lacks '...', so it is not the one of SDK 1.65` | The runtime file is from another SDK version |
| `Steam: ...` with Steam's own words | Steam is not running, nobody is signed in, or it does not know the application |
| `Steam: The session is for application A, not B as the address asks` | Steam started another application than the address names |

A game must run without a session. Keep the `Unique<Service>` and test it:

```cpp
class Game final
{
public:

    void Start()
    {
        mSession = Online::Open("steam://480", Retainer<Events>::Create(this));

        if (!mSession)
        {
            LOG_W("Game: Playing without Steam");
        }
    }

    void Tick()
    {
        if (mSession)
        {
            mSession->Poll();
        }
    }

private:

    Unique<Service> mSession;
};
```

Destroying the `Unique<Service>` closes the session. Answers nobody polled for are dropped.

## Where `Poll()` goes

Call `Poll()` once a frame, on the thread that owns the game state the callbacks touch. Every answer and every
event that arrived since the last call is handed over inside it, and nowhere else.

```cpp
while (Running)
{
    Input();
    Session->Poll();
    Update(Delta);
    Render();
}
```

Because callbacks only run inside your own `Poll()` call, a callback may capture `this` of the object that owns
the session.

## Events

What Steam says without being asked reaches a `Handler`. Derive from it and override what you need. Every
function has an empty default, and `OnKnock` returns `false` by default.

```cpp
class Events final : public Handler
{
public:

    explicit Events(Ptr<Game> Owner)
        : mOwner { Owner }
    {
    }

    void OnSession(Bool Online) override
    {
        mOwner->ShowConnection(Online);
    }

    void OnOverlay(Bool Shown) override
    {
        mOwner->Pause(Shown);
    }

    void OnQuit() override
    {
        mOwner->Quit();
    }

private:

    Ptr<Game> mOwner;
};
```

`Handler` is reference counted. Create it with `Retainer<Events>::Create(...)` and hand it to `Open` or `Host`,
which keep it for as long as the session lives.

| Event | Told when |
|-------|-----------|
| `OnSession(Online)` | Steam comes within reach or goes out of it |
| `OnQuit()` | Steam wants the game to end |
| `OnLaunch()` | Steam hands the running game a new command line, which `Catalog::GetCommand` reads |
| `OnOverlay(Shown)` | The Steam overlay opens over the game or closes |
| `OnInstall(Content)` | Downloadable content finishes installing while the game runs |
| `OnProgress()` | The player's achievements and statistics arrive after the session opened |
| `OnIcon(Name)` | The icon of an achievement is there to read |
| `OnCloud()` | Steam changed the player's files on this machine |
| `OnItems()` | The player's items changed without the game asking, as after a paid purchase |
| `OnKinds()` | The kinds of item the application has arrived |
| `OnPurchase(Order, Approved)` | The player decided on a purchase your own server opened |
| `OnFriend(Friend)` | A friend's name, status, presence or avatar changed |
| `OnSummon(Friend, Command)` | The player accepted a friend's invitation to their game |
| `OnLobbyInvite`, `OnLobbyRequest`, `OnLobbyEnter`, `OnLobbyLeave`, `OnLobbyUpdate`, `OnLobbyMessage`, `OnLobbyGame` | See [lobbies.md](lobbies.md) |
| `OnConnect`, `OnDisconnect`, `OnMessage`, `OnKnock`, `OnPost`, `OnPart` | See [relay.md](relay.md) |
| `OnVerdict(Guest, Owner, Outcome)` | See [server.md](server.md) |

## The session itself

| Call | Gives |
|------|-------|
| `GetPlayer()` | The player, a `Player` (a 64-bit number that stays the same between sessions, 0 naming nobody) |
| `GetName()` | The name the player goes by, a view that lives until the next call |
| `GetApplication()` | The application number the session was opened for |
| `GetLanguage()` | The language the player chose for the game, as Steam names it, such as `english` |
| `GetTime()` | The time by Steam's clock in seconds since 1970, which the player cannot set |
| `IsOnline()` | `true` while Steam answers, `false` while the player is offline |
| `Filter(Kind, Author, Words)` | The text with what Steam and the player's settings keep out masked. See [player.md](player.md) |

## Common mistakes

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Open` returns nothing | See the log table above | Start Steam, place the runtime file, add `steam_appid.txt` |
| Callbacks and events never run | `Poll()` is never called | Call `Poll()` once a frame |
| The game restarts itself in a loop during development | `Relaunch` without `steam_appid.txt` | Add the file beside the executable |
| An assert on opening | A null handler | Pass `Retainer<Handler>::Create()` |
| A crash in a callback a frame later | A captured reference to a stack value | Capture by value |

## Where it lives

| Path | Holds |
|------|-------|
| `CMakeLists.txt` | Project `ZyOnline`, the engine fetch, the option |
| `Source/Online/Online.hpp`, `Online.cpp` | `Relaunch`, `Open`, `Host` and the `steam://` prefix |
| `Module/Online.Core/Source/Online.Core/Service.hpp` | The session |
| `Module/Online.Core/Source/Online.Core/Handler.hpp` | Every event |
