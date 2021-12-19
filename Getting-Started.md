## What is This Program
This program aims to provide a relatively flexible, simple method of performing batches of similar changes to subaction event parameters within Super Smash Brothers Brawl character moveset files. At its core, this program applies these changes in three steps:

1. Locate instances of a given subaction event (or set of subaction events), and determine the location of its parameters.
2. Determine the value of a specified parameter within that set, and check it against a provided value to decide whether it should be edited.
3. Execute a series of manipulations to that parameter.

## Anatomy of a Patch
Patches for this program are defined in XML files, editable in any text editor. These files are responsible for specifying candidates for modification, criteria for evaluating whether given instances of those candidates should be edited, and series of changes to be made when that criteria is met. In the parlance of the program, those parts of a patch file are referred to as "**[Targets](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Targets)**", "**[Modifications](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Modifications)**", and "**[Actions](https://github.com/QuickLava/lavaMontyPythonReimp/wiki/Actions)**" respectively.

