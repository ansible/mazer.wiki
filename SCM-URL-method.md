## Summary

Examples are based on [atestuseraccount/galaxy-test-role](https://github.com/atestuseraccount/galaxy-test-role), which contains the subdirectories: library, strategy_plugin, module_utils, and roles. Each of these subdirectories represents a default location content. In other words, the Galaxy server import process will automatically look for these subfolders, and extract and categorize the content each contains.

It's expected that the client will match the behavior of the Galaxy server process. Given a link to the repository, the client should recognize the default subdirectories, extract the appropriate content, and place it on the local file system in the expected locations.

## Assumptions

The value of ANSIBLE_GALAXY_CONTENT_PATH is not set in the environment, and therefore content is installed under the default path of `~/.ansible/content/` is being used.

## Example I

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
                test-role-a/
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
                        main.yml

            strategy_plugin/
                __init__.py
                debug.py
                free.py
                linear.py
```