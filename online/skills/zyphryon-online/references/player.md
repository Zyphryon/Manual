# The player: ownership, friends, text and cloud saves

This chapter covers three areas of a session: `Catalog` (what the player owns and has installed), `Roster` (their
friends and what each side shows the other) and `Cloud` (files Steam carries between their machines). It also
covers `Service::Filter`, which masks what players write.

`Catalog` and `Roster` answer at once from what the Steam client already holds, apart from the few calls marked
below. `Cloud` reads and writes answer on a later poll.

## Catalog

```cpp
Ref<Catalog> Owned = Session->GetCatalog();
```

"Content" is a number: the application itself or one of its downloadable contents (DLC), as Steam numbers them.

| Call | Gives |
|------|-------|
| `Owns(Content)` | `true` when the player owns the application or DLC |
| `IsInstalled(Content)` | `true` when owned DLC is on the machine |
| `Install(Content)` | Asks Steam to download DLC the player owns. `Handler::OnInstall` tells when it is there |
| `Uninstall(Content)` | Asks Steam to remove DLC from the machine |
| `GetDownload(Content, Done, Total)` | `true` while the DLC downloads, with the bytes done and in all |
| `GetAddons()` | Every DLC of the application, owned or not, as `Addon { Content, Name, Available }` |
| `GetFolder(Content)` | The install folder, or empty when the content is not on the machine |
| `GetBuild()` | The build number on the machine, which grows with each build published |
| `GetBranch()` | The branch the build came from, `public` for the default one |
| `GetOwner()` | The player whose license is played under, which differs from the player when the game is borrowed |
| `GetCommand()` | The command line Steam started the game with |
| `GetParameter(Key)` | One parameter of the link Steam started the game from |

### Gating content on DLC

```cpp
static constexpr UInt32 kExpansion = 480001;   // Your DLC's number.

if (Session->GetCatalog().Owns(kExpansion) && Session->GetCatalog().IsInstalled(kExpansion))
{
    Mount(Session->GetCatalog().GetFolder(kExpansion));
}
```

When the player buys DLC while the game runs, `Handler::OnInstall(Content)` fires once it is installed. Mount it
there.

### Showing a download

```cpp
UInt64 Done  = 0;
UInt64 Total = 0;

if (Session->GetCatalog().GetDownload(kExpansion, Done, Total) && Total > 0)
{
    ShowBar(static_cast<Real32>(Done) / static_cast<Real32>(Total));
}
```

### Launch commands

A game started from a link or with launch options reads them with `GetCommand()` or `GetParameter(Key)`. When
Steam hands a new command to a game that already runs, `Handler::OnLaunch()` fires. Read the command again there.

## Roster

```cpp
Ref<Roster> Friends = Session->GetRoster();
```

### Listing friends

```cpp
const ConstSpan<Player> Friends = Session->GetRoster().GetFriends();

for (UInt Index = 0; Index < Friends.GetSize(); ++Index)
{
    const Player         Friend = Friends[Index];
    const Text           Name   = Session->GetRoster().GetName(Friend);
    const Roster::Status Status = Session->GetRoster().GetStatus(Friend);

    AddRow(Str(Name), Status != Roster::Status::Offline);
}
```

`GetFriends()` returns a view that lives until the next call. `GetName` returns a view too, so copy it into a
`Str` before you keep it.

| Call | Gives |
|------|-------|
| `GetFriends()` | The players the player accepted as friends |
| `GetName(Friend)` | The friend's name, or empty while Steam has not told it |
| `GetStatus(Friend)` | `Offline`, `Online`, `Busy` or `Away` |
| `GetRelation(Other)` | `None`, `Friend`, `Blocked`, `Asked` (they asked the player) or `Asking` (the player asked them) |
| `GetApplication(Friend)` | The application number the friend plays, or 0 |
| `GetLobby(Friend)` | The lobby the friend is in, or 0 |

`Handler::OnFriend(Friend)` fires when a friend's name, status, presence or avatar changes. Refresh that row.

### Avatars

```cpp
Sequence<Byte> Pixels;
const UInt32   Side = Session->GetRoster().GetAvatar(Friend, Roster::Scale::Medium, Pixels);

if (Side != 0)
{
    // Pixels holds Side * Side pixels, row by row, four bytes each: red, green, blue, alpha.
    UploadTexture(Friend, Side, Pixels);
}
```

`Small` is 32 pixels a side, `Medium` 64 and `Large` 184. `GetAvatar` returns 0 while Steam has not downloaded the
image. `OnFriend` fires when it has, so ask again there.

### Players that are not friends

A lobby member or the owner of a leaderboard place may be a stranger. Steam knows nothing of them until asked:

```cpp
if (!Session->GetRoster().Fetch(Member))
{
    // Not there yet. Handler::OnFriend(Member) tells when the name and avatar arrive.
}
```

`Fetch` returns `true` when the name and avatar are there already.

### Rich presence

Rich presence is the line of text friends see under the player's name ("In a match, 3 of 4 players"). The
application lays its keys out on Steam, and the game fills them:

