# /equip and /equipoh chat commands

These commands allow you to equip items from your inventory with full Conditionals support!

Because `/equip` puts items in the first slot that matches, we need also `/equipoh` for weapons that can go in either hand.

Examples:

```lua
/equip Elementium Reinforced Bulwark
```
Will equip the Elementium Reinforced Bulwark if it can be found in the inventory.

```lua
/equipoh [equipped:Shields] Iblis, Blade of the Fallen Seraph
```
Will equip Iblis, Blade of the Fallen Seraph if you currently have a shield equipped.