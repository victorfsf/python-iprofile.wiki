# Version

**This document is for IProfile v0.3.0+.** For v0.2.1, check this [directory](https://github.com/victorfsf/python-iprofile/tree/0.2.1/docs).

# Sumary

- [Installation](#installation)
- [Why use it?](#why-use-it)
- [Usage](#usage)
    - [Running IProfile](#running-iprofile)
    - [Initializing IProfile](#initializing-iprofile)
    - [Creating a new Profile](#creating-a-new-profile)
        - [Editing the startup files](#editing-the-startup-files)
    - [Opening IPython shell](#opening-ipython-shell)
        - [Activating a Profile](#activating-a-profile)
        - [Deactivating a Profile](#deactivating-a-profile)
        - [Checking which Profile is active](#checking-which-profile-is-active)
        - [Using IPython Options](#using-ipython-options)
        - [Using the Django shell](#using-the-django-shell)
    - [Appending Projects](#appending-projects)
    - [Deleting Profiles](#deleting-profiles)
    - [Listing Profiles](#listing-profiles)

## Installation

Install via pip:

```
$ pip install python-iprofile
```

## Why use it?

- IProfile will provide you with a portable way of creating and managing your IPython profiles: instead of importing everything via `%cpaste` or line by line, all you need to do is create a profile, edit it with your scripts/configurations and run it by using the provided CLI.

- **IProfiles can be a part of your project**, so contributors can simply use the profiles you created.

- If you use Django, you can easily set up a profile to run with the [django shell](#using-the-django-shell).

- **Simple setup and configuration:** the profiles you create will show in your project's directory. Just edit or add files to your profiles' `startup` folder and then run the [shell](#opening-ipython-shell).

# Usage

Bellow you'll find instructions on how to properly use the CLI. If you need a more organized way to learn about the commands, check the [Command Reference](/victorfsf/python-iprofile/wiki/command-Reference) page. Also, check out the [Scripts](https://github.com/victorfsf/python-iprofile/wiki/Scripts/) page for some pre-made scripts, the [Configuration](https://github.com/victorfsf/python-iprofile/wiki/Configuration) page to understand how the configuration files work and the [Changelog](https://github.com/victorfsf/python-iprofile/wiki/Changelog) page for some changes and new features.

## Running IProfile

```
$ iprofile [--help]
```

###### Output:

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

## Initializing IProfile

First, let's create our `iprofile.yml` file, by running:

```
$ iprofile init
```

You can also set a custom path for your profiles:

```
$ iprofile init --path custom/path/for/my/profiles/
```

###### Output:

```
Successfully initialized IProfile at 'iprofiles'.
```

## Creating a new Profile

Let's consider a project named `potatoes` and I want to create a new profile to activate the IPython's `%autoreload` config.

```
$ iprofile create autoreload
```

###### Output:

```
[IProfileCreate] Generating default config file: u'/path/to/potatoes/iprofiles/autoreload/'
Created a new Profile 'autoreload'!
Profile 'autoreload' successfully activated!
```

If this was your first profile, IProfile will automatically activate it (in other words, it will set it as the default profile).

#### Editing the startup files

Once you create your profile, you'll see a folder `iprofiles` in your project's root directory. Here's how it will look like for a profile called `autoreload`:

```
iprofiles
└── autoreload
    ├── ipython_config.py
    └── startup
        ├── 00_config.ipy
        ├── 01_scripts.py
        └── README
```

The `*.py` and `*.ipy` files are empty by default, so you'll need to edit the ones you need. Let's put the `%autoreload` config inside the `00_config.ipy` file:

```
%load_ext autoreload
%autoreload 2
```

You can also add new files to the `startup` folder, just have in mind that IPython will execute them in a numerical/alphabetical order.

## Opening IPython shell

Once you have a profile, you can simply run the command bellow to open the IPython shell with your profile settings.

```
$ iprofile shell autoreload
``` 

#### Activating a Profile

Activating a profile will give you the power to open the shell without typing the profile's name.

```
$ iprofile activate autoreload
``` 

Once activated, all you got to do to open the shell with your profile settings is:

```
$ iprofile shell
``` 

#### Deactivating a Profile

If you want to deactivate the profile, just run:

```
$ iprofile deactivate
``` 

#### Checking which Profile is active

To see which profile is active, run:

```
$ iprofile active
``` 

#### Using IPython Options

The IPython shell comes with a load of optional parameters to use, which can be called through the shell command by running:

```
$ iprofile shell autoreload -- [IPython Options]
```

So, if you want to use the `--no-autoindent` and `--log-level=DEBUG` options:

```
$ iprofile shell autoreload -- --no-autoindent --log-level=DEBUG
```

**IMPORTANT**: If the profile name is not defined, put a dot before using the IPython options:

```
$ iprofile shell . -- --confirm-exit
```

#### Using the Django shell

*Only tested with Django 1.7+.*

You can also open a Django shell by setting the `django` config on `iprofile.yml`:

```
$ iprofile config django path.to.settings
```

After that, just run:

```
$ iprofile django autoreload
```

Or, for custom settings:

```
$ iprofile django autoreload --settings path.to.custom.settings
```

The Django shell command works exactly like the normal shell, so everything said on this [topic](#opening-ipython-shell) also applies to it.

## Appending Projects

Since `v0.3.3`, you can append other IProfile projects to your own project. Appending a project will let you activate and use its profiles like if they were part of your project's iprofiles.
Now, assuming I previously ran the following commands at my home directory (a.k.a. `~/`):

```
$ cd ~

$ iprofile init --path .iprofiles/

$ iprofile create my_global_profile
```
Let's go back to our project directory and run the `append` and `list` commands:

```
$ cd /path/to/potatoes/

$ iprofile append global ~/.iprofiles/

$ iprofile list
```

After listing your profiles, you'll see the following output:

```
2 profiles were found:
autoreload
my_global_profile:global
```

As you can see, there's a profile called `my_global_profile` that came from the `global` project.
Now, you can simply run any of the commands bellow:

```
$ iprofile create another_profile

$ iprofile create another_profile -p global
```

```
$ iprofile delete my_global_profile

$ iprofile delete my_global_profile -p global
```

```
$ iprofile activate my_global_profile

$ iprofile activate my_global_profile -p global
```

```
$ iprofile django my_global_profile

$ iprofile django my_global_profile -p global
```

```
$ iprofile shell my_global_profile

$ iprofile shell my_global_profile -p global
```

The `-p` or `--project` option is useful when you append multiple projects and you end up having repeated profile names.
For example, let's say we appended a new project called `magic` that also has the `my_global_profile` and `autoreload` profiles. 
We'll have the following output after running the `list` command:

```
4 profiles were found:
autoreload
autoreload:magic
my_global_profile:global
my_global_profile:magic
```

If we run a command calling any of these profiles without using the `--project` option, IProfile will match the first profile it finds.

#### Removing appended Projects

You can remove a project from the `append` settings variable by running:

```
$ iprofile pop <PROJECT NAME>
```

Example:

```
$ iprofile pop global
```

## Deleting Profiles

The `delete` command will prompt you before deleting anything.

```
$ iprofile delete autoreload [--no-input]
```

If no name is specified, it will remove every Profile you have listed on your project:

```
$ iprofile delete [--no-input]
```

###### Output:

```
Are you sure you want to delete all your profiles? [y/N]: y
Profile 'autoreload' successfully deleted!

Successfully deleted 1 profile.
```

## Listing Profiles

To list all the profiles inside your project, run:

```
$ iprofile list
```

###### Output:

```
1 profile was found:
autoreload
```

If you just want the profiles **names**, then run:

```
$ iprofile list --names-only
```

###### Output:

```
autoreload
```

***

### [^ Back to Top ^](#)