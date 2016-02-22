# Version

**This document is for IProfile v0.3.0+.** For v0.2.1, check this [directory](https://github.com/victorfsf/python-iprofile/tree/0.2.1/docs).

# Sumary

- [Pre-made Scripts](#scripts)
        - [Importing all Django models](#importing-all-django-models)
- [IPython Magic Scripts](#ipython-magic-scripts)

# Pre-made Scripts

IProfile comes with a module for pre-made scripts that can be imported in a startup script, then loaded. *Sadly, there's only one script right now.*

**NOTE:** IPython recognizes the magic attribute `__builtin__` in every Python version. It refers to the IPython shell itself (tested on IPython 4+).

## Importing all Django models

Open a startup script, like `iprofiles/startup/01_imports.py`, then paste the following code:

```python

from iprofile.scripts.django import all_models

all_models.load(__builtin__)

```

This script will import every model inside your Django project.

***

# IPython Magic Scripts

Check out the IPython's [built-in magic commands](https://ipython.readthedocs.org/en/stable/interactive/magics.html) and
[extensions](https://ipython.readthedocs.org/en/stable/config/extensions/index.html) pages. Also, check the two built-in extensions: [autoreload](https://ipython.readthedocs.org/en/stable/config/extensions/autoreload.html) and [storemagic](https://ipython.readthedocs.org/en/stable/config/extensions/storemagic.html).
***
### [^ Back to Top ^](#)