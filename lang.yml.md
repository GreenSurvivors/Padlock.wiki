The language files use the [Minimessage](https://docs.advntr.dev/minimessage/) format to format any message.

With the placeholders

- argument
- player
- time

to get filled in by the plugin.

---
`sign.line.*`- Translation keys are purely visual, how the sign should appear to the player.
All important data will be saved in the PersistentDataContainer of the sign and is invisible.  
You can change how your Signs appear any time without any consequences.
The Locks will update to the new format next time they will get updated.

`sign.legacy.*` are a set of special translation keys.
These are used to import Lockette(Pro) signs.
While casing does not matter, LockettePro did allow to define a list of formats,
in order to import them all you can add a comma and optional whitespace separated
list (`sign.legacy.private=[Private],[Private2], [Private3]`)
