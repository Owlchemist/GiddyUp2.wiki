This wiki explains how other modders can use the mod extensions of Giddy-Up. You can either add these mod extensions through a [PatchOperationAddModExtension](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationAddModExtension), or if you are the author the original Def, you could just write it directly into the def itself using a [_MayRequire_](#MayRequire-example).

# Basic overrides
```xml
<!-- extension of ThingDef -->
<li Class="GiddyUp.Mountable" />
<li Class="GiddyUp.NotMountable" />
<li Class="GiddyUp.DrawInFront" />
```

The in-game mod options allow players to specify which animals are mountable or not, as well as swapping the draw behavior. By including these override extensions, the default assumptions are inverted. So, for example, if it would have by default allowed a monstrous animal to be mounted, the _NotMountable_ extension will prevent this default.

Animals larger than bodySize 1.2 are assumed mountable.
No assumptions are made regarding the drawing behavior, it always draws behind the pawn by default.

# Faction restrictions

```xml
<!-- extension of ThingDef -->
<li Class="GiddyUp.FactionRestrictions">
	<allowedWildAnimals>
		<li>Thrumbo</li>
		<li>Rhino</li>
	</allowedWildAnimals>
	<allowedNonWildAnimals>
		<li>Horse</li>
		<li>Ostrich</li>
	</allowedNonWildAnimals>
	<mountChance>50</mountChance>
	<wildAnimalWeight>25</wildAnimalWeight>
	<nonWildAnimalWeight>5</nonWildAnimalWeight>
</li>
```

This allows you to restrict the mounting of a specific species

# Custom mounts

```xml
<!-- extension of PawnKindDef -->
<li Class="GiddyUp.CustomMounts">
	<mountChance>50</mountChance>
	<possibleMounts>
		<li>
			<key>Horse</key>
			<value>90</value>
		</li>
		<li>
			<key>Thrumbo</key>
			<value>10</value>
		</li>
	</possibleMounts>
</li>
```

This applies to specific pawnkinds, allowing you to override what type of mount they should spawn with. You could, for example, generate cavalry units this way.

# Allowed life stages

```xml
<!-- extension of ThingDef -->
<li Class="GiddyUp.AllowedLifeStages">
	<allowedLifeStagesCSV>3,4</allowedLifeStagesCSV>
</li>
```

By default, only the final life stage is considered mountable (for most animals this would be their adult life stage). You can created a comma separated list of allowed life stages using this extension.

# Custom stats

```xml
<!-- extension of PawnKindDef -->
<li Class="GiddyUp.CustomStats">
	<speedModifier>1.0</speedModifier>
	<armorModifier>1.0</armorModifier>
	<useMetalArmor>true</useMetalArmor>
</li>
```

Used to provided bonuses to animals.

# Drawing offset

```xml
<!-- extension of ThingDef -->
<li Class="GiddyUp.DrawingOffset">
	<northOffset>(0.0, 0.0, 0.0)</northOffset>
	<southOffset>(0.0, 0.0, 0.0)</southOffset>
	<eastOffset>(0.0, 0.0, 0.0)</eastOffset>
	<westOffset>(0.0, 0.0, 0.0)</westOffset>
</li>
```

Giddy-Up will automatically attempt to sort out where the rider sits by analyzing the pixels of the sprite and trying to find where the transparency lies. In the event it doesn't get it right, you can specify the offsets manually here.

# Research restrictions

```xml
<!-- extension of ThingDef -->
<li Class="GiddyUp.ResearchRestrictions">
	<researchProjectDefs>
		<li>DragonRiding</li>
	</researchProjectDefs>
	<researchProjectDefToAttack>MountedCombat</researchProjectDefToAttack>
</li>
```
This restricts the mounting of specific species unless a research project has completed, or even multiple projects.

# Special: Allowed jobs

```xml
<li Class="GiddyUp.AllowedJobDefs" />
```

# MayRequire example
...

```xml
...
```