# Elements

Generated from the doc comments (`///`) of the logic.

## Modes

| Name | Summary |
|-|-|
| [BasicWerewolf](#mode-basicwerewolf) | The classic game: the village against the werewolves, with special villager roles and the [character Flutist](#character-flutist) as a side of its own. |

### mode BasicWerewolf

The classic game: the village against the werewolves, with special villager roles and the
[character Flutist](#character-flutist) as a side of its own.

## Characters

| Name | Summary |
|-|-|
| [Amor](#character-amor) | A villager who makes two players fall in love in the first night ([scene Amor](#scene-amor)). |
| [Angel](#character-angel) | A villager who wins alone ([win AngelWon](#win-angelwon)) if they die before the first morning. |
| [Flutist](#character-flutist) | A role of its own side that enchants one player each night ([scene Flutist](#scene-flutist)). |
| [Girl](#character-girl) | A villager who may spy on the werewolves while they choose their victim ([voting GirlSpy](#voting-girlspy)). |
| [Healer](#character-healer) | A villager who protects one player from the werewolves each night ([scene Healer](#scene-healer)). |
| [Hunter](#character-hunter) | A villager who shoots another player when they die themselves ([sequence HunterKill](#sequence-hunterkill)). |
| [Idiot](#character-idiot) | A villager whom the village spares when it votes them out ([label IdiotShowToVillage](#label-idiotshowtovillage)). |
| [OldMan](#character-oldman) | A villager who survives the first attack of the werewolves ([label OldManAdditionalLive](#label-oldmanadditionallive)). |
| [Oracle](#character-oracle) | A villager who sees the true role of one player each night ([scene OracleView](#scene-oracleview)). |
| [PureSoul](#character-puresoul) | A villager without a special power whose role everybody sees. |
| [ScapeGoat](#character-scapegoat) | A villager who dies instead of anyone else when the daily vote ends in a tie. |
| [ThreeBrothers](#character-threebrothers) | Three villagers who know each other and talk in secret each night ([scene ThreeBrothers](#scene-threebrothers)). |
| [TwoSisters](#character-twosisters) | Two villagers who know each other and talk in secret each night ([scene TwoSisters](#scene-twosisters)). |
| [Unknown](#character-unknown) | The hidden role: what a player sees instead of a role they don't know. It is never dealt. |
| [Villager](#character-villager) | A plain villager without a special power. Nobody else sees the role. |
| [Werewolf](#character-werewolf) | A werewolf: together with the other werewolves they choose a victim each night ([scene Werewolf](#scene-werewolf)). |
| [Witch](#character-witch) | A villager with one heal potion and one death potion, each usable once ([scene Witch](#scene-witch)). |

### character Amor

A villager who makes two players fall in love in the first night ([scene Amor](#scene-amor)).

If one lover dies, the other one dies of grief. The lovers win together with [win LoveWins](#win-lovewins).
Nobody else sees the role, also not another Amor: several of them act independently.

#### `func create`

Gives the Amor the right to choose the lovers once ([label AmorVoteRight](#label-amorvoteright)).

### character Angel

A villager who wins alone ([win AngelWon](#win-angelwon)) if they die before the first morning.

With an Angel in the game, the game starts with the [phase Day](#phase-day), so the Angel can die on the first
day or in the first night. Nobody else sees the role.

#### `func create`

Gives the Angel the [label AngelRight](#label-angelright) to win by an early death.

### character Flutist

A role of its own side that enchants one player each night ([scene Flutist](#scene-flutist)).

The Flutist wins alone ([win FlutistWin](#win-flutistwin)) when every other living player is enchanted by them.
Nobody else sees the role.

### character Girl

A villager who may spy on the werewolves while they choose their victim ([voting GirlSpy](#voting-girlspy)).

Spying reveals werewolves to the Girl by chance, but a werewolf may also see the Girl. Nobody else
sees the role.

### character Healer

A villager who protects one player from the werewolves each night ([scene Healer](#scene-healer)).

The same player can't be protected two nights in a row. Nobody else sees the role, also not
another Healer: several of them act independently.

### character Hunter

A villager who shoots another player when they die themselves ([sequence HunterKill](#sequence-hunterkill)).

When the villagers have lost their powers (the village killed the [character OldMan](#character-oldman)), the Hunter
dies without a shot. Nobody else sees the role.

### character Idiot

A villager whom the village spares when it votes them out ([label IdiotShowToVillage](#label-idiotshowtovillage)).

The revealed Idiot loses their vote and can't become the major. This only works while no
[character OldMan](#character-oldman) was killed; if the village kills the old man, a revealed Idiot dies too.

#### `func view`

The role is hidden until the village reveals the Idiot; then everybody sees it.

### character OldMan

A villager who survives the first attack of the werewolves ([label OldManAdditionalLive](#label-oldmanadditionallive)).

If the village kills the old man, all villagers lose their special powers for the rest of the
game ([label OldManKilledByVillage](#label-oldmankilledbyvillage)). Nobody else sees the role.

#### `func create`

Gives the old man the extra life against the werewolves.

### character Oracle

A villager who sees the true role of one player each night ([scene OracleView](#scene-oracleview)).

Nobody else sees the role, also not another Oracle: several of them act independently.

### character PureSoul

A villager without a special power whose role everybody sees.

### character ScapeGoat

A villager who dies instead of anyone else when the daily vote ends in a tie.

While the villagers have their powers, the dying scapegoat then chooses who may vote on the next
day ([voting ScapeGoat](#voting-scapegoat)). Nobody else sees the role.

### character ThreeBrothers

Three villagers who know each other and talk in secret each night ([scene ThreeBrothers](#scene-threebrothers)).

The role is played by exactly three players or none. The brothers see each other's role.

#### `func valid_usage`

The lobby only allows 0 or 3 brothers.

### character TwoSisters

Two villagers who know each other and talk in secret each night ([scene TwoSisters](#scene-twosisters)).

The role is played by exactly two players or none. The sisters see each other's role.

#### `func valid_usage`

The lobby only allows 0 or 2 sisters.

### character Unknown

The hidden role: what a player sees instead of a role they don't know. It is never dealt.

### character Villager

A plain villager without a special power. Nobody else sees the role.

### character Werewolf

A werewolf: together with the other werewolves they choose a victim each night ([scene Werewolf](#scene-werewolf)).

The werewolves see each other's role and win when only werewolves are left alive
([win OnlyWolves](#win-onlywolves)).

### character Witch

A villager with one heal potion and one death potion, each usable once ([scene Witch](#scene-witch)).

The heal potion saves a victim of the werewolves, the death potion kills a player who isn't
their victim, also the Witch themselves. Nobody else sees the role, also not another Witch: several
of them act independently.

#### `func create`

Gives the Witch both potions ([label HasHealPotion](#label-hashealpotion), [label HasDeathPotion](#label-hasdeathpotion)).

## Win conditions

| Name | Summary |
|-|-|
| [AngelWon](#win-angelwon) | An [character Angel](#character-angel) who died while they still had the [label AngelRight](#label-angelright) wins alone. |
| [Empty](#win-empty) | Nobody is left alive: the game ends without a winner. |
| [FlutistWin](#win-flutistwin) | A [character Flutist](#character-flutist) wins alone when every other living player is enchanted by them. |
| [LoveWins](#win-lovewins) | The lovers win when every living player is a lover whose partner is still alive. |
| [OnlyVillager](#win-onlyvillager) | The village wins when only villagers are left alive. |
| [OnlyWolves](#win-onlywolves) | The werewolves win when only werewolves are left alive; the dead werewolves win as well. |

### win AngelWon

An [character Angel](#character-angel) who died while they still had the [label AngelRight](#label-angelright) wins alone.

### win Empty

Nobody is left alive: the game ends without a winner.

### win FlutistWin

A [character Flutist](#character-flutist) wins alone when every other living player is enchanted by them.

### win LoveWins

The lovers win when every living player is a lover whose partner is still alive.

All living players win then, also an [character Amor](#character-amor) who is one of the lovers.

### win OnlyVillager

The village wins when only villagers are left alive.

All villagers win, also the dead ones. A living [character Werewolf](#character-werewolf) or [character Flutist](#character-flutist) blocks
it.

### win OnlyWolves

The werewolves win when only werewolves are left alive; the dead werewolves win as well.

## Phases

| Name | Summary |
|-|-|
| [Afternoon](#phase-afternoon) | The afternoon: the player the village voted out dies ([scene DayKills](#scene-daykills)). |
| [Day](#phase-day) | The day: the village elects a major and votes a player out ([scene DailyVote](#scene-dailyvote)). |
| [Morning](#phase-morning) | The morning: the victims of the night die ([scene NightKills](#scene-nightkills)). |
| [Night](#phase-night) | The night: the roles with a night power wake up one after another and the werewolves choose a victim. |

### phase Afternoon

The afternoon: the player the village voted out dies ([scene DayKills](#scene-daykills)).

### phase Day

The day: the village elects a major and votes a player out ([scene DailyVote](#scene-dailyvote)).

#### `func start`

The game starts with this phase if a player is an [character Angel](#character-angel).

### phase Morning

The morning: the victims of the night die ([scene NightKills](#scene-nightkills)).

### phase Night

The night: the roles with a night power wake up one after another and the werewolves choose a
victim.

#### `func start`

The game starts with this phase if no player is an [character Angel](#character-angel).

## Scenes

| Name | Summary |
|-|-|
| [Amor](#scene-amor) | The first night of the game: every [character Amor](#character-amor) chooses two lovers ([voting AmorSelection](#voting-amorselection)). |
| [AngelReset](#scene-angelreset) | Each morning after the night kills: the living angels lose their [label AngelRight](#label-angelright). |
| [DailyVote](#scene-dailyvote) | Each day after the major election: the village votes which player dies ([voting DailyVoting](#voting-dailyvoting)). |
| [DayKills](#scene-daykills) | In the afternoon the player the village voted out ([label DailyVictim](#label-dailyvictim)) dies ([label Killed](#label-killed)). |
| [Flutist](#scene-flutist) | Each night after the [scene Witch](#scene-witch): every living [character Flutist](#character-flutist) enchants one player ([voting FlutistSelection](#voting-flutistselection)). |
| [Healer](#scene-healer) | Each night before the werewolves: every living [character Healer](#character-healer) protects one player ([voting HealerProtection](#voting-healerprotection)). |
| [Major](#scene-major) | Each day without a major: the village elects one ([voting MajorSelection](#voting-majorselection)). |
| [NightKills](#scene-nightkills) | Each morning: the victims of the werewolves and of the witches die, unless something saved them. |
| [OracleView](#scene-oracleview) | Each night before the werewolves: every living [character Oracle](#character-oracle) looks at one player's role ([voting OracleView](#voting-oracleview)). |
| [ThreeBrothers](#scene-threebrothers) | Each night after the [scene TwoSisters](#scene-twosisters): the [character ThreeBrothers](#character-threebrothers) wake up and talk in their chat ([voting ThreeBrothers](#voting-threebrothers)). |
| [TwoSisters](#scene-twosisters) | Each night after the [scene Flutist](#scene-flutist): the [character TwoSisters](#character-twosisters) wake up and talk in their chat ([voting TwoSisters](#voting-twosisters)). |
| [Werewolf](#scene-werewolf) | Each night: the werewolves choose their victim ([voting Werewolf_SelectTarget](#voting-werewolf_selecttarget)). |
| [Witch](#scene-witch) | Each night after the werewolves: every living [character Witch](#character-witch) may use their potions. |

### scene Amor

The first night of the game: every [character Amor](#character-amor) chooses two lovers ([voting AmorSelection](#voting-amorselection)).

The scene runs while a living Amor still has the [label AmorVoteRight](#label-amorvoteright) and the villagers have their
powers. Each of these Amors talks with the game master in a chat room of their own `amor`, which
ends with the scene; nobody writes in the chat of the scene.

### scene AngelReset

Each morning after the night kills: the living angels lose their [label AngelRight](#label-angelright).

So from the first morning on, an [character Angel](#character-angel) can no longer win by dying.

### scene DailyVote

Each day after the major election: the village votes which player dies ([voting DailyVoting](#voting-dailyvoting)).

If the [character ScapeGoat](#character-scapegoat) allowed nobody to vote, this day has no vote.

### scene DayKills

In the afternoon the player the village voted out ([label DailyVictim](#label-dailyvictim)) dies ([label Killed](#label-killed)).

If that player is the [character OldMan](#character-oldman), the villagers lose their powers
([label OldManKilledByVillage](#label-oldmankilledbyvillage)) and every protection of a [character Healer](#character-healer) ends.

### scene Flutist

Each night after the [scene Witch](#scene-witch): every living [character Flutist](#character-flutist) enchants one player
([voting FlutistSelection](#voting-flutistselection)).

Each Flutist talks with the game master in a chat room of their own `flutist`, which ends with the
scene; nobody writes in the chat of the scene.

### scene Healer

Each night before the werewolves: every living [character Healer](#character-healer) protects one player
([voting HealerProtection](#voting-healerprotection)).

The scene is skipped when the villagers have lost their powers. Each Healer talks with the game
master in a chat room of their own `healer`, which ends with the scene; nobody writes in the chat
of the scene.

### scene Major

Each day without a major: the village elects one ([voting MajorSelection](#voting-majorselection)).

The scene is skipped while a living player is the [label Major](#label-major) and after the title was lost for
good ([label MajorLost](#label-majorlost)).

### scene NightKills

Each morning: the victims of the werewolves and of the witches die, unless something saved them.

A victim of the werewolves ([label WerewolfSelectedTarget](#label-werewolfselectedtarget)) is saved by the protection of a living
[character Healer](#character-healer) while the villagers have their powers, by a heal potion
([label HealPotionTarget](#label-healpotiontarget)), or else by the extra life of the [character OldMan](#character-oldman). All players who
die tonight are announced together; then the werewolves' victims and the witches' victims
([label WitchSelectedTarget](#label-witchselectedtarget)) get the [label Killed](#label-killed) label.

### scene OracleView

Each night before the werewolves: every living [character Oracle](#character-oracle) looks at one player's role
([voting OracleView](#voting-oracleview)).

The scene is skipped when the villagers have lost their powers. Each Oracle talks with the game
master in a chat room of their own `oracle`, which ends with the scene; nobody writes in the chat
of the scene.

### scene ThreeBrothers

Each night after the [scene TwoSisters](#scene-twosisters): the [character ThreeBrothers](#character-threebrothers) wake up and talk in their
chat ([voting ThreeBrothers](#voting-threebrothers)).

The scene is skipped when the villagers have lost their powers.

### scene TwoSisters

Each night after the [scene Flutist](#scene-flutist): the [character TwoSisters](#character-twosisters) wake up and talk in their chat
([voting TwoSisters](#voting-twosisters)).

The scene is skipped when the villagers have lost their powers.

### scene Werewolf

Each night: the werewolves choose their victim ([voting Werewolf_SelectTarget](#voting-werewolf_selecttarget)).

At the same time every [character Girl](#character-girl) may spy on them ([voting GirlSpy](#voting-girlspy)). Only werewolves write
in the chat of this scene.

### scene Witch

Each night after the werewolves: every living [character Witch](#character-witch) may use their potions.

A witch with the heal potion may save the werewolves' victim ([voting Witch_HealPotion](#voting-witch_healpotion)); a witch
with the death potion may kill a player ([voting Witch_DeathPotion](#voting-witch_deathpotion)). The scene is skipped
when the villagers have lost their powers. Each Witch talks with the game master in a chat room of
their own `witch`, which ends with the scene; nobody writes in the chat of the scene.

## Labels

| Name | Summary |
|-|-|
| [AmorVoteRight](#label-amorvoteright) | An [character Amor](#character-amor) who still has to choose the lovers; the [scene Amor](#scene-amor) runs while one has it. |
| [AngelRight](#label-angelright) | The right of an [character Angel](#character-angel) to win by dying; [scene AngelReset](#scene-angelreset) takes it on the first morning. |
| [DailyVictim](#label-dailyvictim) | Marks the player the village voted out today; they die in the afternoon ([scene DayKills](#scene-daykills)). |
| [EnchantedByFlutist](#label-enchantedbyflutist) | Marks a player enchanted by a [character Flutist](#character-flutist). |
| [HasDeathPotion](#label-hasdeathpotion) | The [character Witch](#character-witch) still has the death potion ([voting Witch_DeathPotion](#voting-witch_deathpotion)). |
| [HasHealPotion](#label-hashealpotion) | The [character Witch](#character-witch) still has the heal potion ([voting Witch_HealPotion](#voting-witch_healpotion)). |
| [HasRestrictedVoteRights](#label-hasrestrictedvoterights) | The game has a restricted daily vote: only the players with [label IsAllowedToVote](#label-isallowedtovote) may vote. |
| [HealPotionTarget](#label-healpotiontarget) | Marks the werewolves' victim whom a [character Witch](#character-witch) saves tonight ([scene NightKills](#scene-nightkills)). |
| [IdiotShowToVillage](#label-idiotshowtovillage) | Marks an [character Idiot](#character-idiot) whom the village voted out and spared: everybody sees their role. |
| [IsAllowedToVote](#label-isallowedtovote) | Marks a player whom the [character ScapeGoat](#character-scapegoat) allowed to vote on the next day. |
| [Killed](#label-killed) | Marks a dying player; adding it starts everything that happens at a death. |
| [LovedCrush](#label-lovedcrush) | Links a lover to their partner: if this lover dies, the `partner` dies of grief. |
| [LovedOne](#label-lovedone) | Marks a lover chosen by an [character Amor](#character-amor). |
| [Major](#label-major) | The major of the village: they break a tie in the daily vote ([voting DailyVotingByMajor](#voting-dailyvotingbymajor)). |
| [MajorLost](#label-majorlost) | The title of the major is lost for good: no major is elected any more ([scene Major](#scene-major)). |
| [OldManAdditionalLive](#label-oldmanadditionallive) | The extra life of the [character OldMan](#character-oldman): they survive the first attack of the werewolves. |
| [OldManKilledByVillage](#label-oldmankilledbyvillage) | Marks an [character OldMan](#character-oldman) whom the village killed: from then on the villagers have no powers. |
| [ProtectedByHealer](#label-protectedbyhealer) | Marks the player a [character Healer](#character-healer) protects from the werewolves ([scene NightKills](#scene-nightkills)). |
| [ScapeGoatWasKilledByVillage](#label-scapegoatwaskilledbyvillage) | Marks a [character ScapeGoat](#character-scapegoat) who dies for a tied daily vote: their death starts [sequence ScapeGoatKill](#sequence-scapegoatkill). |
| [WerewolfSelectedTarget](#label-werewolfselectedtarget) | Marks the victim of the werewolves for this night; it dies in the morning ([scene NightKills](#scene-nightkills)). |
| [WitchPotion](#label-witchpotion) | A potion that a [character Witch](#character-witch) still has; only the Witch who has it sees it. |
| [WitchSelectedTarget](#label-witchselectedtarget) | Marks the player a [character Witch](#character-witch) poisons tonight; they die in the morning ([scene NightKills](#scene-nightkills)). |

### label AmorVoteRight

An [character Amor](#character-amor) who still has to choose the lovers; the [scene Amor](#scene-amor) runs while one has it.

### label AngelRight

The right of an [character Angel](#character-angel) to win by dying; [scene AngelReset](#scene-angelreset) takes it on the first morning.

### label DailyVictim

Marks the player the village voted out today; they die in the afternoon ([scene DayKills](#scene-daykills)).

### label EnchantedByFlutist

Marks a player enchanted by a [character Flutist](#character-flutist).

#### `with character flutist`

The Flutist who enchanted the player.

#### `func view`

Only the Flutist and the players enchanted by the same Flutist see the label.

### label HasDeathPotion

*bases: [label WitchPotion](#label-witchpotion)*

The [character Witch](#character-witch) still has the death potion ([voting Witch_DeathPotion](#voting-witch_deathpotion)).

### label HasHealPotion

*bases: [label WitchPotion](#label-witchpotion)*

The [character Witch](#character-witch) still has the heal potion ([voting Witch_HealPotion](#voting-witch_healpotion)).

### label HasRestrictedVoteRights

The game has a restricted daily vote: only the players with [label IsAllowedToVote](#label-isallowedtovote) may vote.

The [voting ScapeGoat](#voting-scapegoat) sets it; it ends when the next daily vote is decided.

### label HealPotionTarget

Marks the werewolves' victim whom a [character Witch](#character-witch) saves tonight ([scene NightKills](#scene-nightkills)).

#### `with character witch`

The Witch who used the heal potion.

#### `func view`

Only the Witch who used the potion sees the label.

### label IdiotShowToVillage

Marks an [character Idiot](#character-idiot) whom the village voted out and spared: everybody sees their role.

The revealed Idiot can't vote in the [voting DailyVoting](#voting-dailyvoting) or for the major, and can't become or
inherit the [label Major](#label-major).

### label IsAllowedToVote

Marks a player whom the [character ScapeGoat](#character-scapegoat) allowed to vote on the next day.

### label Killed

Marks a dying player; adding it starts everything that happens at a death.

The player stays enabled until these sequences ran: [sequence MajorInheritance](#sequence-majorinheritance) for the
[label Major](#label-major), [sequence HunterKill](#sequence-hunterkill) for a [character Hunter](#character-hunter) while the villagers have their
powers, and [sequence ScapeGoatKill](#sequence-scapegoatkill) for a [character ScapeGoat](#character-scapegoat) who died for a tie. Then
[sequence KillCharacter](#sequence-killcharacter) disables the player. A dying [character Healer](#character-healer) ends their protection, the
partner of a lover dies of grief ([label LovedCrush](#label-lovedcrush)) unless they are already dying or are a
victim of the werewolves or a witch tonight, and if the village killed the [character OldMan](#character-oldman), a
revealed [character Idiot](#character-idiot) dies too.

### label LovedCrush

Links a lover to their partner: if this lover dies, the `partner` dies of grief.

Each lover carries this label once, naming the other lover. See [label Killed](#label-killed) for the rules of
dying of grief.

#### `with character amor`

The Amor who chose the lovers.

#### `with character partner`

The other lover.

#### `func view`

Only the partner and the Amor see the label, not the lover who carries it: so each lover sees
who their partner is.

### label LovedOne

Marks a lover chosen by an [character Amor](#character-amor).

#### `with character amor`

The Amor who chose this lover.

#### `func view`

Only the lover and their Amor see the label.

### label Major

The major of the village: they break a tie in the daily vote ([voting DailyVotingByMajor](#voting-dailyvotingbymajor)).

When the major dies, they pass the title on ([sequence MajorInheritance](#sequence-majorinheritance)).

### label MajorLost

The title of the major is lost for good: no major is elected any more ([scene Major](#scene-major)).

The game gets it when the village reveals an [character Idiot](#character-idiot) who was the major.

### label OldManAdditionalLive

The extra life of the [character OldMan](#character-oldman): they survive the first attack of the werewolves.

It is only used up if neither a [character Healer](#character-healer) nor a heal potion saved them ([scene NightKills](#scene-nightkills)).

### label OldManKilledByVillage

Marks an [character OldMan](#character-oldman) whom the village killed: from then on the villagers have no powers.

Amor, Healer, Oracle, Witch, Girl, sisters and brothers no longer act, the [character Hunter](#character-hunter) dies
without a shot, the [character ScapeGoat](#character-scapegoat) can't choose the voters, and a revealed
[character Idiot](#character-idiot) dies too.

### label ProtectedByHealer

Marks the player a [character Healer](#character-healer) protects from the werewolves ([scene NightKills](#scene-nightkills)).

The protection lasts until the Healer chooses again, dies, or the village kills the
[character OldMan](#character-oldman).

#### `with character healer`

The Healer who protects the player.

#### `func view`

Only the Healer sees the label.

### label ScapeGoatWasKilledByVillage

Marks a [character ScapeGoat](#character-scapegoat) who dies for a tied daily vote: their death starts
[sequence ScapeGoatKill](#sequence-scapegoatkill).

### label WerewolfSelectedTarget

Marks the victim of the werewolves for this night; it dies in the morning ([scene NightKills](#scene-nightkills)).

#### `func view`

Only werewolves and witches see the label.

### label WitchPotion

*abstract*

A potion that a [character Witch](#character-witch) still has; only the Witch who has it sees it.

### label WitchSelectedTarget

Marks the player a [character Witch](#character-witch) poisons tonight; they die in the morning ([scene NightKills](#scene-nightkills)).

#### `with character witch`

The Witch who used the death potion.

#### `func view`

Only the Witch who used the potion sees the label.

## Votings

| Name | Summary |
|-|-|
| [AmorSelection](#voting-amorselection) | One voting per living [character Amor](#character-amor): they choose exactly two players who fall in love. |
| [DailyVoting](#voting-dailyvoting) | The village votes which player dies today ([label DailyVictim](#label-dailyvictim)). |
| [DailyVotingByMajor](#voting-dailyvotingbymajor) | The [label Major](#label-major) decides a tied daily vote between the tied players. |
| [FlutistSelection](#voting-flutistselection) | One voting per living [character Flutist](#character-flutist): they choose a player to enchant ([label EnchantedByFlutist](#label-enchantedbyflutist)). |
| [GirlSpy](#voting-girlspy) | One voting per living [character Girl](#character-girl) during the werewolves' vote: spy ([option Spy](#option-spy)) or not. |
| [HealerProtection](#voting-healerprotection) | One voting per living [character Healer](#character-healer): they choose the player to protect this night. |
| [HunterKill](#voting-hunterkill) | The dying [character Hunter](#character-hunter) chooses a player who dies with them ([label Killed](#label-killed)). |
| [InheritMajor](#voting-inheritmajor) | The dying major chooses who inherits the [label Major](#label-major) title. |
| [MajorSelection](#voting-majorselection) | The village elects the [label Major](#label-major); a tie repeats the vote with the tied players. |
| [OracleView](#voting-oracleview) | One voting per living [character Oracle](#character-oracle): they choose a player whose true role they see from now on. |
| [ScapeGoat](#voting-scapegoat) | The dying [character ScapeGoat](#character-scapegoat) chooses the players who may vote on the next day. |
| [ThreeBrothers](#voting-threebrothers) | Keeps the [scene ThreeBrothers](#scene-threebrothers) open so the [character ThreeBrothers](#character-threebrothers) can talk: its only option [option Continue](#option-continue) has no effect. Only the brothers see the voting. |
| [TwoSisters](#voting-twosisters) | Keeps the [scene TwoSisters](#scene-twosisters) open so the [character TwoSisters](#character-twosisters) can talk: its only option [option Continue](#option-continue) has no effect. Only the sisters see the voting. |
| [Werewolf_SelectTarget](#voting-werewolf_selecttarget) | The werewolves choose their victim for this night ([label WerewolfSelectedTarget](#label-werewolfselectedtarget)). |
| [Witch_DeathPotion](#voting-witch_deathpotion) | One voting per living [character Witch](#character-witch) with the death potion: kill a player or not. |
| [Witch_HealPotion](#voting-witch_healpotion) | One voting per living [character Witch](#character-witch) with the heal potion: save the werewolves' victim or not. |

### voting AmorSelection

One voting per living [character Amor](#character-amor): they choose exactly two players who fall in love.

The lovers get [label LovedOne](#label-lovedone) and [label LovedCrush](#label-lovedcrush); the Amor may choose themselves. If the
voting ends with fewer than two players, there are no lovers. Either way the Amor loses the
[label AmorVoteRight](#label-amorvoteright). Only the Amor sees the voting.

### voting DailyVoting

The village votes which player dies today ([label DailyVictim](#label-dailyvictim)).

A revealed [character Idiot](#character-idiot) can't vote, and with [label HasRestrictedVoteRights](#label-hasrestrictedvoterights) only the players
the [character ScapeGoat](#character-scapegoat) chose vote. As long as no [character OldMan](#character-oldman) was killed, an Idiot who
is voted out is revealed instead ([label IdiotShowToVillage](#label-idiotshowtovillage)) and a revealed Idiot can't be voted
out; after that an Idiot dies like everybody else.

A tie kills a living [character ScapeGoat](#character-scapegoat); without one the [label Major](#label-major) decides
([voting DailyVotingByMajor](#voting-dailyvotingbymajor)) if they may vote today, else the vote is repeated with the tied
players.

### voting DailyVotingByMajor

The [label Major](#label-major) decides a tied daily vote between the tied players.

Everybody sees the voting. The chosen player dies in the afternoon, or is revealed if they are an
unrevealed [character Idiot](#character-idiot) (see [voting DailyVoting](#voting-dailyvoting)); without a choice nobody dies today.

### voting FlutistSelection

One voting per living [character Flutist](#character-flutist): they choose a player to enchant
([label EnchantedByFlutist](#label-enchantedbyflutist)).

The options are the living players other than the Flutist who aren't enchanted by them yet. Only
the Flutist sees the voting.

### voting GirlSpy

One voting per living [character Girl](#character-girl) during the werewolves' vote: spy ([option Spy](#option-spy)) or not.

A spying Girl learns the role of each werewolf with the chance `werewolves / living players`;
each werewolf learns the role of the Girl with the chance `1 / living players`. If the
werewolves finish their vote first, the voting is cancelled and the Girl doesn't spy. While the
villagers have lost their powers, nobody gets this voting.

### voting HealerProtection

One voting per living [character Healer](#character-healer): they choose the player to protect this night.

The options are all living players except the one this Healer protected the night before; the
Healer may choose themselves. Only the Healer sees the voting.

#### `func create`

Ends the protection of the night before.

### voting HunterKill

The dying [character Hunter](#character-hunter) chooses a player who dies with them ([label Killed](#label-killed)).

The options are the other living players who aren't dying already. Everybody sees the voting.
Only a choice announces the shot: a Hunter who doesn't choose dies quietly.

### voting InheritMajor

The dying major chooses who inherits the [label Major](#label-major) title.

The options are the living players who aren't dying and aren't a revealed [character Idiot](#character-idiot).
Everybody sees the voting. Without a result, the next day elects a new major.

### voting MajorSelection

The village elects the [label Major](#label-major); a tie repeats the vote with the tied players.

A revealed [character Idiot](#character-idiot) can neither vote nor be elected. Without a result the day has no
major and the next day elects again.

### voting OracleView

One voting per living [character Oracle](#character-oracle): they choose a player whose true role they see from now
on.

The options are all living players. Only the Oracle sees the voting.

### voting ScapeGoat

The dying [character ScapeGoat](#character-scapegoat) chooses the players who may vote on the next day.

The options are the other living players who aren't dying already; the scapegoat may choose
several or none. If they choose nobody, the next day has no daily vote. Everybody sees the
voting.

### voting ThreeBrothers

Keeps the [scene ThreeBrothers](#scene-threebrothers) open so the [character ThreeBrothers](#character-threebrothers) can talk: its only option
[option Continue](#option-continue) has no effect. Only the brothers see the voting.

### voting TwoSisters

Keeps the [scene TwoSisters](#scene-twosisters) open so the [character TwoSisters](#character-twosisters) can talk: its only option
[option Continue](#option-continue) has no effect. Only the sisters see the voting.

### voting Werewolf_SelectTarget

The werewolves choose their victim for this night ([label WerewolfSelectedTarget](#label-werewolfselectedtarget)).

The options are the living players who aren't werewolves; only werewolves vote and see the
voting, and a tie repeats it. Any result, also none, cancels the open [voting GirlSpy](#voting-girlspy) votings.

### voting Witch_DeathPotion

One voting per living [character Witch](#character-witch) with the death potion: kill a player or not.

The options are the living players who aren't the werewolves' victim, also the Witch themselves.
Choosing a player uses the potion ([label WitchSelectedTarget](#label-witchselectedtarget)). Only the Witch sees the voting.

### voting Witch_HealPotion

One voting per living [character Witch](#character-witch) with the heal potion: save the werewolves' victim or not.

The voting only exists if the werewolves chose a victim. Saving the victim uses the potion
([label HealPotionTarget](#label-healpotiontarget)). Only the Witch sees the voting.

## Options

| Name | Summary |
|-|-|
| [Continue](#option-continue) | The only option of a voting that just keeps a secret chat open ([voting TwoSisters](#voting-twosisters), [voting ThreeBrothers](#voting-threebrothers)). |
| [None](#option-none) | Choose nobody: the player doesn't use their power this time ([voting GirlSpy](#voting-girlspy), [voting Witch_HealPotion](#voting-witch_healpotion), [voting Witch_DeathPotion](#voting-witch_deathpotion)). |
| [Spy](#option-spy) | The [character Girl](#character-girl) spies on the werewolves ([voting GirlSpy](#voting-girlspy)). |

### option Continue

The only option of a voting that just keeps a secret chat open ([voting TwoSisters](#voting-twosisters),
[voting ThreeBrothers](#voting-threebrothers)).

### option None

Choose nobody: the player doesn't use their power this time ([voting GirlSpy](#voting-girlspy),
[voting Witch_HealPotion](#voting-witch_healpotion), [voting Witch_DeathPotion](#voting-witch_deathpotion)).

### option Spy

The [character Girl](#character-girl) spies on the werewolves ([voting GirlSpy](#voting-girlspy)).

## Sequences

| Name | Summary |
|-|-|
| [HunterKill](#sequence-hunterkill) | The last shot of a dying [character Hunter](#character-hunter) ([voting HunterKill](#voting-hunterkill)); [label Killed](#label-killed) starts it while the villagers have their powers. |
| [KillCharacter](#sequence-killcharacter) | Disables a killed player after all other sequences of their death are done. |
| [MajorInheritance](#sequence-majorinheritance) | A dying major passes the title on ([voting InheritMajor](#voting-inheritmajor)); then they lose it. |
| [ScapeGoatKill](#sequence-scapegoatkill) | The last decision of a [character ScapeGoat](#character-scapegoat) who died for a tied vote ([voting ScapeGoat](#voting-scapegoat)). |

### sequence HunterKill

The last shot of a dying [character Hunter](#character-hunter) ([voting HunterKill](#voting-hunterkill)); [label Killed](#label-killed) starts it while
the villagers have their powers.

### sequence KillCharacter

Disables a killed player after all other sequences of their death are done.

The dead talk in their own chat room `dead`: the first death opens it, later deaths join it.

### sequence MajorInheritance

A dying major passes the title on ([voting InheritMajor](#voting-inheritmajor)); then they lose it.

If no other living player who isn't dying and isn't a revealed [character Idiot](#character-idiot) is left, the
title just ends and the next day elects a new major.

### sequence ScapeGoatKill

The last decision of a [character ScapeGoat](#character-scapegoat) who died for a tied vote ([voting ScapeGoat](#voting-scapegoat)).

The scapegoat only decides while the villagers have their powers.

## Template functions

### `template func end_vote_restriction()`

Ends the restriction of the scapegoat: everybody may vote again, also the voters the scapegoat
chose lose their mark.

### `template func group_valid_usage($count, $old, $size)`

The `valid_usage` of a role that is played by a group of `$size` players: the number goes
from 0 to `$size` and back, other numbers keep the old one.

- **Argument** $count the new number of the role
- **Argument** $old the old number of the role
- **Argument** $size the number of players in the group

### `template func reveal_idiot($idiot)`

The village spares the voted-out idiot and reveals them: they lose their vote. If they were the major,
the title is lost for good and no major is elected any more.

### `template func villager_powers_active()`

True until the village kills the [character OldMan](#character-oldman): then the villagers lose their special
powers.
