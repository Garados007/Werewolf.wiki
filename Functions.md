# Functions

## Global collections

### `@character`

The full collection of all character that are enabled at the current moment.

| Info | Value |
|-|-|
| Return Type | { Character } \[1] |

### `@all_character`

The full collection of all characters.

| Info | Value |
|-|-|
| Return Type | { Character } \[1] |

### `@voting`

The full collection of all currently existing votings.

| Info | Value |
|-|-|
| Return Type | { Voting } \[1] |

### `@event`

The full collection of all currently existing events.

| Info | Value |
|-|-|
| Return Type | { Event } \[1] |

### `@sequence`

The full collection of all currently existing sequences.

| Info | Value |
|-|-|
| Return Type | { Sequence } \[1] |

## Callable functions

### `has(<item>, <label>, ...)`

Returns true if `<item>` has at least one of the listed label set.

| Info | Value |
|-|-|
| Arg `<item>` | Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event |
| Arg `<label>` | LabelType |
| Arg `...` | LabelType |
| Return Type | Bool |

### `has_not(<item>, <label>, ...)`

Returns true if `<item>` has at least one of the listed label is not set.

| Info | Value |
|-|-|
| Arg `<item>` | Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event |
| Arg `<label>` | LabelType |
| Arg `...` | LabelType |
| Return Type | Bool |

### `has_character(<character>, <type>, ...)`

Returns true if `<character>` is at least one of the listed character types.

| Info | Value |
|-|-|
| Arg `<character>` | Character |
| Arg `<type>` | CharacterType |
| Arg `...` | CharacterType |
| Return Type | Bool |

### `has_not_character(<character>, <type>, ...)`

Returns true if `<character>` is not all of the listed character types.

| Info | Value |
|-|-|
| Arg `<character>` | Character |
| Arg `<type>` | CharacterType |
| Arg `...` | CharacterType |
| Return Type | Bool |

### `set_visible(<target>, <characters>)`

If `<target>` is a character label: Makes the `<target>` visible for all `<character>`.
This ignores the default `view` function of the label.

If `<target>` is a character: Makes the true identity of `<target>` visible for all
`<character>`. This ignores the default `view` function of the character.

There is a fast path if `<character>` is not a collection but a single character.

| Info | Value |
|-|-|
| Arg `<target>` | Label, Character, TargetCharacter |
| Arg `<character>` | { Character } \[1] |
| Return Type | **mut** { Void } |

### `set_invisible(<target>, <characters>)`

If `<target>` is a character label: Makes the `<target>` no longer visible for all
`<character>`. It can still be visible due to the `view` function of the label.

If `<target>` is a character: Makes the true identity of `<target>` no longer visible
for all `<character>`.It can still be visible due to the `view` function of the
character.

There is a fast path if `<character>` is not a collection but a single character.

| Info | Value |
|-|-|
| Arg `<target>` | Label, Character, TargetCharacter |
| Arg `<character>` | { Character } \[1] |
| Return Type | **mut** { Void } |

### `labels(<target>)`

Returns all stored label to `<target>`.

| Info | Value |
|-|-|
| Arg `<target>` | Mode, Phase, Scene, Character, Voting |
| Return Type | { Label } \[1] |

### `add(<target>, <label>, <args...>)`

Create a new `<label>`, add it to `<target>` and return it for further usage.
`<args...>` is the list of all named arguments that are used to define additional meta
data of the new label. All meta data fields have to be defined at creation!

```
label MyLabel {
    with int num;
    with string name;
    // ...
}
// ...
let $newLabel = add($target, label MyLabel, num=1, name="name");
```

| Info | Value |
|-|-|
| Arg `<target>` | Mode, Phase, Scene, Character, Voting |
| Arg `<label>` | Label |
| Arg `<args...>` | Any |
| Return Type | **mut** { Label } |

### `get_with(<label>, <type>, <field>)`

Access the `<field>` of the specified `<label>` instance, which was set when adding the
label to its target. If the `<label>` is not of the given `<type>`, this will return
just an empty value which can be handled using an if-let statement.

```
label MyLabel {
    with string Name;
    //...
```

```
if let $name = get_with($label, label MyLabel, Name) {
    notify $name
}
```

| Info | Value |
|-|-|
| Arg `<label>` | Label |
| Arg `<type>` | LabelType |
| Arg `<field>` | Any |
| Return Type | Maybe { Any } |

### `remove(<target>, <label>)`

Remove all `<label>` to all `<target>`.

| Info | Value |
|-|-|
| Arg `<target>` | Mode, Phase, Scene, Character, Voting |
| Arg `<label>` | Label |
| Return Type | **mut** { Void } |

### `empty(<col>)`

Returns true if `<col>` is empty.

| Info | Value |
|-|-|
| Arg `<col>` | { Any } \[1] |
| Return Type | Bool |

### `any(<col>)`

Returns true if `<col>` contains at least one element.

| Info | Value |
|-|-|
| Arg `<col>` | { Any } \[1] |
| Return Type | Bool |

### `length(<col>)`

Returns the length of `<col>`.

