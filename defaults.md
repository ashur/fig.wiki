<!-- defaults -->

Read, write and delete macOS user defaults

## Arguments

| Argument		| Required		| Values						| Variables*	|
| :--			| :-:			| :--							| :-:			|
| name			| Yes			| ex., `serial number`			| Yes			|
| action		| Yes			| `read`, `write`, or `delete`	| No			|
| domain		| Yes			| ex., `com.example.Newton`		| Yes			|
| key			| No			| ex., `HasLaunchedBefore`		| Yes			|

> \*These arguments support [[variable expansion|vars]]


## Actions

### read

Read a specific defaults key, or the entire domain.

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

---

### write

Write `value` as the value for `key` in `domain`.

| Argument		| Required		| Values						| Variables*	|
| :--			| :-:			| :--							| :-:			|
| value			| Yes			| ex., `-bool TRUE`				| Yes			|

> \*This argument supports [[variable expansion|vars]]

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

---

### delete

Remove a specific defaults key, or the entire domain.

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

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
