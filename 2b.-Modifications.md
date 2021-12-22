## Function and General Use
Within a patch file, Modifications essentially define a "match" value, along with some group of [Actions](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Actions) to apply to a given subaction parameter when the match is fulfilled. A basic Mod declaration might look something like this:

>\<mod match = "00120000" evalMethod = "0">
>
>	...
>
>\</mod\>

In this declaration, "match" is a hexadecimal value which will be compared against each found parameter value to determine whether or not to execute any Actions it contains. This comparison will be done in the way specified by ["evalMethod"](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Modifications/#the-evalmethod-value), which in this instance would check if the two values are equal to each other. So, in order for the actions contained in this entry to be executed, a parameter with the value "00120000" would need to be found by one of this patch's declared [Targets](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Targets/).

## The "Match" Value and Passthroughs ('X')
When declaring modifications, it's sometimes the case that you actually only want to check *some* of a given parameter, not the whole thing. For instance, the "Graphic Effect" event's 0th parameter specifies the graphic it should spawn, and is read by the game in two halves. The first half determines the file ID that the desired graphic exists in, and the second half determines which graphic within that file to load. If we wanted to declare a mod which would trigger based only on the specified file ID of the requested graphic (ignoring what graphic within that file is requested), one would normally need to declare a mod for each possible param value. So if we were looking for all graphics in file 0x0012, we'd need to make declarations matching "00120000", "00120001", "00120002", and so on. 

To avoid this situation, you can identify individual digits of the "match" value as "passthrough" values by writing an 'X' in their place. When this is done, any passthrough digit will be be treated as identical to the corresponding digit of the parameter it's being checked against. So, in this situation, we could instead declare a single modification...

>\<mod match = "0012XXXX" evalMethod = "0">
>
>	...
>
>\</mod\>

... which identifies the second half of the "match" value as passthrough digits, allowing it to match any parameter where the first half is 0x0012, regardless of the second half. This works by treating the passthrough digits as identical to any passed in parameter; so if, for example, we were checking against a parameter value of "0012001A", the passthrough digits in our "match" value would change to match those in the param value, resulting in a "match" value of "0012001A". These two values would of course evaluate as equal, and thus trigger any Actions in this Mod. In a different scenario where we're checking against a parameter value of "001D0002", the "match" value would similarly adopt those passthrough digits and become "00120002", but because "001D0002" isn't equivalent to "00120002", none of the contained Actions will be triggered.

## The "EvalMethod" Value
This value specifies which of the available comparison methods to use when evaluating whether or not to execute a Mod's Action block. Those methods are as follows:

| Value | Method Name (Logging Appearance) | Description                                                                                                     |
|-------|----------------------------------|-----------------------------------------------------------------------------------------------------------------|
| 00    | Equal (==)                       | Evaluates to true if the parameter value and the "match" value are equivalent. This is the default value.                                      |
| 01    | Not Equal (!=)                   | Evaluates to true if the parameter value and the "match" value are not equivalent.                                  |
| 02    | Greater Than (>)                 | Evaluates to true if the parameter value is greater than the "match" value.                                     |
| 03    | Greater Than or Equal To (>=)    | Evaluates to true if the parameter value is greater than or equivalent to the "match" value.                    |
| 04    | Less Than (<)                    | Evaluates to true if the parameter value is less than the "match" value.                                        |
| 05    | Less Than or Equal To (<=)       | Evaluates to true if the parameter value is less than or equivalent to the "match" value.                       |
| 06    | Bitwise AND (BIT_AND)            | Evaluates to true if any bits are set after the parameter value is Bitwise ANDed together with the "match" value. |
| 07    | Bitwise XOR (BIT_XOR)            | Evaluates to true if any bits are set after the parameter value is Bitwise XORed together with the "match" value. |

## Optional Value: "Lock"
This value can be used to ensure that certain digits of the parameter value are returned to their original values after this Mod's Action block is executed. This is read as an 8 digit binary number, where a '1's indicate that the corresponding digit in the parameter value is locked, while a '0' indicates that the corresponding digit is non-locked. So, for instance, a Mod declaration like this...

>\<mod match = "0012XXXX" evalMethod = "0" lock = "00001111">
>
>	...
>
>\</mod\>

... would lock the final four digits of any incoming parameter values, guaranteeing that they are the same after the Action block as they were before it. Importantly, note that this *restores* locked digits to there original state *after* running through the Action block. It *will not* affect the results of any individual Action within that block.

When no "lock" value is explicitly given, the Mod will default to a value of "00000000", meaning that no digits will be locked, functionally ignoring this feature.

## Optional Value: "ExtraCondition"
This value can be used to (in addition to the usual "evalMethod" check) require that the previous Mod's match evaluated in a particular way in order for a Mod's Action block to trigger. The accepted values for this condition are as follows:

| Value | Condition Name | Description                                                                               |
|-------|----------------|-------------------------------------------------------------------------------------------|
| 00    | None           | No extra condition will be checked. This is the default value.                            |
| 01    | AND_PREV       | Requires that this Mod's "match" evaluates true, AND that the previous Mod was used.      |
| 02    | AND_NOT_PREV   | Requires that this Mod's "match" evaluates true, AND that the previous Mod was not used.  |
| 03    | OR_PREV        | Requires that this Mod's "match" evaluates true, OR that the previous Mod was used.       |
| 04    | OR_NOT_PREV    | Requires that this Mod's "match" evaluates true, OR that the previous Mod was not used.   |
| 05    | XOR_PREV       | Requires that this Mod's "match" evaluation and the previous Mod's are not the same.      |
| 06    | XOR_NOT_PREV   | Requires that this Mod's "match" evaluation and the previous Mod's are the same.          |

These can be used to create unique compound conditions, as well as chains of Mods, as seen in the example below.

>\<mod match = "0012XXXX" evalMethod = "0">
>
>	...
>
>\</mod\>
>
>\<mod match = "XXXX0010" evalMethod = "5" extraCondition = "1"/>
>
>\<mod match = "XXXX0020" evalMethod = "3" extraCondition = "3">
>
>	...
>
>\</mod\>

Following the "Graphic Effect" example established in the Passthrough section, considering incoming param values as consisting of a top half which specifies a file ID, and a bottom half which specifies a graphic within that file, this chain of mods can be thought of as accomplishing the following: 
1. If the incoming ID param value specifies a file ID of "0012", do some set of things.
2. Afterwards, if that param value *did* specify a file ID of "0012", AND the graphic it specifies within that file has an ID less than or equal to "0010"...
3. ... OR an ID greater than or equal to "0020", do some other set of things.

## Optional Value: "ParamIndexRedirect"
This value can be used to cause this Mod to consider a subaction parameter different from the one declared by the currently active Target. Importantly, note that this will cause the "match" evaluation to be based on the parameter that the Mod has been redirected to. This is particularly useful if, for instance, you wanted to check the state of multiple parameters within an instance of the found Target, as demonstrated in the following:

>\<mod match = "0012XXXX" evalMethod = "0">
>
>	...
>
>\</mod\>
>\<mod match = "00000000" evalMethod = "1" extraCondition = "1" paramIndexRedirect = "1">
>
>	...
>
>\</mod\>

Continuing the "Graphic Effect" example, we can think of the above as accomplishing the following:
1. If the incoming ID param value specifies a file ID of "0012"...
2. ... AND this subaction event's "Bone" parameter (the parameter at index 1 for "Graphic Effect" subactions) isn't equal to "00000000", do some set of things to this "Bone" parameter.

Additionally, not explicitly specifying a "paramIndexRedirect" value within a Mod will have it ignore this feature. *Very important to note: these redirects only apply to the Mod within which they're declared. If there were an additional Mod after the one with the redirect, that Mod would once again consider the one declared in the active Target, not the one redirected to in the previous Mod.* 