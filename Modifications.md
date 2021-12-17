## Function and General Use
Within a patch file, Modifications define a match value, along with some group of Actions to apply to a given subaction parameter when the match is fulfilled. A basic modification declaration might look something like this:

>\<mod match = "0000001D"\ evalMethod = "0">
>
>	...
>
>\</mod\>

In this declaration, the "match" is a hexadecimal value which will be compared against found parameter values to determine whether to execute any actions it contains. This comparison will be done in the way specified by "evalMethod", which in this instance would check if the two values are equal to each other. So, in order for the actions contained in this entry to be executed, a parameter with the value 0x0000001D would need to be found by one of this patch's declared [Targets](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Targets/).