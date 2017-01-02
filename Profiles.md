Fig's primary focus is on helping you quickly create, update or delete:

* Configuration files
* macOS defaults

to bring all of a Mac application's support files to a precise state.

A **profile** is single file that defines a series of [[actions|actions]] executed during deployment, and any assets used by those actions.


## Creating Profiles

To create a new profile, use `fig add`. For example, to add a profile **demo** for the app **newton**:

```
$ fig add newton/demo
```

This automatically creates the **demo.yml** profile definition file:

```
$ cat ~/.fig/newton/demo.yml
# demo
---

# A command example
- name: hello
  command: echo 'hello!'
```

and an assets folder for **demo**:

```
$ ls ~/.fig/newton/assets
demo
```

We now have a functioning profile named **newton/demo** which echoes `hello!` during deployment:

```
$ fig deploy newton/demo

COMMAND: hello *****************************************************************
hello!
```

Neat! Deploying the stock profile probably isn't what you have in mind most of the time, however, so let's take a look at customizing this new profile definition.


## Updating Profiles

Because a profile definition is just YAML, you can edit the `.yml` file in your text editor of choice. Navigate to `~/.fig`, locate the app folder and open the profile definition file.

If you have `$EDITOR` defined in your environment variables, Fig can get you up and editing even quicker:

```
$ export EDITOR=nano
$ fig edit newton/demo
```

From here, you can start adding your own custom actions. You'll want to check out the more extensive [[list of actions and their parameters|actions]], but let's talk about two you're likely to use often.


## Defining Profile Assets

Our fictional Mac app **Newton.app** uses an application support folder and a preferences `.plist` to define its own state:

* `~/Library/Application Support/Newton`
* `~/Library/Preferences/com.example.Newton.plist`

When we deploy the **newton/demo** profile, we want Fig to replace any files currently in those locations with assets we've pre-defined, bringing **Newton.app** to a known "demo" state.

Start by removing the `hello` command in the **newton/demo** profile and add the following `file` actions:

```
## Replace the current application support folder with our 'demo' folder
- name: Application Support
  file:
      action: replace
      path: ~/Library/Application Support/Newton
      source: Application Support

## Replace the current preferences .plist with our 'demo' file
- name: Preferences
  file:
	  action: replace
	  path: ~/Library/Preferences/com.example.Newton.plist
      source: com.example.Newton.plist
```

> 💡 Note that the `source` for both actions does not include a path. During deployment, Fig automatically uses `~/.fig/<app>/assets/<profile>` as the base path for files used in replacement.

Let's assume **Newton.app** is already manually configured in the state we want to call "demo". You _could_ copy `Application Support` and `com.example.Newton.plist` from their respective locations into the Fig assets folder. Or... you can let Fig do the work for you.

### Taking a Snapshot

Back on the command line, let's take a peek at our **newtwon/demo** assets folder:

```
$ ls ~/.fig/newton/assets/demo
```

Empty, as expected. Now let's tell Fig to grab snapshots of the profile assets:

```
$ fig snapshot newton/demo
Are you sure you want to overwrite the newton/demo profile assets? (y/n)
```

> 👍 We don't have anything to overwrite yet, but Fig always confirms during a `snapshot` to help avoid accidentally overwriting profile data.

Fig will inspect each of the actions in `demo.yml`. When it finds the `file:replace` actions we just created, it copies the live version of the file or folder defined by `path` to the assets folder:

```
$ ls ~/.fig/newton/assets/demo
Application Support      com.example.Newton.plist
```

### Working with macOS Defaults

We're almost done setting up the **newton/demo** profile. However, because we're replacing the entire `~/Library/Preferences/com.example.Newton.plist` file, we need to add one more action:

```
- name: Update Cache
  defaults:
      action: read
      domain: com.example.Newton
  ignore_output: true
```

This forces macOS to re-read the new preferences file after it is deployed, dumping any cached version being held by **cfprefsd**. (As you can see, it also suppresses output because we're not actually interested in printing out the entire `.plist` contents.)

> 🤓 If you're using a `defaults:write` or `defaults:delete` action to manipulate keys, you don't need to add a cache-busting action. This is only necessary after replacing or removing the entire `.plist` file with a `file:replace` or `file:delete` action.


## Deploying Profiles

We now have a fully-formed profile for a non-existent macOS application. Let's take it for an imaginary spin:

```
$ fig deploy newton/demo

FILE: replace | Application Support ********************************************
OK

FILE: replace | Preferences ****************************************************
OK

DEFAULTS: read | com.example.Newton ********************************************
OK
```

We could launch Newton at this point, and... things would look identical to how we last left it, configured in a "demo" state.

However! You could fiddle with Newton's settings, do some testing, maybe register it with a serial number and generally get things out of whack. With a quick `fig deploy newton/demo` and a Newton relaunch, we're right back to the "demo" state.


## Related

For more information on profile actions and their parameters, see [[Actions|actions]].

![Fig](http://pug.sh.s3.amazonaws.com/fig-wiki.png)
