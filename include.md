<!-- include -->

Often, profiles will perform the same basic actions with slight variations or using different asset data. To avoid unnecessary repetition, Fig profiles can borrow behavior from other profiles in the same app.

`include`-ing a profile will perform all the actions defined by the included profile. Unlike `extend`-ing a profile, `file` actions performed for the included profile use the original profile's assets.

## Arguments

| Argument		| Required		| Values			| Variables*	|
| :--			| :-:			| :--				| :-:			|
| include		| Yes			| `<profile>`		| No			|

> \*`include` does not support [[variable expansion|vars]]


## Example

**expired-demo.yml**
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
