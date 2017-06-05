<!-- command -->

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
