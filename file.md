<!-- file -->

Create, modify, replace, and delete files

## Arguments

| Argument		| Required		| Values												|  Variables*	|
| :--			| :-:			| :--													| :-:			|
| name			| Yes			| ex., `Hello, world.`									| Yes			|
| action		| Yes			| `create`, `delete`, `replace`, or `replace_string`	| No			|
| path			| Yes			| ex., `~/Desktop/hello.txt`							| Yes			|

> \*These arguments support [[variable expansion|vars]]


## Actions

### create

Create a new file, either empty or with contents.

| Argument		| Required		| Values						| Variables*	|
| :--			| :-:			| :--							| :-:		 	|
| contents		| No			| ex., `Hello, world.`			| Yes			|

> \*This argument supports [[variable expansion|vars]]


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

---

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

---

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

---

### replace_string

> ✨ **New** in v0.4.1

Replace all occurrences of a string within a file

| Argument		| Required		| Values							| Variables*	|
| :--			| :-:			| :--								| :-:			|
| string		| Yes			| `string.old`, `string.new`		| _N/A_			|
| old			| Yes			| ex., `world`, `([a-z]+)`			| Yes			|
| new			| Yes			| ex., `Dolly`, `new \1`			| Yes			|

> \*These arguments support [[variable expansion|vars]]

**Example Action**:
```
- vars:
      file_path: ~/Desktop/hello.txt

- name: hello, world
  file:
      action: create
      path: "{{ file_path }}"
      contents: "hello, world."

- name: replace "world" with "my friend"
  file:
      action: replace_string
      path: "{{ file_path }}"
      string:
          old: "world"
          new: "my friend"

- name: cat contents
  command: cat {{ file_path }}

```

**Action Output**:
```
FILE: replace_string | replace "world" with "my friend" ************************
OK

COMMAND: cat contents **********************************************************
hello, my friend.
```

#### Regular Expressions

`string.old` and `string.new` support regular expressions and back references

**Example Action**:
```
- name: 'replace "my <word>" with "<word> of mine"'
  file:
      action: replace_string
      path: "{{ file_path }}"
      string:
          old: "my (\w+)"
          new: "\1 of mine"

- name: cat contents again
  command: cat {{ file_path }}
```

**Action Output**:
```
FILE: replace_string | replace "my <word>" with "<word> of mine" ***************
OK

COMMAND: cat contents again ****************************************************
hello, friend of mine.
```

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
