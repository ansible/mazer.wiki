# Install from default source paths, using SCM+URL method

## Summary

Examples are based on [atestuseraccount/galaxy-test-role](https://github.com/atestuseraccount/galaxy-test-role), which contains the subdirectories: library, strategy_plugin, module_utils, and roles. Each of these subdirectories represents a default location content. In other words, the Galaxy server import process will automatically look for these subfolders, and extract and categorize the content each contains.

It's expected that the client will match the behavior of the Galaxy server process. Given a link to the repository, the client should recognize the default subdirectories, extract the appropriate content, and place it on the local file system in the expected locations.

## Example I

### Command
```
ansible-galaxy install git+https://github.com/atestuseraccount/galaxy-test-role.git
```

### Expected Results
```
~/.ansible/content/
    modules/
        database/
            misc/
                elasticsearch_plugin.py
                kibana_plugin.py
                redis.py
                riak.py
                mongodb/
                mongodb_parameter.py
                mongodb_user.py
            mysql/
                mysql_db.py
                mysql_replication.py
                mysql_user.py
                mysql_variables.py
            postgresql/
                postgresql_db.py
                postgresql_ext.py
                postgresql_lang.py
                postgresql_privs.py
                postgresql_schema.py
                postgresql_user.py
            module_utils/
                k8s/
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