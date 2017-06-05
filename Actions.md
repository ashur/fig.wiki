A [[profile|profiles]] is defined using a YAML-based configuration file containing a series of **actions**. Supported actions are:

| Action					| Description													|
| :--						| :--															|
| [[command|command]]		| Execute a raw shell command and print the output				|
| [[defaults|defaults]]		| Read, write and delete macOS user defaults					|
| [[extend|extend]]			| Perform another profile's actions, overriding its assets		|
| [**file**][file]		| Create, modify, replace, and delete files						|
| [**include**][incl]	| Perform another profile's actions								|
| [**vars**][vars]		| Define scalar key/value variables								|

[file]: #file
[incl]: #include
[vars]: #vars

All actions support optional output and error suppression:

| Argument		| Required		| Values		| Variables*	|
| :--			| :-:			| :--			| :-:			|
| ignore_errors	| No			| `true`		| No			|
| ignore_output	| No			| `true`		| No			|

> \*These arguments do not currently support [[variable expansion|vars]]


## file

Create, replace or delete files.

| Argument		| Required		| Values							|
| :--			| :-:			| :--								|
| name			| Yes			| ex., `Hello, world.`				|
| action		| Yes			| `create`, `replace`, or `delete`	|
| path			| Yes			| ex., `~/Desktop/hello.txt`		|

### create

Create a new file, either empty or with contents.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| contents		| No			| ex., `Hello, world.`			|

**Example Action**:
```
- name: Hello, world.
  file:
      action: create
      path: ~/Desktop/hello.txt
      contents: Hello, world.
```

**Action Output**:
```
FILE: create | hello world *****************************************************
OK
```

### delete

Delete a file or folder.

**Example Action**:
```
- name: application support
  file:
      action: delete
      path: ~/Library/Application Support/Newton
```

**Action Output**:
```
FILE: delete | application support *********************************************
OK
```

### replace

Replace a file or folder.

| Argument		| Required		| Values							|
| :--			| :-:			| :--								|
| source		| Yes			| ex., `com.example.Newton.plist`	|


File replacement is another common action: this is how you deploy assets.

**Example Action**:
```
- name: preferences
  file:
      action: replace
      path: ~/Library/Preferences/com.example.Newton.plist
      source: com.example.Newton.plist
```

**Action Output**:
```
FILE: replace | preferences *****************************************************
OK
```

> 💡 Note that the `source` for replace actions does not include a path. During deployment, Fig automatically uses `~/.fig/<app>/assets/<profile>` as the base path.

### replace_string

Replace a string within a file

| Argument		| Required		| Values							|
| :--			| :-:			| :--								|
| source		| Yes			| ex., `com.example.Newton.plist`	|


File replacement is another common action: this is how you deploy assets.

**Example Action**:
```
- name: preferences
  file:
      action: replace
      path: ~/Library/Preferences/com.example.Newton.plist
      source: com.example.Newton.plist
```

**Action Output**:
```
FILE: replace | preferences *****************************************************
OK
```

### include

`include`-ing a profile will perform all the actions defined by the included profile. Unlike `extend`-ing a profile, `file` actions performed for the included profile use the original profile's assets.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| include		| Yes			| `<profile>`					|

**Example: expired-demo.yml**
```
- include: base

- name: Serial Number
  defaults:
        action: delete
        domain: com.example.Newton
        key: SerialNumber
  ignore_errors: true
```

This `newton/expired-demo` profile performs all the actions in `newton/base` first, then an additional `defaults` action.

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
