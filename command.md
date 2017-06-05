<!-- command -->

Execute a raw command and print the output.

## Arguments

| Argument		| Required		| Values						| Variables*	|
| :--			| :-:			| :--							| :-:			|
| name			| Yes			| ex., `hello`					| Yes			|
| command		| Yes			| `<command> <args>`			| Yes			|

> \*These arguments support [[variable expansion|vars]]

## Examples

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

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
