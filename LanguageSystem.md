# Language System

The language system is pretty simple and contains a bunch of yaml files. Those
files are then later validated by the tool `LangConv` and converted into json
files can be read by the UI.

## Language Index

This is a special file located at `/content/lang/raw/index.yml` and has each
language, icon and theme registered. Only languages that are listed in the
`languages` root node are available for the user.

Each supported language has to have an icon assigned in the `icons` root node.
The icon is just the name of the file in the
`/content/vendor/flag-icon-css/flags/4x3/` directory without the `.svg`
extension.

All modes are listed in the `modes` root node and can have one or more themes.
The key of the mode is the same as the full path of the mode class from the
implementation.

All themes of a mode share the same implementation and works essentially the
same. There is only a difference in the strings and icons in the UI.

Each theme can have multiple configuration asside from the title:

- `default`: Specifies the default theme that provides all strings that are not
  set in the current one. This is usefull if the theme only overrides some
  specific strings. You can build up a dependency chain but it is not allowed to
  create a circular reference.
- `enabled`: Disables the theme. This theme is just ignored by the tool
  `LangConv` and not validated. There is no output generated for this theme.
  Usefull if you just want to test that shouldn't go to production.
- `ignore_character`: Ignores a list of characters. These characters are no
  longer available for selection in the UI. This is usefull if you want to omit
  certain characters from a theme because they do not fit your intention for
  this one.

  There is no check on the server side if the user somehow selected a character
  that is not available for the current theme. This won't break the game mode
  but it is very likely that the user would see broken strings.

## Language files

These are yaml files that are only allowed to contain: comments, objects and
strings. The objects build up a path to those strings that are later asked by
the UI.

Some of those paths are just predefined by the UI and some of them are
influenced by the current game mode (e.g. the name of a character).

In the directory `/content/lang/raw/game/` are all game related yaml files
located. These are later merged and file name have the format
`<name>.<lang>.yml`. `<name>` is just a name to describe the content and has no
special meaning. `<lang>` is the language identifier as used in the language
index.

All game mode related files are located in the directory
`/content/lang/raw/modes/<mode>/` with `<mode>` the full class name of the game
mode class from the implementation. In this directory you have a bunch of files
with the name `<theme-id>.<name>.<lang>.yml`. `<theme-id>` is the id of the
theme as specified in the language index. `<name>` describes the content and has
no special meaning. `<lang>` is the language identifier as used in the language
index.

If a string is defined in the game files and in the theme, the UI will always
show the string from the theme. If a string is not found in any files, a
replacement will be shown that just shows the expected path.

Some strings do allow the insertion of variables like `{name}`. They will be
injected at those positions. For example, lets say we have a string
`Hello {name}!` with the variable `{name}` set to `World`. This would result in
`Hello World!`.

The following paths have a predefined special meaning. All dots represent
separation of objects.

- `theme.event.player-notification.<name>`: A notification that was sent with
  `notify character <name>(...);` with `<name>` the notification name.
- `theme.label.<label>`: A label `<label>` that can be assigned to a character.
- `theme.phase.<phase>`: A phase `<phase>`
- `theme.scene.<scene>`: A scene `<scene>`
- `theme.character.<char>.name`: A character `<char>`
- `theme.character.<char>.info`: The description of the character `<char>`
- `theme.sequence.<seq>.name`: A sequence `<seq>`
- `theme.sequence.<seq>.init`: The string that is shown if the `<seq>` is not
  already started.
- `theme.sequence.<seq>.step.<step>`: The step `<step>` of the sequence `<seq>`
- `theme.sequence.default.*`: Default settings for any sequence.
- `theme.voting.<voting>.title`: The name of the voting `<voting>`
- `theme.voting.default.options.<opt>`: The default string for the option
  `<option>`
- `theme.voting.<voting>.options.<opt>`: Overrides the string for the option
  `<option>` in the voting `<voting>`
- `theme.voting.default.options.character`: Special option that selects a
  character. Can also be overwritten by a voting. Has a variable `{name}` with
  the name of the player of the character.
- `theme.voting.default.options.stop-voting`: Special option to stop a voting.
  Can also be overwritten by a voting.

## Building language files

After all changes are done, all yaml language files has to be validated by the
tool `LangConv` and the resulting json language files will be build. These files
will be shipped and can be read by the UI.

In the simplest form you can do this by executing the following command in the
project directory:

```bash
dotnet run --project tools/LangConv/LangConv.csproj -d content/lang
```

But doing this will result in some errors, because the game mode information
files are missing. You have first to execute `LogicCompiler` with the
`--write-info` or `--write-info-path` flag to generate the information files for
the game logic. After this you can just append the information files with a
`--mode` option to the `LangConv` call and everything works:

```bash
dotnet run --project tools/LangConv/LangConv.csproj -d content/lang \
    --mode path/to/info1.json \
    --mode path/to/info2.json
```

The log output will probably contain lots of warning because some strings are
not defined in certain themes that extends other themes. To silence them you
just have to add the flag `--no-print-missing-lang-string-warning` to the
`LangConv` call.
