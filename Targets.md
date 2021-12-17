## Function and General Use
Patch targets are used to identify candidates for modification, and are composed of three essential components: a name, a subaction signature, and a parameter index. A target declaration within a patch file might look something like this:

	`<command name = "Graphic Effect" signature = "0x11001000" paramIndex="0"/>`

Signatures, in these declarations, are unique 4 byte long numbers which Brawl uses to identify different kinds of subaction events within moveset files. If you've ever used PSA or PSAC, you've likely seen these yourself when editing subaction paramters.

![](https://i.imgur.com/5woB05p.png)

This program uses them in the same way: scanning any provided moveset file for all instances of a given signature, then (for each found instance) locate its parameter block, and determine the value of the parameter within that block at the specified paramIndex. The found value will then be check against by each provided Modification to determine whether to make any edits to it.