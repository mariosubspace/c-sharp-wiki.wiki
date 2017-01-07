### Null Coalescing Operator (??)
Returns an alternate value on null.

```cs
Card cardB = cardA ?? new Card("2C"); // If cardA is null, return new Card.
```

### Null Conditional Operator (?.)
Provides safe method access. Also known as "Elvis operator."

```cs
Card cardA = deckA?.Get(1);
```

If `deckA` turns out to be null, it will return null and not call `Get()`.