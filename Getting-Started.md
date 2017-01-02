## Requirements

Fig requires PHP 5.4 or greater

## Steps

Clone the Fig repository to a local directory. For example, `~/tools`:

```
$ cd ~/tools
$ git clone --recursive https://github.com/ashur/fig.git
```

Next, run the `install` command:
```
$ ~/tools/fig/bin/fig install
```

This lets you run `fig` commands from anywhere on the command line, not just from inside the Fig repository folder.

By default, `fig install` will symlink the `fig` executable to `/usr/local/bin`.

> 💡 **Note** — If you would like to use a different folder on your `$PATH`, you can specify that with the `install` option `--dir=<dir>`

### man
In addition to symlinking the Fig executable, running `fig install` will configure a Fig man page:
```
$ man fig
```


![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
