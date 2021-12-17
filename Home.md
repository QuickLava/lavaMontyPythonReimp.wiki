## What is This Program
This program aims to provide a relatively flexible, simple method of performing batches of similar changes to subaction event parameters within Super Smash Brothers Brawl character moveset files. At its core, this program applies these changes in three steps:

1. Locate instances of a given subaction event (or set of subaction events), and determine the location of its parameters.
2. Determine the value of a specified parameter within that set, and check it against a provided value to decide whether it should be edited.
3. Execute a series of manipulations to that parameter.

## Anatomy of a Patch
Patches for this program are defined in XML files, editable in any text editor. These files are responsible for specifying candidates for modification, criteria for evaluating whether given instances of those candidates should be edited, and series of changes to be made when that criteria is met. In the parlance of the program, those parts of a patch file are referred to as "**Targets**", "**Modifications**", and "**Actions**" respectively.

## Targets
Patch targets are used to identify candidates for modification, and are composed of three essential components: a name, a subaction signature, and a parameter index. A target declaration within a patch file might look something like this:

	`<command name = "Graphic Effect" signature = "0x11001000" paramIndex="0"/>`

Signatures, in these declarations, are unique 4 byte long numbers which Brawl uses to identify different kinds of subaction events within moveset files. If you've ever used PSA or PSAC, you've likely seen these yourself when editing subaction paramters.

![](https://i.imgur.com/5woB05p.png)

This program uses them in the same way: scanning any provided moveset file for all instances of a given signature, then (for each found instance) locate its parameter block, and determine the value of the parameter within that block at the specified paramIndex. The found value will then be check against by each provided modification to determine whether to make any edits to it.

## Modifications
## Actions

