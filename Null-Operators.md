### Null Coalescing Operator
_Returns an alternate value on null._

`??`

```cs
Card cardB = cardA ?? new Card("2C"); // If cardA is null, return new Card.
```

### Null Conditional Operator
_Provides safe method access. Also known as "Elvis operator."_

`?.` and `?[]`  

```cs
Card cardA = deckA?.Get(1);
Card cardB = deckA?[2];
```

If `deckA` turns out to be null, it will return null and not call `Get()` or do the array access.