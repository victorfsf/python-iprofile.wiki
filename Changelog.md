# Sumary

- [Development Status: BETA](#development-status-beta)
    - [v0.3.0](#v030)
    - [v0.2.1](#v021)
    - [v0.2.0](#v020)

# Development Status: [BETA](#development-status-beta)

## v0.3.0

- Reworked the whole project: new structure, lot's of refactoring.
- Deprecated commands: 
    - `clear`
    - `save`
    - `magic`
    - `add`
- Added a new command:
    - [`gitignore`](https://github.com/victorfsf/python-iprofile/wiki/Command-Reference#command-gitignore)
## v0.2.1

- Fixed bug with the `init` command, where you couldn't initialize IProfile without setting the `--name` option.
- Removed `ipython_dir` from `iprofile.yml` and set it as an attribute of `iprofile.models.config.GlobalConfig`.

***

## v0.2.0

- Added a new command: [MAGIC](https://github.com/victorfsf/python-iprofile/blob/master/docs/commands.md#command-magic).
- Added a new scripts section: [IPython scripts](https://github.com/victorfsf/python-iprofile/blob/master/docs/scripts.md#ipython-scripts)
- Added a new IPython script: [autoreload](https://github.com/victorfsf/python-iprofile/blob/master/docs/scripts.md#script-autoreload)

***

### [^ Back to Top ^](#)