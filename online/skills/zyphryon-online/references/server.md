# Game servers and tickets

This chapter covers `Server` (this process signed in to Steam as a game server) and `Passport` (tickets that prove
who a player is).

## Opening a server

```cpp
static Unique<Server> Host(Text Address, ConstRetainer<Handler> Listener);
```

```cpp
const Unique<Server> Host = Online::Host("steam://480?port=27015", Retainer<Events>::Create(this));

if (!Host)
{
    LOG_E("Server: Steam would not start the game server");
    return;
}
```

A game server needs the Steam runtime file beside the executable, like a session, but no Steam client and no
signed-in player. The handler must not be null.

### Address options

The address names the application, then the server's options after a `?`, joined by `&`.

| Option | Default | Meaning |
|--------|---------|---------|
| `port=27015` | `27015` | The port players reach the server on |
| `query=27016` | The game port | The port the server answers queries on |
| `token=...` | None | The game server account to sign in with. Without one the server signs in anonymously |
| `secure=on` | `off` | Guard the server with Valve Anti-Cheat |
| `listen=on` | `off` | The server runs on a player's machine instead of a dedicated one |
| `version=1.2.0.0` | `1.0.0.0` | The version the server reports, four numbers parted by dots |

```
steam://480?port=27015&query=27016&token=ABCDEF&secure=on&version=1.2.0.0
```

An option the library does not know is logged and skipped:

```
Steam: The option 'prot=27015' is not known, so the server is opened without it
```

When `Host` returns nothing, the log says why:

| Log line | Cause |
|----------|-------|
| `Steam: The runtime '...' is not beside the executable` | The runtime file is missing |
| `Steam: ...` with Steam's own words | Steam refused to start the server, for example a port in use |
| `Steam: The server runs application A, not B as the address asks` | The process is another application than the address names |

### Signing in

`Host` returns at once. Signing in takes a moment:

```cpp
void Tick()
{
    mHost->Poll();

    if (!mAnnounced && mHost->IsOnline())
    {
        mAnnounced = true;
        mHost->GetRelay().Listen(0);

        LOG_I("Server: Signed in as {0}", mHost->GetIdentity());
    }
}
```

| Call | Gives |
|------|-------|
| `Poll()` | Hands every event that arrived to the handler. Call it once a frame |
| `IsOnline()` | `true` while Steam answers. `false` before the first sign-in and while out of reach |
| `GetIdentity()` | The `Player` value players connect to, or 0 until signed in |
| `GetRelay()` | The relay players reach the server through (see [relay.md](relay.md)) |
| `IsSecure()` | `true` once Steam says the server is guarded against cheats |
| `IsOutdated()` | `true` when Steam asked for a restart since the last call, as it does once a newer build is out |

Players need the identity to connect. Hand it over through a lobby (`Matchmaker::SetHost`, see
[lobbies.md](lobbies.md)) or your own backend.

Destroying the `Unique<Server>` signs the server out.

### A server on a player's machine

A player who hosts a match runs a `Service` and a `Server` in the same process. Pass `listen=on` so Steam knows
the server is not a dedicated one, and poll both:

```cpp
mSession = Online::Open("steam://480", Listener);
mHost    = Online::Host("steam://480?port=27016&listen=on", Listener);

// Once a frame.
mSession->Poll();
mHost->Poll();
```

A small game can skip the `Server` and let the hosting player listen on their own relay
(`Session->GetRelay().Listen(0)`) and check tickets with their own passport, as shown below.

### Restarting for an update

```cpp
if (mHost->IsOutdated())
{
    AnnounceRestart();   // Finish the match, then restart on the new build.
}
```

`IsOutdated()` answers `true` once per request, so remember it.

## Tickets

The relay tells a host which `Player` is at the other end of a link. A ticket adds what Steam knows about that
player: whether they own the game, whether they are banned, whether they are signed in elsewhere.

The flow has four steps.

### 1. The guest issues a ticket

