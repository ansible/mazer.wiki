## Summary

In this scenario, the repository contains multiple content types, including several modules. Examples are based on [atestuseraccount/galaxy-test-role](https://github.com/atestuseraccount/galaxy-test-role).

### Assumptions

- ANSIBLE_ROLES_PATH is not set in the environment
- ANSIBLE_GALAXY_CONTENT_PATH is not set in the environment
- Neither *roles_path* nor *galaxy_content_path* is set in `ansible.cfg`
- Based on the above settings, roles will be installed to the default content path of `~/.ansible/content`.
- Before each command is executed, the *modules* subdirectory within the content path is empty.
- Version is an SCM tag at the repository level.

## Install all modules

### Command

The following uses the Galaxy name to install all modules from the repository:

```
ansible-galaxy install -t module atestuseraccount.galaxy-test-role
```

In the next command, the SCM+URL convention is used to install all modules contained in the repository:

```
ansible-galaxy install -t module git+https://github.com/atestuseraccount/galaxy-test-role.git
```

### Expected Results

- All modules for the latest version of the repository are installed, as pictured below.

- The name of the subdirectory containing the installed modules matches the Galaxy name; in this case, *atestuseraccount.galaxy-test-role*

- The path to the installed modules is `~/.ansible/content/library/atestuseraccount.galaxy-test-role`.

- The contents of *~/.ansible/content/library/.galaxy_install_info* reflects that the latest version of the modules, version 1.0.0 at the time of this writing, is installed.

```
~/.ansible/content/
    library/
        .galaxy_install_info
        database/
            __init__.py
            misc/
                __init__.py
                elasticsearch_plugin.py
                kibana_plugin.py
                redis.py
                riak.py
                mongodb/
                mongodb_parameter.py
                mongodb_user.py
            mysql/
                __init__.py
                mysql_db.py
                mysql_replication.py
                mysql_user.py
                mysql_variables.py
            postgresql/
                __init__.py
                postgresql_db.py
                postgresql_ext.py
                postgresql_lang.py
                postgresql_privs.py
                postgresql_schema.py
                postgresql_user.py
```