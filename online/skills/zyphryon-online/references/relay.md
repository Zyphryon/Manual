# Relayed messages

This chapter covers `Relay`: sending bytes between players and game servers through Steam's relay network. Neither
side learns the other's IP address, and no port has to be opened on a router. Both a `Service` and a `Server` have
a relay, and both work the same way.

```cpp
Ref<Relay> Wire = Session->GetRelay();   // Or Host->GetRelay() on a game server.
```

There are two ways to talk:

| Way | Use it for | Calls |
|-----|------------|-------|
| **Links** | A match: a lasting connection with a known start and end | `Listen`, `Connect`, `Send`, `Close` |
| **Posts** | The odd message to a player, with no connection to manage | `Post`, `Part` |

Whoever is at the other end is named by a `Player`: a player, or the identity of a game server
(`Server::GetIdentity`). A connection is a `Link`, a 32-bit number, 0 naming none.

## Links

### The side that listens

```cpp
if (!Host->GetRelay().Listen(0))
{
    LOG_E("Server: Steam refused the port");
}
```

The port is not a network port. It is a number both sides agree on, and 0 is fine. A relay listens on one port at
a time; a second `Listen` without `Shut` asserts.

Every peer that reaches for the listener is accepted by the library. The game hears of it once it is ready:

```cpp
void OnConnect(Link Peer, Player Remote) override
{
    mOwner->AddPeer(Peer, Remote);
}
```

Accepting a peer says nothing about who they are allowed to be. Check their ticket before you let them play (see
[server.md](server.md)).

### The side that reaches

```cpp
const Link Peer = Session->GetRelay().Connect(ServerIdentity, 0);

if (Peer == 0)
{
    LOG_W("Client: Steam refused to connect");
}
```

`Connect` returns at once. Nothing can be sent yet. `OnConnect(Peer, Remote)` fires on this side too once the link
is up. If the other side is not there, `OnDisconnect(Peer, true)` fires instead.

Reaching a peer takes longer until Steam has found its relays. `IsReady()` says when it has:

```cpp
if (Session->GetRelay().IsReady())
{
    // Connections open at their usual speed now.
}
```

### Sending and receiving

```cpp
struct Motion
{
    UInt32 Tick;
    Real32 X;
    Real32 Y;
};

const Motion Step = { mTick, mX, mY };

Session->GetRelay().Send(mPeer, false, ConstSpan<Byte>(reinterpret_cast<ConstPtr<Byte>>(&Step), sizeof(Step)));
```

| `Reliable` | The message |
|------------|-------------|
| `true` | Always arrives, and in the order sent. Use for chat, commands, state that must not be lost |
| `false` | May be lost or arrive out of order. Use for positions and anything the next message replaces |

`Send` returns `false` when the peer is gone or too far behind. The payload is copied, so the bytes need not
outlive the call.

```cpp
void OnMessage(Link Peer, ConstSpan<Byte> Message) override
{
    // The span is gone when this returns. Copy what you keep.
    mOwner->Receive(Peer, Message);
}
```

Messages arrive inside `Poll()`. A message is handed over whole, exactly as the sender wrote it.

Anything that reads bytes from another machine must expect them to be wrong. Check sizes before you read a
structure out of a message.

Steam gathers small messages for a short while before sending them. `Flush(Peer)` sends what is waiting now:

```cpp
Session->GetRelay().Send(mPeer, true, Command);
Session->GetRelay().Flush(mPeer);
```

### Ending a link

```cpp
Session->GetRelay().Close(mPeer);
mPeer = 0;
```

`Close` ends the link once what was sent has gone out. The side that calls `Close` is **not** told
`OnDisconnect`; the other side is:

```cpp
void OnDisconnect(Link Peer, Bool Lost) override
{
    // Lost is true when the peer was lost or never reached, false when the other side ended the link.
    mOwner->RemovePeer(Peer, Lost);
}
```

After `OnDisconnect` the link names nothing. Do not send on it.

`Shut()` stops listening and ends every accepted peer, without `OnDisconnect` on this side.

### Measuring a link

```cpp
Relay::Quality Measured;

if (Session->GetRelay().GetQuality(mPeer, Measured))
{
    // Latency: the round trip in milliseconds.
    // Delivery: the share of packets that arrive, 0 to 1, or below 0 while unmeasured.
    // Pending: the bytes taken and not yet sent.
    ShowPing(Measured.Latency);
}
```

A growing `Pending` means the game sends faster than the link carries. Send less.

## Posts

A post needs no connection. Steam finds the route on the first one and keeps it for a while.

```cpp
Session->GetRelay().Post(Friend, true, Message);
```

The first time a player posts to a game that never posted to them, the receiver is asked whether to hear them:

```cpp
Bool OnKnock(Player Remote) override
{
    // Return true to hear the player from now on, false to turn them away.
    return mOwner->IsExpected(Remote);
}

void OnPost(Player Remote, ConstSpan<Byte> Message) override
{
    mOwner->Receive(Remote, Message);
}
```

`OnKnock` returns `false` by default, so a game hears no stranger until it overrides it. A player the game posted
to first is heard without a knock.

| Event | Told when |
|-------|-----------|
| `OnKnock(Remote)` | A player the game never posted to posts first |
| `OnPost(Remote, Message)` | A post arrived |
| `OnPart(Remote)` | What was posted to a player could not reach them |

`Part(Remote)` stops hearing a player and lets go of the route. Call it when you are done with them.

`Post` returns `false` when the player cannot be posted to.

## Choosing between them

- A match with a host and steady traffic: **links**. You get a clear connect and disconnect, and quality
  measures.
- A lobby-less invitation, a trade request, a ping to a friend: **posts**.
- Lobby chat and ready checks: neither. Use `Matchmaker::Send`.

## A minimal host and guest

```cpp
// Host (a player's game or a game server).
void Host::Start()
{
    mRelay.Listen(0);
}

void Host::OnConnect(Link Peer, Player Remote)
{
    mGuests.Append(Peer);
}

void Host::Broadcast(ConstSpan<Byte> State)
{
    for (UInt Index = 0; Index < mGuests.GetSize(); ++Index)
    {
        mRelay.Send(mGuests[Index], false, State);
    }
}

// Guest.
void Guest::Join(Player Host)
{
    mPeer = mRelay.Connect(Host, 0);
}

void Guest::OnMessage(Link Peer, ConstSpan<Byte> Message)
{
    Apply(Message);
}
```

## Traps

- **Sending before `OnConnect`.** A link exchanges nothing until `OnConnect` fired for it.
- **Expecting `OnDisconnect` after your own `Close` or `Shut`.** Clean up where you call them.
- **Keeping the message span.** It lives only during the event.
- **Unreliable for things that must arrive.** A lost "fire" command is lost for good.
- **Ignoring `OnKnock`.** Without an override, posts from strangers are turned away.
- **Trusting the bytes.** Another player wrote them. Validate before use.
