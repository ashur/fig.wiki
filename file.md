<!-- file -->

Create, modify, replace, and delete files

## Arguments

| Argument		| Required		| Values							|  Variables*	|
| :--			| :-:			| :--								| :-:			|
| name			| Yes			| ex., `Hello, world.`				| Yes			|
| action		| Yes			| `create`, `replace`, or `delete`	| No			|
| path			| Yes			| ex., `~/Desktop/hello.txt`		| Yes			|

> \*These arguments support [[variable expansion|vars]]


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

> ✨ **New** in v0.4.1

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

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
