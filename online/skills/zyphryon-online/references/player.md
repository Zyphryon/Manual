# The player: ownership, friends and cloud saves

This chapter covers three areas of a session: `Catalog` (what the player owns and has installed), `Roster` (their
friends and what each side shows the other) and `Cloud` (files Steam carries between their machines).

All three answer at once from what the Steam client already holds, apart from the few calls marked below.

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

## Cloud

```cpp
Ref<Cloud> Files = Session->GetCloud();
```

Steam keeps the files a game writes here and brings them to every machine the player plays on. Files are read and
written whole, on the calling thread.

```cpp
void Save(Ref<Service> Session, ConstSpan<Byte> Data)
{
    if (!Session.GetCloud().Write("saves/slot1.sav", Data))
    {
        LOG_W("Save: Steam refused the file, {0} bytes left", Session.GetCloud().GetSpace());
    }
}

Bool Load(Ref<Service> Session, Ref<Sequence<Byte>> Data)
{
    return Session.GetCloud().Read("saves/slot1.sav", Data);
}
```

| Call | Does |
|------|------|
| `Write(Name, Content)` | Writes the file whole. `false` when it would not fit or the name is refused |
| `Read(Name, Content)` | Reads the file whole into the sequence. `false` when there is none by the name |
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
Session->GetCloud().Write("saves/slot1.world", World);
Session->GetCloud().Write("saves/slot1.hero", Hero);
Session->GetCloud().End();
```

Without the group, another machine could receive the new world with the old hero.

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

- Large files stall the frame, since reads and writes run on the calling thread. Save at quiet moments.
- `IsEnabled()` being `false` does not stop `Write` from working. The file then stays on this machine.
- `Read` replaces what the sequence held.
