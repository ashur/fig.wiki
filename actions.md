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

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
