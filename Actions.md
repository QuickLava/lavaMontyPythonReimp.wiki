## Function and General Use
In a patch file, Actions exist as "children" to [Modifications](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Modifications), and are the actual edits that get applied when one of those Mods gets triggered. There can be an aribtrary number of Actions within any given Mod, and will execute in order from top to bottom when a Mod is triggered. Actions within a typical Mod might look something like this:

>\<mod match = "0012XXXX" evalMethod = "0" lock = "00001111">
>
>&nbsp;&nbsp;&nbsp;&nbsp;\<action type = "0x01" value = "017A0000"/\>
>
>\</mod\>

In this declaration, the "type" determines the kind of manipulation we'll be performing on the param value which triggered this Mod's Action block, and the "value" is, well, the value which this Action will use in making its edit. In this case, the "type" is 0x01 (the "Replace" Action) and the "value" is "017A0000", so this Action will simply replace the incoming param value with "017A0000".

Additionally, 

## The "Type" Value
As mentioned previously, the "type" value decides what sort edit a given Action will perform. The valid "type" values are outlined below:

### The "0x0_" Instructions

| Value | Instruction Name | Description                                                                          |
|-------|------------------|--------------------------------------------------------------------------------------|
| 0x00  | REP              | Replaces the incoming parameter value with "value".                                  |


### The "0xA_" Instructions (A Stands for Arithmetic) 

| Value | Instruction Name | Description                                                                          |
|-------|------------------|--------------------------------------------------------------------------------------|
| 0xA0  | INT_ADD          | Adds "value" (interpreted as an integer) to the incoming parameter value.        |
| 0xA1  | INT_SUB          | Subtracts "value" (interpreted as an integer) from the incoming parameter value. |
| 0xA2  | INT_MUL          | Multiplies the incoming parameter by "value" (interpreted as an integer).            |
| 0xA3  | INT_DIV          | Divides the incoming parameter by "value" (interpreted as an integer).               |
| 0xA4  | FLT_ADD          | Adds "value" (interpreted as a float) to the incoming parameter value.           |
| 0xA5  | FLT_SUB          | Subtracts "value" (interpreted as a float) from the incoming parameter value.    |
| 0xA6  | FLT_MUL          | Multiplies the incoming parameter by "value" (interpreted as a float).               |
| 0xA7  | FLT_DIV          | Divides the incoming parameter by "value" (interpreted as a float).                  |

### The "0xB_" Instructions (B Stands for Bitwise)

| Value | Instruction Name | Description                                                        |
|-------|------------------|--------------------------------------------------------------------|
| 0xB0  | BIT_AND          | Bitwise ANDs together "value" and the incoming parameter value.    |
| 0xB1  | BIT_OR           | Bitwise ORs together "value" and the incoming parameter value.     |
| 0xB2  | BIT_XOR          | Bitwise XORs together "value" and the incoming parameter value.    |
| 0xB3  | BIT_SHIFT_L      | Shifts the incoming parameter value to the left by "value" bits.   |
| 0xB4  | BIT_SHIFT_R      | Shifts the incoming parameter value to the right by "value" bits.  |
| 0xB5  | BIT_ROTATE_L     | Rotates the incoming parameter value to the left by "value" bits.  |
| 0xB6  | BIT_ROTATE_R     | Rotates the incoming parameter value to the right by "value" bits. |

Note: If you'd like elaboration on how specifically these work, I'd look at [this](https://en.wikipedia.org/wiki/Bitwise_operation) Wikipedia article on the subject.

### The "0xC_" Instructions (C Stands for Caution)

| Value | Instruction Name | Description                                                                       |
|-------|------------------|-----------------------------------------------------------------------------------|
| 0xC0  | RETARGET_PARAM   | Causes all subsequent Actions within this Mod to target the parameter at index "value". |
| 0xC1  | CONVERT_PARAM    | Converts the parameter currently targeted by this Mod to type "value".            |
| 0xC2  | SWAP_PARAM       | Swaps the parameter currently targeted by this Mod with the one at index "value". |

Note: These work, but I'd recommend using these with caution. Just make sure you know what you're doing with these, pay attention to the changelogs to make sure you're getting the effects you intend to.