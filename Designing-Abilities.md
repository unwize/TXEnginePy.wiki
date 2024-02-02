# What are Abilities?

To but it shortly, Abilities are "moves" that CombatEntities can use during combat. An Ability deals 0 or more damage, consumes an arbitrary number of Resources, and applies an arbitrary number of CombatEffects to its target.

## Formatting for Abilities

Like some other JSON strings, Abilities offer some special formatting cues for `on_use`. A "static" `on_use` value might look like:

`"on_use": "A move was used"`

You can insert a `{wielder}` shortcut and TXEngine will automatically replace that with the name of whatever CombatEntity used the Ability!

`"on_use": "{wielder} used an Ability!"`

## Formatting for CombatEffects

CombatEffects print a statement when they trigger. You can reference the name of the CombatEffect's target in its `trigger_message` with the shortcut `{target}`.

For example:

`"trigger_message": "{target} restored stamina."`

`"trigger_message": "{target} was burned and lost health!"`