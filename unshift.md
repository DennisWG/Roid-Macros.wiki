# /unshift chat command

This command allows you to leave your shapeshift form while allowing to check for all available Conditionals.

Example:

```lua
/unshift [stance:1/2/4]
```

This macro will cause you to exit your shapeshift form if you're either in [Dire] Bear Form, Aquatic Form, or Travel Form.

On its own, this might not be very useful but combined with other commands this allows you to create very compact and readable macros like these:

```lua
/unshift [stance:1/2/4]
/cast [stance:0] Cat Form; [nocombat nostealth] Prowl
```

You will exit any form other than Cat Form. Then, if you're not shapeshifted, you'll go into Cat Form. If you are, however, (and are therefore in Cat Form) you'll cast Prowl.