# A list of all available Conditionals for '/cast' macros

### Branching

Since every Conditional may fail, it might be desirable to have the ability to specify an alternative Conditional to check or a fallback ability to cast. This allows the user to chain together a set of Conditionals in an 'if-else' equivalent branch. For example:
```lua
/cast [mod:ctrl] Healing Wave; Healing Wave (Rank 1)
```
If CTRL is pressed the highest rank of Healing Wave will be casted. If it isn't rank 1 will be casted instead. You may chain together as many Conditionals as you want by just separating them with semicolons:
```lua
/cast [mod:ctrl] Healing Wave; [mod:alt] Windfury Totem; [mod:shift] Healing Wave (Rank 3); Frost Shock
```

Note, that you may use any spell you want within each Conditional. Also, there mustn't be a whitespace character after each semicolon. You may use them to improve readability.

### mod:ctrl/shift/alt

Modifier keys are a convenient way to save action bar space and make certain decisions. These can be combined by separating them using slashes `/` in between modifiers.

Examples:
```lua
/cast [mod:ctrl] Healing Wave; Healing Wave (Rank 1)
```

This will cast your highest rank of Healing Wave whenever you have the CTRL key pressed, otherwise Healing Wave rank 1.

```lua
/cast [mod:ctrl/shift] Healing Wave
```

You will cast Healing Wave when you have CTRL and SHIFT pressed.

##### Remarks:

Using my client I can not combine multiple modifiers on the same button. I have to use a second button with the desired key combination before the button gets pressed. This may be a client bug, but more research is needed.

### help / harm

The [help] condition is true when the unit can receive a beneficial effect, e.g., a healing spell. The [harm] condition is true when the unit would get an adverse effect, e.g., a damaging spell.

Example:
```lua
/cast [harm] Frost Shock; [help] Healing Wave
```

This will cast Frost Shock on hostile targets and Healing Wave on friendly targets.

### @[UnitID](http://wow.gamepedia.com/index.php?title=UnitId&oldid=204442)

