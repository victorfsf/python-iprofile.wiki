## Installation

Install via pip:

```bash
$ pip install python-iprofile
```

## Why use it?

- IProfile will provide you with a portable way of creating and managing your IPython profiles startup scripts: instead of importing everything via `%cpaste` or line by line, all you need to do is create, edit, activate your profile by using the provided CLI.

- Each profile created you show up in your project's directory, as a part of it. Just edit or add files to your profiles and then run IPython.

## Usage

### Running IProfile

```bash
$ iprofile
```

###### Output:

```bash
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