| Info | Value |
|-|-|
| Arg `<col>` | { Any } \[1] |
| Return Type | Int |

### `rand(<max>)`

Returns a random number between 0 and `<max>`-1.

| Info | Value |
|-|-|
| Arg `<max>` | Int |
| Return Type | Int |

### `get(<index>, <col>)`

Returns the `<index>` element from the collection `<col>`.

| Info | Value |
|-|-|
| Arg `<index>` | Int |
| Arg `<col>` | { Any } \[1] |
| Return Type | Maybe { Any } |

### `get2(<index>, <col>)`

Returns the `<index>` collection from the nested collection `<col>`. If `<index>`
doesn't exist in `<col>` an empty collection will be returned.

| Info | Value |
|-|-|
| Arg `<index>` | Int |
| Arg `<col>` | { Any } \[2] |
| Return Type | Any |

### `shuffle(<col>)`

Shuffles all entries in `<col>` and returns a collection with all entries in random
order.

| Info | Value |
|-|-|
| Arg `<col>` | { Any } \[1] |
| Return Type | { Any } \[1] |

### `split(<count>, <col>)`

Split `<col>` in `<count>` collections and return them in a nested collection. It tries
to spread the elements evenly. If `<count>` is larger than the number of entries in
`<col>`, the last elements in the returned collection will be empty. If `<count>` is
smaller or equal zero, it will behave like you have specified `<count>`=1.

You can only split up to 2147483647 groups!

| Info | Value |
|-|-|
| Arg `<count>` | Int |
| Arg `<col>` | { Any } \[1] |
| Return Type | { Any } \[2] |

### `enabled(<character>, <state>)`

Enable or disable the specified character. The argument `<state>` is optional and if
omitted the call will just return the current value and doesn't mutate any state.

Disabling a character removes it from the collection `@character` and enabling it adds
it to the collection `@character` again. The collection `@all_character` is unchanged.

The enable state is similar to a label but it is respected by the core systems.

| Info | Value |
|-|-|
| Arg `<character>` | Character |
| Arg `<state>` | Bool |
| Return Type | **mut** { Bool } |

### `flatten(<collection>)`

Flattens the `<collection>` by concatting all contained lists.

| Info | Value |
|-|-|
| Arg `<collection>` | { Any } \[2] |
| Return Type | { Any } \[1] |

### `cancel(<voting>)`

Cancels the referenced `<voting>` instance and removes it from the game. There is no
voting result handler called.

If you cancel all existing votings and the game rule `AutoFinishRounds` is active, the
next scene will be started.

There is no need to cancel a voting in its result handler, because the voting is
automatically removed after finishing this handler.

| Info | Value |
|-|-|
| Arg `<voting>` | Voting |
| Return Type | **mut** { Void } |

## Pipeable functions

### `<col> | has(<label>, ...)`

Filters the input collection for all elements that have at least one of the listed
labels set. The returned collection type is identical to the input one.

| Info | Value |
|-|-|
| Pipe Input Type | { Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event } \[1] |
| Arg `<label>` | LabelType |
| Arg `...` | LabelType |
| Return Type | { Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event } \[1] |

### `<col> | has_not(<label>, ...)`

Filters the input collection for all elements that have at least one of the listed
labels is not set. The returned collection type is identical to the input one.

| Info | Value |
|-|-|
| Pipe Input Type | { Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event } \[1] |
| Arg `<label>` | LabelType |
| Arg `...` | LabelType |
| Return Type | { Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event } \[1] |

### `<col> | has_character(<type>, ...)`

Filters the input collection for all character that is at least one of the listed
character types.

| Info | Value |
|-|-|
| Pipe Input Type | { Character } \[1] |
| Arg `<label>` | CharacterType |
| Arg `...` | CharacterType |
| Return Type | { Character } \[1] |

### `<col> | has_not_character(<type>, ...)`

Filters the input collection for all character that is not all of the listed character
types.

| Info | Value |
|-|-|
| Pipe Input Type | { Character } \[1] |
| Arg `<label>` | CharacterType |
| Arg `...` | CharacterType |
| Return Type | { Character } \[1] |

### `<col> | filter(<name>, <action>)`

Filters the input for all elements for that `<action>` returns true. `<name>` is the
name of the variable that is only available inside `<action>`.

```
let $active = $labels | filter($lbl,
    if let $value = get_with($lbl, label MyLabel, counter) {
        $value >= 2
    } else {
        false
    }
)
```

| Info | Value |
|-|-|
| Pipe Input Type | { Any } \[1] |
| Arg `<name>` | Any |
| Arg `<action>` | Bool |
| Return Type | { Any } \[1] |

### `<col> | get(<index>)`

Returns the `<index>` element from the piped collection.

| Info | Value |
|-|-|
| Pipe Input Type | { Any } \[1] |
| Arg `<index>` | Int |
| Return Type | Maybe { Any } |

### `<col> | flatten()`

Flattens the piped collection by concatting all contained lists.

| Info | Value |
|-|-|
| Pipe Input Type | { Any } \[2] |
| Return Type | { Any } \[1] |

