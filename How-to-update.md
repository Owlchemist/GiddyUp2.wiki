If you've got a legacy patch for the original Giddy-Up, below are a few notes on what you need to do to update:

1. Change the namespace from `GiddyUpCore` to `GiddyUp` ( the part after the `<li Class=` ).

2. Remove `Patch` from the end of all the classes ( example `FactionRestrictionsPatch` to `FactionRestrictions` ).

3. Change CSV vectors to native vectors ( example: `<southOffsetCSV>0,0,-0.2</southOffsetCSV>` to `<southOffset>(0, 0, -0.2)</southOffset>` ).

4. For `FactionRestrictions`, change CSV lists to native lists ( see: https://github.com/Owlchemist/GiddyUp2/wiki#faction-restrictions ).

5. If using a `PatchOperationFindMod`, your `li` should be `Giddy-Up 2`.

6. If using `CompProperties_Mount`'s `drawFront` bool, this is now an [extension override](https://github.com/Owlchemist/GiddyUp2/wiki#basic-overrides).