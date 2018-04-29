## Summary

In this scenario, the repository contains multiple content types, including several roles. Examples are based on [atestuseraccount/galaxy-test-role](https://github.com/atestuseraccount/galaxy-test-role).

### Assumptions

- ANSIBLE_ROLES_PATH is not set in the environment
- ANSIBLE_GALAXY_CONTENT_PATH is not set in the environment
- Neither *roles_path* nor *galaxy_content_path* is set in `ansible.cfg`
- Based on the above settings, roles will be installed to the default content path of `~/.ansible/content`.
- Before each command is executed, the *roles* subdirectory within the content path is empty.
- A version is an SCM tag on the repository
- Modules are found in the root level `library` directory of the source repository
- The repository does not contain an `ansible-galaxy.yml` metadata file

## Install the latest version of all roles

#### Commands

The following uses the Galaxy name to install the latest version of all roles:

```
ansible-galaxy install -t role atestuseraccount.galaxy-test-role
```

Here we use the SCM+URL convention to install the latest version of all roles:

```
ansible-galaxy install -t role git+https://atestuseraccount/galaxy-test-role.git
```

#### Expected Result

- All roles from the repository are installed.

- The name of the subdirectory containing each installed role matches the Galaxy server naming convention of *namespace.repository_name.role_name*.

- The path to each installed role is `~/.ansible/content/roles/<role_name>`.

- The `~/.ansible/content/roles/.galaxy_install_info` contains an entry for each role, and for each, the version reflects the latest version found in the repository, which at the time of this writing is *1.0.0*.

```
~/.ansible/content/
    roles/
        .galaxy_install_info
        ansible-test-role-1/
            defaults/
                main.yml
            handlers/
                main.yml
            meta/
                main.yml
            tasks/
                main.yml
            tests/
                inventory
                test.yml
            vars/
                main.yml
            .travis.yml
            README.md
        test-role-a/
        ...
        test-role-d/
```

## Install the latest version of a single role

#### Commands

The following uses the Galaxy name to install the latest version of a single role:

```
ansible-galaxy install -t role atestuseraccount.galaxy-test-role.ansible-test-role-1
```

Here we use the SCM+URL convention to install the latest version of a single role:

```
ansible-galaxy install -t role git+https://atestuseraccount/galaxy-test-role.git,name=ansible-test-role-1
```

#### Expected Result

- Only a single role, *ansible-test-role-1, is installed.

- The name of the subdirectory containing the installed role matches the Galaxy server naming convention of *namespace.repository_name.role_name*.

- The path to the installed role is `~/.ansible/content/roles/<role_name>`.

- The `~/.ansible/content/roles/.galaxy_install_info` contains an entry for the role, and the version reflects the latest version found in the repository, which at the time of this writing is *1.0.0*.

```
~/.ansible/content/
    roles/
        .galaxy_install_info
        ansible-test-role-1/
            defaults/
                main.yml
            handlers/
                main.yml
            meta/
                main.yml
            tasks/
                main.yml
            tests/
                inventory
                test.yml
            vars/
                main.yml
            .travis.yml
            README.md
```

## Install a specific version of all roles

#### Commands

Using the Galaxy name, the version can be passed using the following two methods:

```
ansible-galaxy install -t role atestuseraccount.galaxy-test-role,0.0.1
```

```
ansible-galaxy install -t role atestuseraccount.galaxy-test-role,version=0.0.1
```

Using the SCM+URL convention, the version can be passed using the following two methods:

```
ansible-galaxy install -t role git+https://github.com/atestuseraccount/galaxy-test-role.git,0.0.1
```

```
ansible-galaxy install -t role git+https://github.com/atestuseraccount/galaxy-test-role.git,version=0.0.1
```

#### Expected Result

- Version *0.0.1* of all roles contained in the repository are installed.

- The name of the subdirectory containing each installed role matches the Galaxy server naming convention of *namespace.repository_name.role_name*.

- The path to each installed role is `~/.ansible/content/roles/<role_name>`.

- The `~/.ansible/content/roles/.galaxy_install_info` contains an entry for each role, and for each, the version is *0.0.1*.

```
~/.ansible/content/
    roles/
        .galaxy_install_info
        ansible-test-role-1/
            defaults/
                main.yml
            handlers/
                main.yml
            meta/
                main.yml
            tasks/
                main.yml
            tests/
                inventory
                test.yml
            vars/
                main.yml
            .travis.yml
            README.md
        test-role-a/
        ...
        test-role-d/
```

## Install specific version of a single role

#### Commands

The following uses the Galaxy name to install a specific version of a single role:

```
ansible-galaxy install -t role atestuseraccount.galaxy-test-role.ansible-test-role-1,0.0.1
```

Here we use the SCM+URL convention to install the latest version of a single role:

```
ansible-galaxy install -t role git+https://atestuseraccount/galaxy-test-role.git,name=ansible-test-role-1,version=0.0.1
```

#### Expected Result

- Only a single role, *ansible-test-role-1, is installed from version *0.0.1* of the repository.

- The name of the subdirectory containing the installed role matches the Galaxy server naming convention of *namespace.repository_name.role_name*.

- The path to the installed role is `~/.ansible/content/roles/<role_name>`.

- The `~/.ansible/content/roles/.galaxy_install_info` contains an entry for the role, and the version is set to *0.0.1*.

```
~/.ansible/content/
    roles/
        .galaxy_install_info
        ansible-test-role-1/
            defaults/
                main.yml
            handlers/
                main.yml
            meta/
                main.yml
            tasks/
                main.yml
            tests/
                inventory
                test.yml
            vars/
                main.yml
            .travis.yml
            README.md
```