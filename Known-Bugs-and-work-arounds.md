### Gray button fix:

In order to fix the range and cooldown check (gray buttons), you have to write this line at the top of each macro:

`/script if nil then CastSpellByName("SPELLNAME"); end`

Make sure to replace `SPELLNAME` with the actual name of your spell.

Example:
```lua
/script if nil then CastSpellByName("Chain Heal"); end
/cast [@target help mod:alt] Chain Heal; Chain Heal(Rank 1)
```

###### Note
There is currently no way to make this work for different spells depending on conditionals

Example:
```lua
/script if nil then CastSpellByName("Chain Heal"); end
/cast [@target help] Chain Heal; Frost Shock
```

This will only activate the range and cooldown check for Chain Heal and not check Frost Shock at all!