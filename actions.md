# Actions

A [[profile|profiles]] is defined using a YAML-based configuration file containing a series of **actions**. Supported actions are:

| Action				| Description											|
| :--					| :--													|
| [**command**][cmd]	| Execute a raw shell command and print the output		|
| [**defaults**][def]	| Read, write and delete macOS user defaults			|
| [**file**][file]		| Create, replace or delete files						|

[cmd]: #command
[def]: #defaults
[file]: #file

All actions support optional output and error suppression:

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| ignore_errors	| No			| `true`						|
| ignore_output	| No			| `true`						|


## command

Execute a raw command and print the output.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| name			| Yes			| ex., `hello`					|
| command		| Yes			| `<command> <args>`			|


**Example Action**:
```
- name: hello
  command: echo 'hello!'
```

**Action Output**:
```
COMMAND: hello *****************************************************************
hello!
```

## defaults

Read, write and delete macOS user defaults

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| name			| Yes			| ex., `serial number`			|
| action		| Yes			| `read`, `write`, or `delete`	|

### read

Read a specific defaults key, or the entire domain.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| domain		| Yes			| ex., `com.example.Newton`		|
| key			| No			| ex., `HasLaunchedBefore`		|

**Example Action**:
```
- name: serial number
  defaults:
      action: read
      domain: com.example.Newton
      key: SerialNumber
```

**Action Output**:
```
DEFAULTS: read | com.example.Newton SerialNumber *******************************
123-456-789
```

### write

Write `value` as the value for `key` in `domain`.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| domain		| Yes			| ex., `com.example.Newton`		|
| key			| Yes			| ex., `HasLaunchedBefore`		|
| value			| Yes			| ex., `-bool TRUE`				|

**Example Action**:
```
- name: serial number
  defaults:
      action: write
      domain: com.example.Newton
      key: SerialNumber
      value: ABCD-EFGH-IJKL-MNOP
```

**Action Output**:
```
DEFAULTS: write | com.example.Newton SerialNumber ******************************
ABCD-EFGH-IJKL-MNOP
```

### delete

Remove a specific defaults key, or the entire domain.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| domain		| Yes			| ex., `com.example.Newton`		|
| key			| No			| ex., `HasLaunchedBefore`		|

**Example Action**:
```
- name: update
  defaults:
      action: delete
      domain: com.example.Newton
      key: SerialNumber
```

**Action Output**:
```
DEFAULTS: delete | com.example.Newton SerialNumber *****************************
OK
```


## file

Create, replace or delete files.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| name			| Yes			| ex., `preferences`			|

### create

Create a new file, either empty or with contents.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| create		| Yes			| ex., `~/Desktop/hello.txt`	|
| contents		| No			| ex., `Hello, world.`			|

**Example Action**:
```
- name: hello world
  file:
      create: ~/Desktop/hello.txt
      contents: Hello, world.
```

**Action Output**:
```
FILE: create | hello world *****************************************************
OK
```

### replace

Replace a file or folder.

| Argument		| Required		| Values												|
| :--			| :-:			| :--													|
| replace		| Yes			| ex., `~/Library/Preferences/com.example.Newton.plist`	|
| source		| Yes			| ex., `com.example.Newton.plist`						|

File replacement is another common action: this is how you deploy assets.

**Example Action**:
```
- name: preferences
  file:
      replace: ~/Library/Preferences/com.example.Newton.plist
      source: com.example.Newton.plist
```

**Action Output**:
```
FILE: create | hello world *****************************************************
OK
```

> 💡 Note that the `source` for replace actions does not include a path. During deployment, Fig automatically uses `~/.fig/<app>/assets/<profile>` as the base path.

### delete

Delete a file or folder.

| Argument		| Required		| Values										|
| :--			| :-:			| :--											|
| delete		| Yes			| ex., `~/Library/Application Support/Newton`	|

**Example Action**:
```
- name: application support
  file:
      delete: ~/Library/Application Support/Newton
```

**Action Output**:
```
FILE: delete | application support *********************************************
OK
```

## Using Other Profiles

Often, profiles will perform the same basic actions with slight variations or using different asset data. To avoid unnecessary repetition, Fig profiles can borrow behavior from other profiles in the same app.

### extend

`extend`-ing a profile will perform all the actions defined by the parent profile using the active profile's assets.

| Argument		| Required		| Values						|
| :--			| :-:			| :--							|
| extend		| Yes			| `<profile>`					|

```
- extend: base
```

For example, if the app `newton` has several profiles which replace:

* `~/Library/Application Support/Newton`
* `~/Library/Preferences/com.example.Newton.plist`

they can be defined in one base profile:

**upgrade-base.yml**
```
# Base profile for replacing Newton config files
---

- name: application support
  file:
      replace: ~/Library/Preferences/com.example.Newton.plist
      source: com.example.Newton.plist

- name: preferences
  file:
      replace: ~/Library/Preferences/com.example.Newton.plist
      source: com.example.Newton.plist
```

and automatically performed by using the `extend` action:

**upgrade-1.yml**
```
# Replace config files to simulate upgrade from Newton 1
---

- extend: upgrade-base
```

During deployment of `newton/upgrade-1`, Fig will perform the actions defined in `newton/upgrade-base` as though they were defined in `newton/upgrade-1`. This means that when Fig retrieves performs each `file` action, it will use `upgrade-1` assets instead of `upgrade-base`.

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