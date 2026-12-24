# Functions

## Global collections

### `@all_character`

The full collection of all characters.

| Info | Value |
|-|-|
| Return Type | { Character } \[1] |

### `@character`

The full collection of all character that are enabled at the current moment.

| Info | Value |
|-|-|
| Return Type | { Character } \[1] |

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

### `@voting`

The full collection of all currently existing votings.

| Info | Value |
|-|-|
| Return Type | { Voting } \[1] |

### `@winner`

The characters that won the game; empty while the game runs.

Only allowed inside an invariant.

| Info | Value |
|-|-|
| Return Type | { Character } \[1] |

## Callable functions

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

### `add_to_chat(<room>, <characters>)`

Adds `<characters>` (a character or a collection) to chat rooms: all rooms with the name
`"<room>"` (a text in quotes), the room with the id `<room>` or every room of a collection
of ids. Returns the ids of these rooms. A new member sees only the messages from now on;
characters who are already members stay members.

| Info | Value |
|-|-|
| Arg `<room>` | { String, ChatId } \[1] |
| Arg `<characters>` | { Character } \[1] |
| Return Type | **mut** { ChatId } \[1] |

### `any(<col>)`

Returns true if `<col>` contains at least one element.

| Info | Value |
|-|-|
| Arg `<col>` | { Any } \[1] |
| Return Type | Bool |

### `assert(<condition>, <message>, <args...>)`

Reports a broken rule if `<condition>` is false: the invariant, the place of the
`assert`, `<message>` and a readable form of `<args...>`. The extra arguments are given
by position or by name (`character = $x`); they are only computed when the assert
fails. All failed asserts of a check are reported together.

```
invariant OneMajor {
    let $majors = @character | has(label Major);
    assert(length($majors) <= 1, "at most one major", majors = $majors);
}
```

Only allowed inside an invariant.

| Info | Value |
|-|-|
| Arg `<condition>` | Bool |
| Arg `<message>` | String |
| Arg `<args...>` | Any |
| Return Type | Void |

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

### `choice(<voting>, <character>)`

The option `<character>` voted for in `<voting>`; empty if the character didn't vote. With
several options (`target multi_each`) the first one. The option compares with `==` to a
character (the option of the character) and to an option type (`option None`).

Only allowed inside an invariant.

| Info | Value |
|-|-|
| Arg `<voting>` | Voting |
| Arg `<character>` | Character |
| Return Type | Maybe { Option } |

### `empty(<col>)`

Returns true if `<col>` is empty.

| Info | Value |
|-|-|
| Arg `<col>` | { Any } \[1] |
| Return Type | Bool |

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

### `get_chat_members(<room>)`

The members of chat rooms, each character once: of all rooms with the name `"<room>"`
(a text in quotes), of the room with the id `<room>` or of every room of a collection
of ids.

| Info | Value |
|-|-|
| Arg `<room>` | { String, ChatId } \[1] |
| Return Type | { Character } \[1] |

### `get_chats(["<name>"])`

The ids of the chat rooms with the name `"<name>"` (a text in quotes), ordered by
their creation. Without a name: the ids of all chat rooms.

| Info | Value |
|-|-|
| Arg `<name>` | String |
| Return Type | { ChatId } \[1] |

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

### `has(<item>, <label>, ...)`

Returns true if `<item>` has at least one of the listed label set.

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

### `has_not(<item>, <label>, ...)`

Returns true if `<item>` has none of the listed labels set (the opposite of `has`).

| Info | Value |
|-|-|
| Arg `<item>` | Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event |
| Arg `<label>` | LabelType |
| Arg `...` | LabelType |
| Return Type | Bool |

### `has_not_character(<character>, <type>, ...)`

Returns true if `<character>` is none of the listed character types (the opposite of
`has_character`).

| Info | Value |
|-|-|
| Arg `<character>` | Character |
| Arg `<type>` | CharacterType |
| Arg `...` | CharacterType |
| Return Type | Bool |

### `labels(<target>)`

Returns all stored label to `<target>`.

| Info | Value |
|-|-|
| Arg `<target>` | Mode, Phase, Scene, Character, Voting |
| Return Type | { Label } \[1] |

### `length(<col>)`

Returns the length of `<col>`.

| Info | Value |
|-|-|
| Arg `<col>` | { Any } \[1] |
| Return Type | Int |

### `options(<voting>)`

The options of `<voting>`. An option compares with `==` to a character (the option of the
character) and to an option type:

```
for let $o = options($v) {
    if $o == option None { ... }
}
```

Only allowed inside an invariant.

| Info | Value |
|-|-|
| Arg `<voting>` | Voting |
| Return Type | { Option } \[1] |

### `pin_chat_to_current_scene(<room>)`

Pins chat rooms to the current scene: they are removed when the game leaves the scene.
`<room>` is the name of rooms (a text in quotes), an id or a collection of ids. Returns
the ids of these rooms. Outside of a scene it does nothing.

