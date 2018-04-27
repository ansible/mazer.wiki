## Summary

Examples are based on [atestuseraccount/galaxy-test-role](https://github.com/atestuseraccount/galaxy-test-role), which contains the subdirectories: library, strategy_plugin, module_utils, and roles. Each of these subdirectories represents a default location content. In other words, the Galaxy server import process will automatically look for these subfolders, and extract and categorize the content each contains.

It's expected that the client will match the behavior of the Galaxy server process. Given a link to the repository, the client should recognize the default subdirectories, extract the appropriate content, and place it on the local file system in the expected locations.

## Assumptions

- ANSIBLE_GALAXY_CONTENT_PATH is not set in the environment, and therefore content is installed under the default path of `~/.ansible/content/` is being used.
- The target install directory is reset or cleared between each example. The expected results given with each example do not include a cumulative result of all prior examples.

## Conventions

- If you see `...`, it's meant as a continuation. It's used to indicate that a seemingly obvious pattern repeats, and there's no need to write each iteration of the pattern. 

## Examples

## Install all content

### Command
```
ansible-galaxy install git+https://github.com/atestuseraccount/galaxy-test-role.git
```

### Expected Results
```
~/.ansible/content/
    library/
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
            module_utils/
                __init__.py
                k8s/
                    __init__.py
                    common.py
                    helper.py
                    inventory.py
                    lookup.py
                    raw.py
                    scale.py
            roles/
                ansible-test-role-1/
                    defautls/
                        main.yml
                    handlers/
                        main.yml
                    meta/
                        main.yml
                    tasks/
                        main.yml
                    tests/
                        main.yml
                    vars/
                        mina.yml
                ...
                test-role-d/                 
            strategy_plugin/
                __init__.py
                debug.py
                free.py
                linear.py
```

## Install all roles

### Command
```
ansible-galaxy install -t role git+https://github.com/atestuseraccount/galaxy-test-role.git
```

### Expected Results

~/.ansible/content/
    roles/
        ansible-test-role-1/
            defautls/
                main.yml
            handlers/
                main.yml
            meta/
                main.yml
            tasks/
                main.yml
            tests/
                main.yml
            vars/
                mina.yml
        ...
        test-role-d/

## Install all modules

### Command
```
ansible-galaxy install -t module git+https://github.com/atestuseraccount/galaxy-test-role.git
```

### Expected Results
```
~/.ansible/content/
    library/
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

## Install all specific plugin type

### Command
```
ansible-galaxy install -t strategy_plugin git+https://github.com/atestuseraccount/galaxy-test-role.git
```

**Note**: This doc only shows an example for `strategy_plugin`; however, the expectation is that all plugin types are supported. Similar tests should work for the following `-t` options: action_plugin, cache_plugin, callback_plugin, cliconf_plugin, connection_plugin, filter_plugin, inventory_plugin, lookup_plugin, netconf_plugin, shell_plugin, terminal_plugin, test_plugin, vars_plugin.

### Expected Results
```
~/.ansible/content/
    strategy_plugin/
        __init__.py
        debug.py
        free.py
        linear.py
```

## Install all module_utils

### Command
```
ansible-galaxy install -t module_utils git+https://github.com/atestuseraccount/galaxy-test-role.git
```

### Expected Results
```
~/.ansible/content/
    module_utils/
        k8s/
            common.py
            helper.py
            inventory.py
            lookup.py
            raw.py
            scale.py
```

## Install a specific role

### Command
```
ansible-galaxy install -t strategy_plugin git+https://github.com/atestuseraccount/galaxy-test-role.git,name=ansible-test-role-1
```

### Expected Results

```
~/.ansible/content/
    roles/
        ansible-test-role-1/
            defautls/
                main.yml
            handlers/
                main.yml
            meta/
                main.yml
            tasks/
                main.yml
            tests/
                main.yml
            vars/
                mina.yml
```
