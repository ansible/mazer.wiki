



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