Sets the target of the spell. Can be any valid Unit ID, including 'mouseover'. However, 'mouseover' requires additional work in order to work with every UnitFrame AddOn that exists. Please refer to [Compatibility List](https://github.com/DennisWG/CastModifier/wiki/UnitFrames-Compatibility) for more information.

Example:
```lua
/cast [harm @target] Frost Shock; [help @mouseover] Healing Wave
```

You will cast Frost Shock on your current target if it is considered hostile. If it isn't and your mouseover target is considered friendly, your character will cast Healing Wave on your mouseover target instead.

Additionally, this AddOn interoperates with ClassicFocus, allowing you to use @focus when you have that AddOn installed!

Example:
```lua
/cast [@mouseover] Flash Heal; [@focus] Flash Heal
```

### stance:0[/1/.../n]

Allows you to check whether or not you are in the given stance / shapeshift form. To check for multiple stances, separate their numbers with `/`. Stance numbers start at the left most stance with the number 1. Number 0 means you are in no stance.

Example (Druids):
```lua
/cast [stance:1] Enrage; Dire Bear Form
```
This macro will cast Enrage if you are in your (Dire) Bear Form. If not it will go into said Form.

Example (Warriors):
```lua
/cast [stance:1/2] Shield Bash; Defensive Stance
```
If you are in either the Battle Stance or the Defensive Stance, you will cast Shield Bash. If you are in the Berserker Stance, however, you will switch into Defensive Stance.

### [no]stealth

The Conditional will only pass when your character is stealthed. May be inverted by adding `no` in front of `stealth`.

Example:
```lua
/cast [stealth @player] Healing Touch; Shadowmeld
```

If your character is stealthed, he or she will cast Healing Touch. If your character is not stealthed, Shadowmeld will be cast instead.

### [no]combat

May only be used in combat. Can be inverted by adding `no` in front of `combat`.

Example:
```lua
/cast [nocombat] Starfire; Wrath
```

Your Oomkin will cast Starfire when you are not in combat, as an opener and Wrath afterward.

### equipped

Ensures that the given item type is equipped. Item type may be one of the following:

  - Daggers - Looks for a dagger in your mainhand
  - Fists - Looks for a fist weapon in your mainhand
  - Axes - Looks for an axe in your mainhand
  - Swords - Looks for a sword in your mainhand
  - Staffs - Looks for a staff in your mainhand
  - Maces - Looks for a mace in your mainhand
  - Polearms - Looks for a polearm in your mainhand
  - Shields - Looks for a shield in your offhand
  - Guns - Looks for a gun in your ranged slot
  - Crossbows - Looks for a crossbow in your ranged slot
  - Bows - Looks for a cow in your ranged slot
  - Thrown - Looks for a thrown weapon in your ranged slot
  - Wands - Looks for a wand in your ranged slot

Example:
```lua
/cast [equipped:Bows] Shoot Bow; [equipped:Crossbows] Shoot Crossbow; [equipped:Guns] Shoot Gun; [equipped:Thrown] Throw
```

Will use your ranged shoot ability depending on what ranged weapon you currently have equipped.

### [no]dead

May only be used when your target is dead. Can be inverted by adding `no` in front of `dead`.

Example:
```lua
/cast [dead] Resurrection; Flash Heal
```

Will cast Resurrection if your current target is dead. If it isn't you will cast Flash Heal instead.

Example:
```lua
/cast [nodead] Flash Heal; Resurrection
```

The same as above just with `nodead`.

### party

The Conditional will only fire when your target is in your party.

Example:
```lua
/cast [party] Arcane Brilliance; Arcane Intellect
```

This macro will cast Arcane Brilliance when your current target is in your party. If your target isn't, it will cast Arcane Intellect on it instead.

### raid

The Conditional will only fire when your target is in your raid.

Example:
```lua
/cast [raid] Arcane Brilliance; Arcane Intellect
```

This macro will cast Arcane Brilliance when your current target is in your raid. If your target isn't, it will cast Arcane Intellect on it instead.

### group:party/raid

The Conditional will only fire when you're in a party or raid.

Example:
```lua
/cast [group:party] Arcane Brilliance; [group:raid] Arcane Intellect
```

This macro will cast Arcane Brilliance when you are in a party. It will cast Arcane Intellect instead when you are in a raid.

### [no]buff:name, [no]debuff:name, [no]mybuff:name, [no]mydebuff:name

Ensures that you (mybuff/mydebuff) or the specified target (buff/debuff) has the given buff or debuff. May be inverted by adding a 'no' at the beginning. The name of the buff may be abbreviated and must not contain anything that isn't a letter from the English alphabet. Spaces, however, must be replaced by an underscore '_'.

Examples:
```lua
/cast [nobuff:Fortitude @mouseover] Power Word: Fortitude
```

Will cast Power Word: Fortitude on your mouseover target if no such buff could be found on it.

```lua
/cast [mybuff:Blood_Fury] Healing Wave
```

Will cast Healing Wave on your target (or yourself if no target) only while Blood Fury is active.

### power>amount, power<amount, mypower>amount, mypower<amount

Checks whether or not you (mypower) or the specified target (power) has the given amount of its power type.

Examples:
```lua
/cast [mypower>60] Heroic Strike
```

Will cast Heroic Strike when you have more than 60% rage.

```lua
/cast [harm @target power>10] Mana Burn
```

Will cast Mana Burn as long as your current target has more than 10% power.

### [my]rawpower

Behaves the same way as [my]power, except that it checks raw power values instead of percentage based ones.

Example:

```lua
/cast [myrawpower<390] Arcane Explosion(Rank 1); Arcane Explosion
```

Will cast max rank Arcane Explosion as long as you have the mana to do so and will cast Arcane Explosion Rank 1 when you don't.

### hp>amount, hp<amount, myhp>amount, myhp<amount

Checks whether or not you (myhp) or the specified target (hp) has the given amount of hit points.

Examples:
```lua
/cast [myhp<40 @player] Flash Heal; Flash heal
```

Will cast Flash Heal either on yourself when you have less than 40% health, or on your current target if you have more than that.

```lua
/cast [hp<20] Execute; Bloodthirst
```

Will cast Bloodthirst until your target has less than 20% health. At that point the macro will only cast Execute.


### type:CreatureTypeId

Checks whether the target of our action has the given CreatureTypeId.

##### Available CreatureTypeIds:
* Beast
* Critter
* Demon
* Dragonkin
* Elemental
* Giant
* Humanoid
* Mechanical
* Not specified
* Totem
* Undead

You can also use your respective localized names. E.g. `Животное` instead of `Beast` in the ruRU client or `野獸` for zhTW clients.

**Note:** I've taken the localized names from the legion version of wowwiki, so they may be incorrect. If you spot any mistakes, please forward the correctly localized names to me!

Example:

```lua
/cast [@target type:Beast] Hibernate; Entangling Roots
```

Will cast Hibernate if your current target is a Beast. If not Entangling Roots will be cast instead.

### [no]cooldown

This Conditional will only fire when the given name of a spell or item is off/on cooldown.

Example:

```lua
/cast [nocooldown:Spell_Lock] Spell Lock
```

Your Felhunter will cast `Spell Lock` when it is off cooldown.

### [no]channeled

This Conditional will only fire when you currently are [not] casting any channeled spells.

Example:

```lua
/cast [nochanneled] Shadow Bolt
```

You will cast Shadow Bolt whenever you're not casting any channeled spells.

### [no]attacks:[UnitID](http://wow.gamepedia.com/index.php?title=UnitId&oldid=204442)

This Conditional will only fire when your target's target is [not] the given [UnitID](http://wow.gamepedia.com/index.php?title=UnitId&oldid=204442).

Example:

```lua
/cast [attacks:player] {Yes}
/cast [noattacks:player] {No}
```

This will execute the Macro with the name `Yes` if your target is currently attacking you and the Macro named `No` when it is not.

### isplayer:[UnitID](http://wow.gamepedia.com/index.php?title=UnitId&oldid=204442)/isnpc:[UnitID](http://wow.gamepedia.com/index.php?title=UnitId&oldid=204442)

This Conditional will only fire when the given [UnitID](http://wow.gamepedia.com/index.php?title=UnitId&oldid=204442) is a player / npc.

Example:

```lua
/cast [isplayer:target] {Yes}
/cast [isnpc:target] {No}
```

This will execute the Macro with the name `Yes` if your target is a player and the Macro named `No` when it is not.

------------

### Combining Conditionals

In the previous examples, I've made use of the feature of combining Conditionals. You're able to combine one Conditional of each category to create an 'and' equivalent conjunction, by adding additional Conditionals, separated by white spaces, into the brackets.

Example:
```lua
/cast [mod:ctrl harm @player] Holy Light
```

You will only cast Holy Light if you have CTRL pressed and the target is hostile. It will also target your character.


