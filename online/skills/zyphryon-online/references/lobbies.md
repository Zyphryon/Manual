# Lobbies

This chapter covers `Matchmaker`: the lobbies players gather in before a match. A lobby is a small room on Steam
with members, an owner, lines of data anyone can read, and a chat. It carries no game traffic; once everyone is
ready the game moves to a server or a relay connection (see [relay.md](relay.md) and [server.md](server.md)).

```cpp
Ref<Matchmaker> Rooms = Session->GetMatchmaker();
```

A `Lobby` is a 64-bit number, 0 naming none.

## Creating a lobby

```cpp
Session->GetMatchmaker().Create(Matchmaker::Privacy::Public, 4, Matchmaker::Entered([this](Lobby Room)
{
    if (Room == 0)
    {
        LOG_W("Lobby: Steam refused to create one");
        return;
    }
    mRoom = Room;

    mSession->GetMatchmaker().SetData(Room, "mode", "deathmatch");
    mSession->GetMatchmaker().SetData(Room, "skill", "12");
}));
```

The player owns the lobby and is its first member. The capacity counts the player.

| `Privacy` | Lets in | Found by searches |
|-----------|---------|-------------------|
| `Private` | Only who the members invite | No |
| `Friends` | Friends of the members, and who they invite | No |
| `Public` | Anyone | Yes |
| `Hidden` | Anyone | Yes, but friends are not shown it |

## Searching

```cpp
const Array<Matchmaker::Filter, 2> Filters = {
    Matchmaker::Filter { "mode",  "deathmatch", Matchmaker::Compare::Equal, false },
    Matchmaker::Filter { "skill", "12",         Matchmaker::Compare::Near,  true  },
};

Matchmaker::Criteria Wanted;
Wanted.Filters  = Filters;
Wanted.Distance = Matchmaker::Range::Region;
Wanted.Slots    = 1;
Wanted.Limit    = 20;

Session->GetMatchmaker().Search(Wanted, Matchmaker::Found([this](ConstSpan<Lobby> Rooms)
{
    for (UInt Index = 0; Index < Rooms.GetSize(); ++Index)
    {
        AddRow(Rooms[Index], Str(mSession->GetMatchmaker().GetData(Rooms[Index], "mode")));
    }
}));
```

A search finds the lobbies of the application that let anyone in, the nearest first.

| `Criteria` field | Meaning |
|------------------|---------|
| `Filters` | What a lobby's data must say. None matches every lobby |
| `Distance` | `Close` (own region), `Region` (and the ones beside it, the default), `Far` (half the world), `World` |
| `Slots` | The free places a lobby must still have, or 0 for any |
| `Limit` | The most lobbies to hand back, or 0 for as many as Steam gives |

| `Filter` field | Meaning |
|----------------|---------|
| `Key` | The key the lobby's data must hold |
| `Value` | The value the data is held against |
| `Rule` | `Equal`, `Different`, `Less`, `LessOrEqual`, `Greater`, `GreaterOrEqual` or `Near` |
| `Numeric` | `true` to compare both as whole numbers, `false` as text |

`Near` matches every lobby and lists the ones whose number is nearest first. It works on numbers only.

`Key` and `Value` are views. They only need to live until `Search` returns. The lobbies handed to the callback
live only during it.

Lobby data is text. Store numbers as text (`"12"`) and filter them with `Numeric` set.

## Joining and leaving

```cpp
Session->GetMatchmaker().Join(Room, Matchmaker::Entered([this](Lobby Entered)
{
    if (Entered != 0)
    {
        mRoom = Entered;
    }
}));

// Later.
Session->GetMatchmaker().Leave(mRoom);
mRoom = 0;
```

The callback gets 0 when the lobby is full, gone or closed to the player. A lobby ends when its last member
leaves. When the owner leaves, Steam passes the lobby to another member.

## Members

```cpp
const ConstSpan<Player> Members = Session->GetMatchmaker().GetMembers(mRoom);

for (UInt Index = 0; Index < Members.GetSize(); ++Index)
{
    const Bool Owner = (Members[Index] == Session->GetMatchmaker().GetOwner(mRoom));

    AddMember(Members[Index], Owner);
}
```

A member may be a stranger. Use `Roster::Fetch` before `Roster::GetName` (see [player.md](player.md)).