```cpp
mTicket = Session->GetPassport().Issue(ServerIdentity, Passport::Issued([this](ConstSpan<Byte> Proof)
{
    if (Proof.IsEmpty())
    {
        LOG_W("Client: Steam refused the ticket");
        return;
    }
    // Send the bytes to the host, here as the first reliable message on the link.
    mSession->GetRelay().Send(mPeer, true, Proof);
}));
```

`Issue` returns the `Passport::Ticket` (0 when Steam refused) and hands the bytes to the callback on a later poll.
The audience is the game server or player the ticket is for. Passing 0 writes a ticket for whoever is handed it.

Keep the ticket number. The ticket proves the player until it is revoked.

### 2. The host admits the guest

```cpp
void OnMessage(Link Peer, ConstSpan<Byte> Message) override
{
    Ref<Guest> Sender = mOwner->FindGuest(Peer);

    if (!Sender.Admitted)
    {
        // Sender.Remote is the Player that OnConnect gave for this peer.
        if (!mHost->Admit(Sender.Remote, Message))
        {
            mHost->GetRelay().Close(Peer);   // Malformed, stale or used before.
        }
        return;
    }
    mOwner->Receive(Sender, Message);
}
```

`Admit` returns `true` when Steam took the ticket to check. That is not the verdict yet.

### 3. Steam gives its verdict

```cpp
void OnVerdict(Player Guest, Player Owner, Verdict Outcome) override
{
    if (Outcome == Verdict::Trusted)
    {
        mOwner->Welcome(Guest);
    }
    else
    {
        mOwner->Kick(Guest);
    }
}
```

| `Verdict` | The guest |
|-----------|-----------|
| `Trusted` | Is who they claim and may play |
| `Offline` | Is not signed in to Steam |
| `Unowned` | Holds no license for the application |
| `Banned` | Is banned from the application |
| `Elsewhere` | Signed in on another machine |
| `Left` | Took the ticket back, as a guest does on leaving |
| `Invalid` | Sent a ticket that is malformed, used before or written for another |

`Owner` is the player whose license the guest plays under. It differs from the guest when the game is borrowed
through family sharing.

`OnVerdict` can fire again later for the same guest, for example with `Elsewhere` or `Banned` in the middle of a
match. Anything but `Trusted` means the guest must be turned away.

### 4. Both sides clean up

```cpp
// Host, when the guest leaves or is kicked.
mHost->Dismiss(Guest);

// Guest, when leaving.
Session->GetPassport().Revoke(mTicket);
```

Every admitted guest must be dismissed once. A guest that revokes its ticket makes the host hear `Verdict::Left`.

### Ownership of downloadable content

Once a guest is trusted, the host can ask what they own:

```cpp
if (mHost->Owns(Guest, kExpansion))
{
    mOwner->AllowExpansion(Guest);
}
```

`Owns` returns `false` for a guest that was never admitted.

### A player as the host

`Passport` has the same three calls as `Server`, for a game a player hosts without a `Server`:

| `Server` | `Passport` |
|----------|------------|
| `Admit(Guest, Proof)` | `Admit(Guest, Proof)` |
| `Dismiss(Guest)` | `Dismiss(Guest)` |
| `Owns(Guest, Content)` | `Owns(Guest, Content)` |

The guest then issues its ticket for the hosting player (`Issue(HostPlayer, ...)`), and the verdict reaches the
host's handler the same way.

### Tickets for a web server

A backend of your own can check who a player is through Steam's web interface:

```cpp
mWebTicket = Session->GetPassport().Issue("my-backend", Passport::Issued([this](ConstSpan<Byte> Proof)
{
    mOwner->Login(Proof);   // Send the bytes to your web server.
}));
```

The text is the name your web server checks the ticket under. Both sides must use the same one.

## Traps

- **Using the server before it is online.** `GetIdentity()` is 0 until `IsOnline()` is `true`.
- **Treating `Admit` as the verdict.** Wait for `OnVerdict`.
- **Letting a guest play while Steam decides.** Hold them at a loading screen until `Trusted`.
- **Forgetting `Dismiss`.** Steam keeps counting the guest as playing on the server.
- **Reading `IsOutdated()` twice.** The second call answers `false`.
- **A typo in an option.** It is logged and skipped, and the server opens with the default.
