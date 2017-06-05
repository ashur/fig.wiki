A [[profile|profiles]] is defined using a YAML-based configuration file containing a series of **actions**. Supported actions are:

| Action					| Description													|
| :--						| :--															|
| [[command|command]]		| Execute a raw shell command and print the output				|
| [[defaults|defaults]]		| Read, write and delete macOS user defaults					|
| [[extend|extend]]			| Perform another profile's actions, overriding its assets		|
| [[file|file]]				| Create, modify, replace, and delete files						|
| [[include|include]]		| Perform another profile's actions								|
| [[vars|vars]]				| Define scalar key/value variables, made available to actions	|

All actions support optional output and error suppression:

| Argument		| Required		| Values		| Variables*	|
| :--			| :-:			| :--			| :-:			|
| ignore_errors	| No			| `true`		| No			|
| ignore_output	| No			| `true`		| No			|

> \*These arguments do not currently support [[variable expansion|vars]]

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
