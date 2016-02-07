# IMPORTANT: Still in ALPHA, changes will be made and the documentation is incomplete!

## Installation

Install via pip:

```
$ pip install python-iprofile
```

## Why use it?

- IProfile will provide you with a portable way of creating and managing your IPython profiles startup scripts: instead of importing everything via `%cpaste` or line by line, all you need to do is create, edit it with your configurations and run your profile by using the provided CLI.

- The profiles you created will show up in your project's directory, as a part of it. Just edit or add files to your profiles and then run the [shell](#).

## Usage

Bellow you'll find instructions on how to properly use the CLI. If you need a more organized way to learn about the commands, check the [Commands Reference](#) page.

### Running IProfile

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

- Initializing it on your project, locally (without sending it to IPython's folder).
- Creating it without symlinks (so every change on existing files needs to be [saved](#saving-the-profile).
- Creating it with symlinks (so every change on existing files will be saved automatically).

#### Initializing a Profile on your project

Let's consider a project named `potatoes` and i want to create a new profile to activate the IPython's `%autoreload` config.

```
$ iprofile init autoreload
```

###### Output:

```
Created a new Profile 'autoreload'!
Profile path: '/path/to/potatoes/.iprofiles/autoreload/'
```

#### Saving the Profile

```
$ iprofile save autoreload [--no-symlinks]
```

###### Output:

```
Saving files as symlinks... **
IPython path: '/path/to/.ipython/profile_potatoes_autoreload/'
Profile saved!


[**] Saving files without symlinks... -> in case you set the --no-symlinks option
```

#### Creating the Profile

By Creating it, you can skip the `init` and `save` commands above.

```
$ iprofile create autoreload [--no-symlinks]
``` 

###### Output:

```
Created a new Profile 'autoreload'!
Profile path: '/path/to/potatoes/.iprofiles/autoreload/'
Saving files as symlinks... **
IPython path: '/path/to/.ipython/profile_potatoes_autoreload/'
Profile saved!


[**] Saving files without symlinks... -> in case you set the --no-symlinks option
```

#### Editing the startup files

Once you create your profile, you'll see a folder `.iprofiles` in your project's root directory. Here's how it will look like for a profile called `autoreload`:

```
.iprofiles
└── autoreload
    ├── 00_config.ipy
    ├── 01_imports.py
    └── README
```

The `*.py` and `*.ipy` files are empty by default, so you'll need to edit the ones you need. Let's put the `%autoreload` config inside the `00_config.ipy` file:

```
%load_ext autoreload
%autoreload 2
```

Remember to save the file if you used the `init` command or didn't create symlinks.

#### Adding new files

If you need multiple files to create a better structure or just want to rename some files, you'll need to run the `save` command everytime a file is created/renamed, so it can be saved on IPython's path. See the example bellow.

Here's your `.iprofiles`folder, saved on your project directory, with a new file and a renamed file:

```
.iprofiles
└── autoreload
    ├── 00_autoreload.ipy
    ├── 01_imports.py
    ├── 02_scripts.py
    └── README
```

Here's the `.ipython` folder (default IPython configuration folder, `~/.ipython`), as you can see, it's unchanged, except for the broken link `00_config.ipy` (if symlinks were created), since it was renamed to `00_autoreload.ipy`.

```
.ipython
└── profile_potatoes_autoreload
    └── startup
        ├── 00_config.ipy (broken)
        ├── 01_imports.py
        └── README
```

Now let's run the `save` command again: `$ iprofile save autoreload [--no-symlinks]`:

```
.ipython
└── profile_potatoes_autoreload
    └── startup
        ├── 00_autoreload.ipy
        ├── 01_imports.py
        ├── 02_scripts.py
        └── README
```

As you can see, the files were updated, but remember that if you use symlinks, there's no need to run the `save` command everytime you change a file's content, only if you rename/add new ones.

### Activating a Profile

To avoid writing the proT