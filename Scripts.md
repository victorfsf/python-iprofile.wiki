# Version

**This document is for IProfile v0.3.0+.** For v0.2.1, check this [directory](https://github.com/victorfsf/python-iprofile/tree/0.2.1/docs).

# Sumary

- [Pre-made Scripts](#scripts)
    - [Importing all Django models](#importing-all-django-models)
    - [Importing Profiles](#importing-profiles)
    - [Importing Folders](#importing-folders)
- [IPython Magic Scripts](#ipython-magic-scripts)

# Pre-made Scripts

IProfile comes with a module for pre-made scripts that can be imported in a startup script, then loaded. *Sadly, there's only one script right now.*

**NOTE:** IPython recognizes the magic attribute `__builtin__` in every Python version. It refers to the IPython shell itself (tested on IPython 4+).

## Importing all Django models

Open a startup script, like `iprofiles/myprofile/startup/01_imports.py`, then paste the following code:

```python

from iprofile.scripts.django import all_models

all_models.load(__builtin__)

```

This script will import every model inside your Django project.

***

## Importing Profiles

Open a startup script, like `iprofiles/myprofile/startup/01_imports.py`, then paste the following code:

```python

from iprofile.scripts.imports import profile

profile.load(__builtin__, 'PROFILE PATH')
# Ex.: profile.load(__builtin__, '/path/to/project/and/profile/')
```

This script will look for a `startup` folder inside the given path and import every `*.py` file inside it into your file (`iprofiles/myprofile/startup/01_imports.py`)

Alternativelly, you can import only the folder you actually want, for example, if you have the following profile structure:

```
iprofiles
└── autoreload
    ├── ipython_config.py
    └── startup
        ├── 00_config.ipy
        ├── README
        └── scripts
            ├── 01_scripts.py
            └── 02_scripts.py
```

And all you want to import is inside the `scripts` directory, use the following code:

```python

from iprofile.scripts.imports import profile

profile.load(__builtin__, '/path/to/project/and/profile/', folder='scripts')

```

***

## Importing Folders

Open a startup script, like `iprofiles/myprofile/startup/01_imports.py`, then paste the following code:

```python

from iprofile.scripts.imports import folder

folder.load(__builtin__, 'FOLDER NAME')
# Ex.: folder.load(__builtin__, 'scripts')
```

Since IPython can't load the contents of a folder inside the `startup` folder, this script will do it for you, but it can only be used inside the profile's project and will only find folders inside `startup`. So, if you have the following structure:

```
iprofiles
└── autoreload
    ├── ipython_config.py
    └── startup
        ├── 00_config.ipy
        ├── README
        └── scripts
            ├── 01_scripts.py
            └── 02_scripts.py
            └── more_scripts
                ├── 01_more_scripts.py
                └── 02_more_scripts.py     
```

Then the script will be able to find the `01_scripts.py`, `02_scripts.py`, `01_more_scripts.py` and `02_more_scripts.py` files.

***

# IPython Magic Scripts

Check out the IPython's [built-in magic commands](https://ipython.readthedocs.org/en/stable/interactive/magics.html) and
[extensions](https://ipython.readthedocs.org/en/stable/config/extensions/index.html) pages. Also, see the built-in extensions: [autoreload](https://ipython.readthedocs.org/en/stable/config/extensions/autoreload.html) and [storemagic](https://ipython.readthedocs.org/en/stable/config/extensions/storemagic.html).
***
### [^ Back to Top ^](#)