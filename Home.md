## Installation

Install via pip:

```bash
$ pip install python-iprofile
```

## Why use it?

- IProfile will provide you with a portable way of creating and managing your IPython profiles startup scripts: instead of importing everything via `%cpaste` or line by line, all you need to do is create, edit, activate your profile by using the provided CLI.

- Each profile created you show up in your project's directory, as a part of it. Just edit or add files to your profiles and then run IPython.

## Usage

Bellow you'll find instructions on how to properly use the CLI.

### Running IProfile

```bash
$ iprofile
```

###### or, using the 'help' option:

```bash
$ iprofile --help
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
  activate    Set the default profile for IPython.
  active      Show the active profile.
  clear       Remove the profile from IPython's path.
  create      Create a new profile and save it on IPython's path.
  deactivate  Deactivate the default profile for IPython.
  delete      Completely delete the profile and its files.
  init        Create a new profile without saving it on IPython's path.
  save        Save changes to IPython's path.
  shell       Open IPython with a given profile name (or the active profile).

```

### Creating a new Profile

There are three ways to create a profile:

- Initializing it on your project, locally (without sending it to IPython's folder)
- Creating it without symlinks (so every change on existing files will need you to [save](#saving-the-profile) them)
- Creating it with symlinks (so every change on existing files will be saved automatically)

#### Initializing a Profile on your project

Let's consider a project named `potatoes` and i want to create a new profile to activate the IPython's `%autoreload` config.

```bash
$ iprofile init autoreload
```

###### Output:

```bash
Created a new Profile 'autoreload'!
Profile path: '/path/to/potatoes/.iprofiles/autoreload/'
```

#### Saving the Profile

```bash
$ iprofile save autoreload [--no-symlinks]
```

###### Output:

```bash
Saving files as symlinks... **
IPython path: '/path/to/.ipython/profile_potatoes_autoreload/'
Profile saved!


[**] 'Saving files without symlinks... --> in case you set the --no-symlinks option'
```

#### Creating the Profile

By Creating it, you can skip the `init` and `save` commands above.

```bash
$ iprofile create autoreload [--no-symlinks]
``` 

###### Output:

```bash
Created a new Profile 'autoreload'!
Profile path: '/path/to/potatoes/.iprofiles/autoreload/'
Saving files as symlinks... **
IPython path: '/path/to/.ipython/profile_potatoes_autoreload/'
Profile saved!


[**] 'Saving files without symlinks... --> in case you set the --no-symlinks option'
```