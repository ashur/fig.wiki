<!-- vars -->

Fig supports simple variable definition via `key: value` pairs on the `vars` YAML mapping:

```yaml
- vars:
    foo: bar
```

Variables are currently limited to scalar values, including "boolean-ish" strings:

- `true`, `True`, `TRUE`, `yes`, `Yes`, `YES`
- `false`, `False`, `FALSE`, `no`, `No`, `NO`

which are evaluated to their boolean equivalents.

Many action properties support variable replacement via a placeholder string `{{ key }}`. For example, deploying this profile `hello`:

```yaml
# hello
---

- vars:
    greeting: hello
    who: world

- name: example
  command: echo '{{ greeting }} {{ who }}'
```

will result in the following output:

```
COMMAND: example *************************************************************
hello world
```

> ✏️  Variable replacement support is noted in each Action's documentation

## Precedence

Variable values defined closest to the point of deployment will override values defined by inclusion. For example, if a second profile `mundo` includes our earlier example `hello`:

```yaml
# mundo
---

- vars:
    who: mundo

- include: hello
```

deploying `mundo` will result in the following output:

```
COMMAND: example *************************************************************
hello mundo
```

Finally, if a third profile `hola` includes `mundo`:

```yaml
# hola
---

- vars:
    greeting: hola

- include: mundo
```

deploying `hola` will result in the following output:

```
COMMAND: example *************************************************************
hola mundo
```

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
