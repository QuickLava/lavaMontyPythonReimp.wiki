## What is This Program
This program aims to provide a relatively flexible, simple method of performing batches of similar changes to subaction event parameters within Super Smash Brothers Brawl character moveset files. At its core, this program applies these changes in three steps:

1. Locate instances of a given subaction event (or set of subaction events), and determine the location of its parameters.
2. Determine the value of a specified parameter within that set, and check it against a provided value to decide whether it should be edited.
3. Execute a series of manipulations to that parameter.

## Useful Foreknowledge: Subaction Event Parameter Types
In Brawl, different subaction events the parameters for a subaction event can be one of 7 types.
| ID | Name        | Description                                                                                     |
|---:|-------------|-------------------------------------------------------------------------------------------------|
| 00 | Value       | Integer type. Interpreted as a simple hex number.                                        |
| 01 | Scalar      | "Float" type. Is actually just an integer, divided by 0xEA60 (60,000 in decimal). |
| 02 | Pointer     |                                                                                                 |
| 03 | Boolean     | Boolean type. Represents a true or false value, where 0 is false and 1 is true.                 |
| 04 | (4)         | Unknown type.                                                                                   |
| 05 | Variable    | Identifies a variable whose value will be used for this param.                                  |
| 06 | Requirement | Identifies a special condition.                                     

Of particular relevance for the use of this program is how each of these values is actually encoded within a moveset file, since manipulating those encoded variables is what you'll be doing with this program. 

### Type 0: Value
This is a very simple type, encoded as a plain hexadecimal number. No fancy tricks here.

### Type 1: Scalar
These are actually no different encoding-wise from the Value type, it's just a plain hex number. The only difference here is in-game interpretation; at runtime, these are divided by 0xEA60 and treated as a floating point number. So, for instance, the value 1.0 for Scalars is actually (0xEA60 * 1.0) = 0xEA60, 2.0 is (0xEA60 * 2.0) = 0x1D4C0, 0.5 is (0xEA60 / 2.0) = 0x7540, etc. 

### Type 2: Pointer
This is another plain hex integer, only these are interpreted as memory addresses in-game. Only mess with variables of this type if you know what you're doing, quite easy to point to an invalid/junk location and cause undefined behavior in-game.

### Type 3: Boolean
Once again, plain hex value, nly this time the values are typically 0x1 and 0x0, interpreted as "true" and "false" respectively.

### Type 4: (4)
I don't believe I've seen anything about this type documented anywhere. It doesn't appear in any events I've ever seen either, probably stay away from this one.

### Type 5: Variable
This is the only slightly complicated variable, encoding-wise. The variable is broken up like so:
> ABCCCCCC

A is the variable's Memory Type...
| ID | Name | Description                                                                                                      |
|---:|------|------------------------------------------------------------------------------------------------------------------|
| 00 | IC   | An Internal Constant, used by the game for holding certain global values.                                        |
| 01 | LA   | A Long-term Variable, used to hold values which need to persist between action and subaction transitions.        |
| 02 | RA   | A Short-term Variable, used to hold values which don't need to presist between action and subaction transitions. |

... B is the variable's Value Type...

| ID | Name | Description               |
|---:|------|---------------------------|
| 00 | Basic| Same as the Value type.   |
| 01 | Float| Same as the Scalar type.  |
| 02 | Bit  | Same as the Boolean type. |

... and C is the variable's ID (in hex, of course). So, the following Variable type parameter values... 

>21CCA000
>1000B1A0
>02000030

Would be parsed as an RA-Float variable with ID 0xCCA000, an LA-Basic variable with ID 0xB1A0, and an IC-Bit variable with ID 0x30.

## Useful Additional Software

## Anatomy of a Patch
Patches for this program are defined in XML files, editable in any text editor. These files are responsible for specifying candidates for modification, criteria for evaluating whether given instances of those candidates should be edited, and series of changes to be made when that criteria is met. In the parlance of the program, those parts of a patch file are referred to as "**[Targets](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Targets)**", "**[Modifications](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Modifications)**", and "**[Actions](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Actions)**" respectively.
