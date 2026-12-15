# Inventory and purchases

This chapter covers `Inventory`: the items Steam keeps for the player, playtime drops, consuming and crafting,
prices and purchases.

> The inventory has only been run against an application that has no items. Reading an empty inventory and the
> refusals are checked; the rest follows Steam's documented behaviour and has not been seen working. Test it
> against your own application before you rely on it.

## The model

The application declares its **kinds** of item in the Steamworks settings (Steam calls them item definitions).
Each kind has a number and properties such as `name`, `description` and `icon_url`.

The player holds **stacks**. A stack is some count of one kind, and Steam numbers each stack.

```cpp
struct Inventory::Item
{
    UInt64 Instance;   // The stack, as Steam numbers it.
    UInt32 Kind;       // The kind of item the stack holds.
    UInt32 Count;      // The number of items left in the stack.
    Bool   Tradable;   // false when the stack stays with the player.
    Bool   Gone;       // true when the stack left the player's items.
};
```

Every request that reads or changes items answers through one callback type:

```cpp
using Listed = Delegate<void(Bool, ConstSpan<Item>)>;
```

The `Bool` says whether Steam did as asked. The span holds the stacks read or changed, and lives only during the
callback.

## Reading the player's items

```cpp
Session->GetInventory().Fetch(Inventory::Listed([this](Bool Done, ConstSpan<Inventory::Item> Stacks)
{
    if (!Done)
    {
        return;
    }
    mItems.Clear();

    for (UInt Index = 0; Index < Stacks.GetSize(); ++Index)
    {
        mItems.Append(Stacks[Index]);
    }
}));
```

An empty span with `Done` `true` is an empty inventory.

## Kinds and their properties

The library asks Steam for the kinds when the session opens. `Handler::OnKinds()` fires when they arrive.

```cpp
void OnKinds() override
{
    const ConstSpan<UInt32> Kinds = mSession->GetInventory().GetKinds();

    for (UInt Index = 0; Index < Kinds.GetSize(); ++Index)
    {
        const Str Name = mSession->GetInventory().GetProperty(Kinds[Index], "name");
        const Str Icon = mSession->GetInventory().GetProperty(Kinds[Index], "icon_url");

        mOwner->DeclareItem(Kinds[Index], Name, Icon);
    }
}
```

- `GetKinds()` returns none while Steam has yet to bring the kinds. The view lives until the next call.
- `GetProperty(Kind, Key)` returns empty when the kind holds no property by the key. A value longer than 1024
  characters also comes back empty.

## Playtime drops

Steam can grant items for time played. The application declares a kind that lists what may drop and how often,
and the game asks:

```cpp
static constexpr UInt32 kDropList = 10;   // Your generator kind.

Session->GetInventory().Drop(kDropList, Inventory::Listed([this](Bool Done, ConstSpan<Inventory::Item> Stacks)
{
    for (UInt Index = 0; Index < Stacks.GetSize(); ++Index)
    {
        mOwner->AnnounceDrop(Stacks[Index].Kind, Stacks[Index].Count);
    }
}));
```

Steam decides whether anything drops. No stacks with `Done` `true` means it is too soon. Asking every few minutes
is enough.

## Consuming

```cpp
Session->GetInventory().Consume(Potion.Instance, 1,
                                Inventory::Listed([this](Bool Done, ConstSpan<Inventory::Item> Stacks)
{
    if (Done && !Stacks.IsEmpty())
    {
        // The stack as it is left. Gone is true when the last item was used.
        mOwner->UpdateStack(Stacks[0]);
    }
}));
```

Consuming is for good. Apply the item's effect in the callback, once Steam confirmed.

## Crafting

A recipe is declared on the kind it makes. The game spends stacks and names the kind to make:

```cpp
const Array<UInt64, 2> Spent  = { Iron.Instance, Wood.Instance };
const Array<UInt32, 2> Counts = { 3, 1 };

Session->GetInventory().Craft(kSword, Spent, Counts, Inventory::Listed([](Bool Done, ConstSpan<Inventory::Item> Stacks)
{
    // The stacks spent from, and the one made.
}));
```

`Spent` and `Counts` must hold the same number of entries, one count for every stack. One of the kind's recipes
must take exactly what is spent, or Steam refuses. One item of one kind is made per call.

## Prices

```cpp
Session->GetInventory().Quote(Inventory::Priced([this](Text Currency)
{
    if (Currency.IsEmpty())
    {
        return;   // Steam refused.
    }
    const Str Code = Currency;   // Such as "USD". The view lives only during the callback.

    const ConstSpan<UInt32> Kinds = mSession->GetInventory().GetKinds();

    for (UInt Index = 0; Index < Kinds.GetSize(); ++Index)
    {
        UInt64 Current = 0;
        UInt64 Base    = 0;

        if (mSession->GetInventory().GetPrice(Kinds[Index], Current, Base))
        {
            // Both are in hundredths of the currency. Base is the price before any discount.
            mOwner->ShowPrice(Kinds[Index], Code, Current, Base);
        }
    }
}));
```

`GetPrice` returns `false` for a kind Steam does not sell, and for every kind until `Quote` answered.

## Purchases

```cpp
const Array<UInt32, 1> Kinds  = { kSkin };
const Array<UInt32, 1> Counts = { 1 };

Session->GetInventory().Purchase(Kinds, Counts, Inventory::Reply([](Bool Opened)
{
    if (!Opened)
    {
        LOG_W("Shop: Steam did not open the checkout");
    }
}));
```

`Purchase` opens Steam's own checkout over the game. The callback only says whether it opened. When the player
pays, the new items arrive and `Handler::OnItems()` fires:

```cpp
void OnItems() override
{
    mOwner->RefreshInventory();   // Call Fetch again.
}
```

`OnItems` fires whenever the player's items change without the game asking.

### Purchases your own server opens

A game with its own shop server opens a transaction through Steam's web interface. Steam then asks the player to
approve it, and the game hears the answer:

```cpp
void OnPurchase(UInt64 Order, Bool Approved) override
{
    // Tell your server to finish or cancel the order it numbered.
    mOwner->ReportOrder(Order, Approved);
}
```

## Traps

- **Trusting the client.** Items a player holds are Steam's word, but a callback on the player's machine can be
  faked. A server that grants gameplay for an item needs its own check.
- **Keeping the span.** Copy the stacks you need inside the callback.
- **Mismatched spans.** `Craft` and `Purchase` assert when the two spans differ in size.
- **Using kinds before `OnKinds`.** `GetKinds()` is empty until they arrive.
