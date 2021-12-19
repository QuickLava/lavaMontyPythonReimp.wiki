## Function and General Use
Patch Targets are used to identify candidates for editing, and are composed of three essential components: a name, a subaction signature, and a parameter index. A target declaration within a patch file might look something like this:

>\<command name = "Graphic Effect" signature = "0x11001000" paramIndex = "0"/\>

"Signatures", in these declarations, are unique 4 byte long numbers which Brawl uses to identify different kinds of subaction events within moveset files. If you've ever used PSA or PSAC, you've likely seen these yourself when editing subaction paramters.

![](https://i.imgur.com/5woB05p.png)

This program uses them in much the same way. First, the current moveset file will be scanned for all instances of a given "signature", then (for each found instance) the parameter at the declared "paramIndex" will be found within this instance's parameter block. That parameter's value will then be passed to the [Modifcations](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Modifications) section of the current patch, where each present Mod will use it to determine whether or not its block of [Actions](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Actions) should be used.

## Optional Value: "ParamType"
Within a Target declaration, the optional "paramType" value may be used to specify that this Target should only match when the located parameter is of a specific type. So, for instance, the following declaration...

>\<command name = "Graphic Effect" signature = "0x11001000" paramIndex = "0" paramType = "0"/\>

... would only match parameters which are of type "0" (the "Value" parameter type in PSA and PSAC). When no "paramType" value is given, parameters will be treated as matches regardless of their type, and will be passed to the Modifications section as such.