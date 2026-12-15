# Achievements, statistics and leaderboards

This chapter covers `Progress` (the player's achievements and statistics) and `Ranking` (leaderboards).

Every name in this chapter is the one the application declared in its Steamworks settings. A name Steam does not
know is refused.

## Progress

```cpp
Ref<Progress> Stats = Session->GetProgress();
```

### The model

Steam downloads the player's achievements and statistics when the game starts. The game then reads and changes a
local copy, and sends the changes with `Store`:

```cpp
Session->GetProgress().Unlock("ACH_WIN_ONE_GAME");
Session->GetProgress().SetInteger("NumWins", Session->GetProgress().GetInteger("NumWins") + 1);

Session->GetProgress().Store(Progress::Reply([](Bool Kept)
{
    if (!Kept)
    {
        LOG_W("Stats: Steam did not keep the changes");
    }
}));
```

Nothing reaches Steam, and no achievement pops up, until `Store`. Pass `Progress::Reply()` to drop the outcome.

Call `Store` at natural points (a match ended, a level finished), not every frame.

### Achievements

| Call | Does |
|------|------|
| `IsUnlocked(Name)` | `true` when the player earned it. `false` too when Steam knows none by the name |
| `Unlock(Name)` | Gives the achievement. Steam shows it once stored |
| `Lock(Name)` | Takes it back, for testing |
| `Indicate(Name, Current, Maximum)` | Shows a "12 of 50" progress notice without giving the achievement |
| `GetRange(Name, Minimum, Maximum)` | `true` when the achievement is earned by progress, with the counts it runs between |
| `GetAchievements()` | Every achievement, for an achievements screen |
| `GetIcon(Name, Pixels)` | The icon's pixels, or 0 while it is not downloaded |

An achievements screen:

```cpp
const ConstSpan<Progress::Achievement> Earned = Session->GetProgress().GetAchievements();

for (UInt Index = 0; Index < Earned.GetSize(); ++Index)
{
    // Name, Title, Description, Hidden, Unlocked, Time (seconds since 1970, 0 when not earned), Share.
    ConstRef<Progress::Achievement> Each = Earned[Index];

    if (Each.Hidden && !Each.Unlocked)
    {
        AddRow("Hidden achievement", "");
    }
    else
    {
        AddRow(Each.Title, Each.Description);
    }
}
```

`Title` and `Description` come in the player's language. `GetAchievements()` returns a view that lives until the
next call.

`Share` is the percentage of all players that earned the achievement, from 0 to 100. It stays 0 until you ask for
the shares once:

```cpp
Session->GetProgress().Survey(Progress::Reply([this](Bool There)
{
    if (There)
    {
        RebuildAchievementScreen();   // GetAchievements() now holds the shares.
    }
}));
```

### Icons

```cpp
Sequence<Byte> Pixels;
const UInt32   Side = Session->GetProgress().GetIcon("ACH_WIN_ONE_GAME", Pixels);

if (Side != 0)
{
    // Side * Side pixels, row by row, four bytes each: red, green, blue, alpha.
    UploadTexture("ACH_WIN_ONE_GAME", Side, Pixels);
}
```

`GetIcon` returns 0 while Steam has not downloaded the icon. `Handler::OnIcon(Name)` fires when it has; ask again
there. The icon is the earned one or the locked one, whichever matches the player's state.

### Statistics

A statistic is a whole number or a real, as declared on Steam. Use the matching pair:

| Kind | Read | Write |
|------|------|-------|
| Whole number | `GetInteger(Name)` | `SetInteger(Name, Value)` |
| Real | `GetReal(Name)` | `SetReal(Name, Value)` |

A getter returns 0 when Steam knows no statistic of that kind by the name. A setter logs a warning in that case:

```
Steam: The statistic 'NumWins' is not a whole number, or the player's progress has yet to arrive
```

`Reset(Achievements)` sets every statistic back to its default on Steam as well, and takes every achievement back
too when passed `true`. It is for testing.

### When the progress is not there yet

Started by Steam, the game finds the player's progress already downloaded. Started outside Steam for the first
time, it may take a moment. Until then getters return defaults and setters log the warning above.

`Handler::OnProgress()` fires when the progress arrives after the session opened. It does not fire when the
progress was there from the start, so read at start **and** read again in `OnProgress`:

```cpp
void OnProgress() override
{
    mOwner->RefreshStats();
}
```

### Another player's progress

```cpp
Session->GetProgress().Load(Friend, Progress::Reply([this, Friend](Bool There)
{
    if (There)
    {
        const Bool   Won  = mSession->GetProgress().IsUnlocked(Friend, "ACH_WIN_ONE_GAME");
        const SInt32 Wins = mSession->GetProgress().GetInteger(Friend, "NumWins");
        ShowComparison(Friend, Won, Wins);
    }
}));
```

The overloads that take a `Player` read only what `Load` brought down. Before that they return `false` or 0.

## Ranking

```cpp
Ref<Ranking> Boards = Session->GetRanking();
```

A leaderboard ranks players by the best score each sent. The flow is: find the board by name, then send or read.

### Finding a board

```cpp
Session->GetRanking().Find("Fastest Lap", Ranking::Found([this](Ranking::Board Board)
{
    mLaps = Board;   // 0 when Steam knows no leaderboard by the name.
}));
```

`Create` finds the board and creates it when missing. The order and format only matter at creation:

```cpp
Session->GetRanking().Create("Fastest Lap", Ranking::Order::Ascending, Ranking::Format::Milliseconds,
                             Ranking::Found([this](Ranking::Board Board) { mLaps = Board; }));
```

| `Order` | Ranks first |
|---------|-------------|
| `Ascending` | The lowest score (times) |
| `Descending` | The highest score (points) |

| `Format` | The score is |
|----------|--------------|
| `Number` | A plain number |
| `Seconds` | A time in seconds |
| `Milliseconds` | A time in milliseconds |

Keep the `Ranking::Board`. It stays valid for the session.

### Sending a score

```cpp
const Array<SInt32, 2> Details = { CarIndex, TrackIndex };

Session->GetRanking().Submit(mLaps, LapMilliseconds, Details, false,
                             Ranking::Placed([](Bool Kept, UInt32 Rank)
{
    if (Kept && Rank != 0)
    {
        LOG_I("New best, rank {0}", Rank);
    }
}));
```

- `Details` are up to 64 numbers kept with the score, which only the game gives a meaning. Pass an empty span for
  none.
- `Force` `false` keeps the better of the new score and the one the player holds. `true` replaces it whatever it
  was.
- `Rank` is the rank the score earned, or 0 when the score did not replace the player's best.

### Reading places

```cpp
Session->GetRanking().Fetch(mLaps, Ranking::Scope::Global, 1, 10,
                            Ranking::Listed([this](ConstSpan<Ranking::Entry> Places)
{
    for (UInt Index = 0; Index < Places.GetSize(); ++Index)
    {
        // Owner, Rank (the best is 1), Score, Details.
        AddRow(Places[Index].Rank, Places[Index].Owner, Places[Index].Score);
    }
}));
```

| `Scope` | `First` and `Last` mean |
|---------|-------------------------|
| `Global` | Ranks from the top. `1, 10` is the top ten |
| `Around` | Ranks around the player, whose own is 0. `-5, 5` is five above to five below |
| `Friends` | Ignored. The player and their friends are listed |

Both ends are included. The callback gets no places when Steam refused.

To read the places of chosen players (at most 100):

```cpp
const Array<Player, 2> Owners = { Me, Rival };

Session->GetRanking().Fetch(mLaps, Owners, Ranking::Listed([](ConstSpan<Ranking::Entry> Places)
{
    // Only the players that hold a place are listed.
}));
```

An owner may be a stranger. Use `Roster::Fetch` and `Roster::GetName` to show their name (see
[player.md](player.md)).

### Asking about a board

| Call | Gives |
|------|-------|
| `GetCount(Board)` | How many players hold a place, as of the last time Steam told of the board |
| `GetName(Board)` | The board's name |
| `GetOrder(Board)` | Which scores rank first |
| `GetFormat(Board)` | What the scores measure |

## Traps

- **Forgetting `Store`.** `Unlock` alone changes nothing on Steam.
- **Reading before the progress arrived.** Read again in `OnProgress`.
- **Using a board before `Find` answered.** The board is 0 until the callback runs.
- **More than 64 details or 100 owners.** Both assert.
- **Keeping `Entry` or `Achievement` views.** They live until the callback returns or the next call. Copy what
  you keep.