| Info | Value |
|-|-|
| Arg `<room>` | { String, ChatId } \[1] |
| Return Type | **mut** { ChatId } \[1] |

### `rand(<max>)`

Returns a random number between 0 and `<max>`-1.

| Info | Value |
|-|-|
| Arg `<max>` | Int |
| Return Type | Int |

### `remove(<target>, <label>)`

Remove all `<label>` to all `<target>`.

| Info | Value |
|-|-|
| Arg `<target>` | Mode, Phase, Scene, Character, Voting |
| Arg `<label>` | Label |
| Return Type | **mut** { Void } |

### `remove_chat(<room>)`

Removes chat rooms: all rooms with the name `"<room>"` (a text in quotes), the room
with the id `<room>` or every room of a collection of ids. Rooms that don't exist are
ignored.

| Info | Value |
|-|-|
| Arg `<room>` | { String, ChatId } \[1] |
| Return Type | **mut** { Void } |

### `remove_from_chat(<room>, <characters>)`

Removes `<characters>` (a character or a collection) from chat rooms: all rooms with the
name `"<room>"` (a text in quotes), the room with the id `<room>` or every room of a
collection of ids. Returns the ids of these rooms. Characters who aren't members are
ignored.

| Info | Value |
|-|-|
| Arg `<room>` | { String, ChatId } \[1] |
| Arg `<characters>` | { Character } \[1] |
| Return Type | **mut** { ChatId } \[1] |

### `role(<character>)`

The true role (character type) of `<character>`.

Only allowed inside an invariant.

| Info | Value |
|-|-|
| Arg `<character>` | Character |
| Return Type | CharacterType |

### `seen_role(<viewer>, <target>)`

The role (character type) the player of `<viewer>` sees for `<target>`, as the game shows
it: the true role where the game rules show it (the own role, the end of the game, the
room options for disabled players, `set_visible`), otherwise the result of the `view`
func of the target. It is always a role, e.g. the `Unknown` character of a mode.

Only allowed inside an invariant.

| Info | Value |
|-|-|
| Arg `<viewer>` | Character |
| Arg `<target>` | Character |
| Return Type | CharacterType |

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

### `shuffle(<col>)`

Shuffles all entries in `<col>` and returns a collection with all entries in random
order.

| Info | Value |
|-|-|
| Arg `<col>` | { Any } \[1] |
| Return Type | { Any } \[1] |

### `spawn_chat("<name>", <members>)`

Creates a chat room besides the chat of the scene and returns its id. `<members>` (a
character or a collection) read and write in it, alive or dead. The game master who
doesn't play reads and writes every room, and a dead player who may see all roles
reads every room. A member sees only the messages from the time they joined.

`<name>` must be a text in quotes: the client shows the text `theme.chat.<name>` of the
language files with each message of the room. Several rooms can have the same name
(e.g. one night room per witch). All rooms end with the game.

| Info | Value |
|-|-|
| Arg `<name>` | String |
| Arg `<members>` | { Character } \[1] |
| Return Type | **mut** { ChatId } |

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

### `voters(<voting>)`

The characters that are allowed to vote in `<voting>` right now.

Only allowed inside an invariant.

| Info | Value |
|-|-|
| Arg `<voting>` | Voting |
| Return Type | { Character } \[1] |

## Pipeable functions

### `<col> | filter(<variable>, <condition>)`

Filters the input for all elements for that `<condition>` returns true. `<variable>`
is the variable that is only available inside `<condition>`. The arguments can be
named: `filter(variable = $x, condition = $x != $this)`.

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
| Arg `<variable>` | Any |
| Arg `<condition>` | Bool |
| Return Type | { Any } \[1] |

### `<col> | flatten()`

Flattens the piped collection by concatting all contained lists.

| Info | Value |
|-|-|
| Pipe Input Type | { Any } \[2] |
| Return Type | { Any } \[1] |

### `<col> | get(<index>)`

Returns the `<index>` element from the piped collection. The argument can be named:
`get(index = 0)`.

| Info | Value |
|-|-|
| Pipe Input Type | { Any } \[1] |
| Arg `<index>` | Int |
| Return Type | Maybe { Any } |

### `<col> | has(<label>, ...)`

Filters the input collection for all elements that have at least one of the listed
labels set. The returned collection type is identical to the input one.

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

### `<col> | has_not(<label>, ...)`

Filters the input collection for all elements that have none of the listed labels set.
The returned collection type is identical to the input one.

| Info | Value |
|-|-|
| Pipe Input Type | { Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event } \[1] |
| Arg `<label>` | LabelType |
| Arg `...` | LabelType |
| Return Type | { Mode, Phase, Scene, Label, Character, Voting, Option, Win, Sequence, Event } \[1] |

### `<col> | has_not_character(<type>, ...)`

Filters the input collection for all character that are none of the listed character
types.

| Info | Value |
|-|-|
| Pipe Input Type | { Character } \[1] |
| Arg `<label>` | CharacterType |
| Arg `...` | CharacterType |
| Return Type | { Character } \[1] |

