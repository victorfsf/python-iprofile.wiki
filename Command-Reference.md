# Version

**This document is for IProfile v0.3.0+.** For v0.2.1, check this [directory](https://github.com/victorfsf/python-iprofile/tree/0.2.1/docs).

# Sumary

- [IProfile Command List](#iprofile-command-list)
- [Command: ACTIVATE](#command-activate)
- [Command: ACTIVE](#command-active)
- [Command: APPEND](#command-append)
- [Command: CONFIG](#command-config)
- [Command: CREATE](#command-create)
- [Command: DEACTIVATE](#command-deactivate)
- [Command: DELETE](#command-delete)
- [Command: DJANGO](#command-django)
- [Command: GITIGNORE](#command-gitignore)
- [Command: INIT](#command-init)
- [Command: LIST](#command-list)
- [Command: POP](#command-pop)
- [Command: SHELL](#command-shell)

***

## IProfile Command List

```
Usage: iprofile [OPTIONS] COMMAND [ARGS]...

  IProfile CLI

  A CLI for handling IPython 4+ profiles startup scripts

Options:
  --version  Show the version and exit.
  --help     Show this message and exit.

Commands:
  activate    Set the active profile.
  active      Show the active profile.
  config      Create or change a settings variable for IProfile.
  create      Create a new profile.
  deactivate  Deactivate the active profile.
  delete      Completely delete the profile and its files.
  django      Open a Django shell using IProfile.
  gitignore   Add a default .gitignore file inside your iprofiles path.
  init        Initialize IProfile.
  list        Show a list of all profiles.
  shell       Open IPython with a given profile name (or the active profile).
```

***

## Command: [ACTIVATE](#command-activate)

###### Description: Set the active profile.

```
Usage: iprofile activate [OPTIONS] PROFILE

  Set the active profile.

Options:
  -p, --project TEXT  Set where IProfile will search for the given profile
                      name.
  --help              Show this message and exit.
```

##### Example:

```
$ iprofile activate autoreload
```

```
$ iprofile activate models -p global
```

```
$ iprofile activate models --project global
```

***

## Command: [ACTIVE](#command-active)

###### Description: Show the active profile.

```
Usage: iprofile active [OPTIONS]

  Show the active profile.

Options:
  --help  Show this message and exit.
```

##### Example:

```
$ iprofile active
```

***

## Command: [APPEND](#command-append)

###### Description: Append a IProfile project path to your settings.

```
Usage: iprofile append [OPTIONS] NAME PATH

  Append a IProfile project path to your settings.

Options:
  -f, --force  Forcefully append a project path.
  --help       Show this message and exit.
```

##### Example:

```
$ iprofile append global ~/.iprofiles/
```

```
$ iprofile append global ~/.iprofiles/ -f
```

```
$ iprofile append global ~/.iprofiles/ --force
```

***

## Command: [CONFIG](#command-config)

###### Description: Create or change a settings variable for IProfile.

```
Usage: iprofile config [OPTIONS] NAME VALUE

  Create or change a settings variable for IProfile.

Options:
  --help          Show this message and exit.
```

##### Examples:

```
$ iprofile config django myproject.settings
```

```
$ iprofile config path custom/path/my_profiles/
```

***

## Command: [CREATE](#command-create)

###### Description: Create a new profile.

```
Usage: iprofile create [OPTIONS] PROFILE

  Create a new profile.

Options:
  --active            Activate the new profile.
  -p, --project TEXT  Set where IProfile will search for the given profile
                      name.
  --no-ignore         Don't create the profile if there's already one with the
                      same name in any project.
  --help              Show this message and exit.
```

##### Examples:

```
$ iprofile create autoreload
```

```
$ iprofile create autoreload -p global
```

```
$ iprofile create autoreload --project global
```

```
$ iprofile create autoreload --active
```

***

## Command: [DEACTIVATE](#command-deactivate)

###### Description: Deactivate the active profile.

```
Usage: iprofile deactivate [OPTIONS]

  Deactivate the active profile.

Options:
  --help  Show this message and exit.
```

##### Example:

```
$ iprofile deactivate
```

***

## Command: [DELETE](#command-delete)

###### Description: Completely delete the profile and its files.

```
Usage: iprofile delete [OPTIONS] [PROFILE]

  Completely delete the profile and its files.

Options:
  --no-input          Take no input from the command.
  -p, --project TEXT  Set where IProfile will search for the given profile
                      name.
  --help              Show this message and exit.
```

##### Examples:

```
$ iprofile delete autoreload
```

```
$ iprofile delete autoreload -p global
```

```
$ iprofile delete autoreload --project global
```

```
$ iprofile delete --no-input
```

***
## Command: [DJANGO](#command-django)

###### Description: Open a Django shell using IProfile.

```
Usage: iprofile django [OPTIONS] [NAME] [IPYTHON_OPTIONS]...

  Open a Django shell using IProfile.

Options:
  --settings TEXT     Set the Django settings module.
  -p, --project TEXT  Set where IProfile will search for the given profile
                      name.
  --help              Show this message and exit.
```

##### Examples:

```
$ iprofile django . -- --no-autoindent --log-level=DEBUG
```

```
$ iprofile django autoreload -- --no-autoindent
```

```
$ iprofile django
```

```
$ iprofile django models -p global
```

```
$ iprofile django models --project global
```

```
$ iprofile django --settings custom.settings
```

```
$ iprofile django autoreload --settings custom.settings -- --log-level=DEBUG
```

***

## Command: [GITIGNORE](#command-gitignore)

###### Description: Add a default .gitignore file inside your iprofiles path.

```
Usage: iprofile gitignore [OPTIONS]

  Add a default .gitignore file inside your iprofiles path.

Options:
  --help  Show this message and exit.
```

##### Example:

```
$ iprofile gitignore
```

***

## Command: [INIT](#command-init)

###### Description: Initialize IProfile.

```
Usage: iprofile init [OPTIONS]

  Initialize IProfile.

Options:
  --path TEXT    Set the iprofile folder path/name.
  --active TEXT  Set the active profile.
  --help         Show this message and exit.
```

##### Examples:

```
$ iprofile init --path my_profiles
```

```
$ iprofile init --active autoreload
```

```
$ iprofile init
```

***

## Command: [LIST](#command-list)

###### Description: Show a list of all profiles.

```
Usage: iprofiles list [OPTIONS]

  Show a list of all profiles.

Options:  
  --names-only  Show only the profiles names.
  --help        Show this message and exit.
```

##### Examples:

```
$ iprofile list
```

```
$ iprofile list --names-only
```

***

## Command: [POP](#command-shell)

######  Remove a IProfile project path from your settings.

```
Usage: iprofile pop [OPTIONS] NAME

  Remove a IProfile project path from your settings.

Options:
  --help  Show this message and exit.
```

##### Example:

```
$ iprofile pop global 
```

***

## Command: [SHELL](#command-shell)

######  Open IPython with a given profile name (or the active profile).

```
Usage: iprofile shell [OPTIONS] [PROFILE] [IPYTHON_OPTIONS]...

  Open IPython with a given profile name (or the active profile).

Options:
  -p, --project TEXT  Set where IProfile will search for the given profile
                      name.
  --help              Show this message and exit.
```

##### Examples:

```
$ iprofile shell 
```

```
$ iprofile shell autoreload
```

```
$ iprofile shell models -p global
```

```
$ iprofile shell models --project global
```

```
$ iprofile shell autoreload -- --no-autoindent --log-level=DEBUG
```

```
$ iprofile shell . -- --no-autoindent --log-level=DEBUG
```

***

### [^ Back to Top ^](#)