# Getting Started

## Installation

```
$ git clone --recursive https://github.com/ashur/fig.git
```

### Requirements

Fig requires PHP 5.4 or greater

### Extra Credit

Let's say you cloned Fig to a local directory `~/tools`:

```
$ cd ~/tools
$ git clone --recursive https://github.com/ashur/fig.git
```

You'll probably want to symlink the Fig executable to a directory already on your `$PATH`:

```
$ ln -s ~/tools/fig/bin/fig /usr/local/bin/fig
```

This lets you run `fig` commands from anywhere on the command line, not just from inside the Fig repository folder.

Alternatively, you can add the repository's `bin` folder to your environment `$PATH`. For example:

```
export PATH=$PATH:$HOME/tools/fig/bin
```

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
