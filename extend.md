<!-- extend -->

Often, profiles will perform the same basic actions with slight variations or using different asset data. To avoid unnecessary repetition, Fig profiles can borrow behavior from other profiles in the same app.

`extend`-ing a profile will perform all the actions defined by the parent profile using the active profile's assets.

## Arguments

| Argument		| Required		| Values			| Variables*	|
| :--			| :-:			| :--				| :-:			|
| extend		| Yes			| `<profile>`		| No			|

> \*`extend` does not support [[variable expansion|vars]]

```
- extend: base
```


## Example

For example, if the app `newton` has several profiles which replace the same files and folders:

* `~/Library/Application Support/Newton`
* `~/Library/Preferences/com.example.Newton.plist`

the `file` actions can be defined in one base profile:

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

and automatically inherited and performed by using the `extend` action:

**upgrade-1.yml**
```
# Replace config files to simulate upgrade from Newton 1
---

- extend: upgrade-base
```

During deployment of `newton/upgrade-1`, Fig will perform the actions defined in `newton/upgrade-base` as though they were defined in `newton/upgrade-1`. This means that when Fig retrieves performs each `file` action, it will use `upgrade-1` assets instead of `upgrade-base`.

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
