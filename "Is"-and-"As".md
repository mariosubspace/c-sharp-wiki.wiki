### "As" Keyword
_Null if not type._
```cs
Deck d = someObject as Deck;
if (d != null) d.Shuffle();
```

### "Is" Keyword
_False if not type._
```cs
if (someObject is Deck)
{
  ((Deck)someObject).Shuffle();
}
```