```cpp
Session->GetRoster().SetPresence("status", "In a match");
Session->GetRoster().SetPresence("connect", "+join 109775241234567");

// Later.
Session->GetRoster().ClearPresence();
```

Setting a key to an empty value removes that line. `GetPresence(Friend, Key)` reads what a friend shows.

### Inviting a friend to the game

```cpp
Session->GetRoster().Invite(Friend, "+join 109775241234567");
```

The text is handed to the friend's game as it is. When the friend accepts, their game gets
`Handler::OnSummon(Friend, Command)` with the same text. For lobbies there is a shorter path,
`Matchmaker::Invite`, in [lobbies.md](lobbies.md).

## Filtering what players write

Steam masks profanity, and whatever else the player chose to hide in their account settings. Run every text another
player wrote through `Filter` before you show it.

```cpp
void OnLobbyMessage(Lobby Room, Player Member, ConstSpan<Byte> Message) override
{
    const Text Said(reinterpret_cast<ConstPtr<Char>>(Message.GetData()), Message.GetSize());

    mOwner->ShowChat(Member, mSession->Filter(Service::Writing::Chat, Member, Said));
}
```

| `Writing` | Use it for |
|-----------|------------|
| `Content` | Text that belongs to the game, such as the name of a level. Only what the law asks is masked |
| `Chat` | What one player says to others |
| `Name` | The name of a player, a character or an item |

`Author` is the player who wrote the text. The player's settings may treat their own words and their friends' more
gently than a stranger's. In the check made, a stranger's chat came back with the rude word as asterisks, and the
player's own came back as written.

`Filter` answers at once with a new `Str`. When Steam has no filter for the game's language, the text comes back
unchanged.

## Cloud

```cpp
Ref<Cloud> Files = Session->GetCloud();
```

Steam keeps the files a game writes here and brings them to every machine the player plays on. Files are read and
written whole. Both answer inside a later `Poll()`, so a large save does not stall the frame.

```cpp
void Save(Ref<Service> Session, ConstSpan<Byte> Data)
{
    Session.GetCloud().Write("saves/slot1.sav", Data, Cloud::Reply([](Bool Written)
    {
        if (!Written)
        {
            LOG_W("Save: Steam refused the file");
        }
    }));
}

void Load(Ref<Service> Session, Ptr<Game> Owner)
{
    Session.GetCloud().Read("saves/slot1.sav", Cloud::Loaded([Owner](ConstSpan<Byte> Data)
    {
        if (Data.IsEmpty())
        {
            Owner->StartFresh();
        }
        else
        {
            Owner->Restore(Data);   // The bytes are gone when this returns. Copy what you keep.
        }
    }));
}
```

`Write` copies the bytes before it returns, so the buffer may be freed right after the call.

| Call | Does |
|------|------|
| `Write(Name, Content, Callback)` | Writes the file whole. The callback is told `false` when it would not fit or the name is refused. Pass `Cloud::Reply()` to drop the outcome |
| `Read(Name, Callback)` | Reads the file whole. The callback is handed the bytes, or none when there is no file by the name |
| `Delete(Name)` | Deletes the file on this machine and every other |
| `Exists(Name)` | `true` when Steam keeps the file |
| `GetFiles()` | Every file, as `File { Name, Size, Time }`, a view that lives until the next call |
| `GetSpace()` | The bytes Steam will still take |
| `IsEnabled()` | `false` when the player or the application turned the cloud off |
| `SetEnabled(Enabled)` | Turns the cloud on or off for this application, as a settings screen does |
| `Begin()`, `End()` | Group writes and deletes so Steam carries them whole or not at all |
| `GetChanges()` | The files Steam changed on this machine since the last call |

Names may hold folders parted by `/`.

### Writing several files as one save

```cpp
Session->GetCloud().Begin();
Session->GetCloud().Write("saves/slot1.world", World, Cloud::Reply());
Session->GetCloud().Write("saves/slot1.hero", Hero, Cloud::Reply());
Session->GetCloud().End();
```

Without the group, another machine could receive the new world with the old hero. `End` may be called right after
the writes. The group closes once every write made in it has landed.

### Files changed while the game runs

When the player plays on another machine and Steam brings the files over during a session, `Handler::OnCloud()`
fires. Read what changed:

```cpp
void OnCloud() override
{
    const ConstSpan<Cloud::Change> Changes = mSession->GetCloud().GetChanges();

    for (UInt Index = 0; Index < Changes.GetSize(); ++Index)
    {
        if (!Changes[Index].Removed)
        {
            mOwner->Reload(Changes[Index].Name);
        }
    }
}
```

### Traps

- **Reading the outcome in place.** `Write` and `Read` answer inside a later `Poll()`, never before they return.
- **Keeping the bytes.** The span handed to a `Read` callback is gone when the callback returns.
- **A missing file and an empty one look alike.** Both hand the callback no bytes. Use `Exists` to tell them apart.
- `IsEnabled()` being `false` does not stop `Write` from working. The file then stays on this machine.
- **Saving on the way out.** A write made right before the session closed was still kept in the one check made,
  but its callback never runs. Save before you start closing when you need the outcome.