| Event | Told when |
|-------|-----------|
| `OnLobbyEnter(Room, Member)` | A player entered a lobby the player is in |
| `OnLobbyLeave(Room, Member)` | A player left, dropped or was removed |
| `OnLobbyUpdate(Room, Member)` | The lobby's data changed (`Member` is 0), or a member's traits did |
| `OnLobbyMessage(Room, Member, Message)` | A member sent a message |
| `OnLobbyGame(Room, Host, Address, Port)` | The owner said where the game is played |
| `OnLobbyInvite(Room, Friend)` | A friend invited the player to a lobby |
| `OnLobbyRequest(Room, Friend)` | The player asked Steam to join a friend's lobby |

## Data and traits

**Data** belongs to the lobby. Only the owner sets it, everyone reads it, and searches match against it.

**Traits** belong to one member. Each member sets their own, and the other members read them.

```cpp
// The owner.
Session->GetMatchmaker().SetData(mRoom, "map", "harbor");
Session->GetMatchmaker().Erase(mRoom, "skill");

// Any member.
Session->GetMatchmaker().SetTrait(mRoom, "ready", "1");

// Reading.
const Text Map   = Session->GetMatchmaker().GetData(mRoom, "map");
const Text Ready = Session->GetMatchmaker().GetTrait(mRoom, Member, "ready");
```

`GetData` and `GetTrait` return a view that lives until the next call, or empty when there is none.
`GetEntries(Room)` lists every line of the lobby's data as `Pair { Key, Value }`.

Changes arrive at the other members as `OnLobbyUpdate`. Refresh the screen there.

To read the data of a lobby the player is not in (a friend's lobby from `Roster::GetLobby`), ask first:

```cpp
if (Session->GetMatchmaker().Refresh(Room))
{
    // Handler::OnLobbyUpdate(Room, 0) tells when GetData can read it.
}
```

## The owner's controls

| Call | Does |
|------|------|
| `SetCapacity(Room, Capacity)` | Changes how many members the lobby holds |
| `SetPrivacy(Room, Reach)` | Changes who the lobby lets in |
| `SetOpen(Room, Open)` | `false` lets nobody in, whatever the privacy. Use it once the match started |
| `SetOwner(Room, Member)` | Hands the lobby over to another member |
| `SetHost(Room, Host, Address, Port)` | Says where the game is played |

Only the owner may call these.

## Chat

```cpp
const Text Line = "gg";

Session->GetMatchmaker().Send(mRoom, ConstSpan<Byte>(reinterpret_cast<ConstPtr<Byte>>(Line.GetData()), Line.GetSize()));
```

Every member gets `OnLobbyMessage`, the sender included. A message holds at most 4096 bytes; more asserts. The
payload is bytes, so it can carry text or a small packed structure. The span handed to `OnLobbyMessage` lives only
during the call.

Lobby messages are for chat and ready checks. Send game traffic through the relay. Run chat another player wrote
through `Service::Filter` before you show it (see [player.md](player.md)).

## Invitations

```cpp
Session->GetMatchmaker().Invite(mRoom, Friend);
```

The friend's game gets `OnLobbyInvite(Room, Friend)` when it runs. Show a prompt, and `Join` when they accept.

When the player accepts an invitation in the Steam client, or picks "Join game" on a friend, the game gets
`OnLobbyRequest(Room, Friend)`. Answer by joining:

```cpp
void OnLobbyRequest(Lobby Room, Player Friend) override
{
    mOwner->JoinLobby(Room);
}
```

## Starting the game

When everyone is ready, the owner says where the game is played. Every member gets `OnLobbyGame`.

```cpp
// The owner hosts on a game server whose identity it knows.
Session->GetMatchmaker().SetHost(mRoom, ServerIdentity, 0, 0);
Session->GetMatchmaker().SetOpen(mRoom, false);
```

```cpp
void OnLobbyGame(Lobby Room, Player Host, UInt32 Address, UInt16 Port) override
{
    if (Host != 0)
    {
        mOwner->Connect(Host);   // Relay::Connect, see relay.md.
    }
}
```

`Host` is a game server's identity or a player. `Address` is an IPv4 address in host byte order, or 0 when the
host is reached by identity. `GetHost(Room, Address, Port)` reads the same later.

For a game one of the players hosts, pass that player as the host: `SetHost(mRoom, Session->GetPlayer(), 0, 0)`.

## Traps

- **Only the owner sets data.** `SetData` from another member does nothing.
- **Numbers are text.** A numeric filter needs `Numeric` set, or "9" sorts after "12".
- **`GetMembers` needs membership.** It returns none for a lobby the player is not in.
- **Leaving is silent for the leaver.** Clear your own state when you call `Leave`.
- **Private and friends-only lobbies are not searched.** Reach them by invitation.
