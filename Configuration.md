# Version

**This document is for IProfile v0.3.0+.** For v0.2.1, check this [directory](https://github.com/victorfsf/python-iprofile/tree/0.2.1/docs).

# Sumary

- [File: iprofile.yml](#file-iprofileyml)

## File: [iprofile.yml](#file-iprofileyml)

You can set new variables values to this file by running:

```
$ iprofile config my_variable my_variable_value
```

Obviously, they'll only serve a purpose if IProfile needs then.

#### Default:

```yaml
settings:
    # Sets the iprofile path name. 
    # This path will be used to create the profiles.
    path: iprofiles
    # The active profile
    active: null
    # The default Django settings module, if you're using Django.
    django: null
    # Appended IProfile projects
    append: null
```

#### Example:


```yaml
settings:
    # Sets the iprofile path name. 
    # This path will be used to create the profiles.
    path: iprofiles
    # The active profile
    active: autoreload
    # The default Django settings module, if you're using Django.
    django: my_project.settings
    # Appended IProfile projects
    append:
        global: /path/to/another/project/iprofiles/
```

***

### [^ Back to Top ^](#)