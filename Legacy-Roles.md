## Summary

In this example, the repository is a standard, legacy, Ansible role, where `meta/main.yml` exists at the project root.

Examples are based on [geerlingguy/ansible-role-awx](https://github.com/geerlingguy/ansible-role-awx).

### Assumptions

- ANSIBLE_ROLES_PATH is not set in the environment
- ANSIBLE_GALAXY_CONTENT_PATH is not set in the environment
- Neither *roles_path* nor *galaxy_content_path* is set in `ansible.cfg`
- Based on the above settings, roles will be installed to the default content path of `~/.ansible/content`.
- Before each command is executed, the *roles* subdirectory within the content path is empty.

## Install the latest version

### Using the Galaxy name

#### Commands

The following uses the Galaxy name to install the latest version of the role:

```
ansible-galaxy install geerlingguy.awx
```

Here we use the SCM+URL convention to install the latest version:

```
ansible-galaxy install git+https://github.com/geerlingguy/ansible-role-awx.git
```

#### Expected Result

- The above commands should install the latest version of the role in the content path, as pictured below.

- The name of the subdirectory containing the installed role should match the Galaxy name; in this case, *geerlingguy.awx*

- The path to the installed role should be `~/.ansible/content/roles/geerlingguy.awx`.

- The contents of *~/.ansible/content/roles/.galaxy_install_role* should reflect that the latest version of the role, version 1.2.0 at the time of this writing, is installed.

```
~/.ansible/content/
    roles/
        .galaxy_install_info
        geerlingguy.awx/
            defaults/
                main.yml
            meta/
                main.yml
            tasks/
                awx-install-playbook.yml
                main.yml
            tests/
                README.md
                custom_travis_wait.sh
                requirements.yml
                test-no-playbook.yml
                test.yml
            vars/
                Debian.yml
                RedHat.yml
            .gitignore/
            .travis.yml
            LICENSE
            README.md
```

## Install a specific version

### Using the Galaxy name

#### Commands

Using the Galaxy name, the version can be passed using the following two methods:

```
ansible-galaxy install geerlingguy.awx,1.0.0
```

```
ansible-galaxy install geerlingguy.awx,version=1.0.0
```

Using the SCM+URL convention, the version can be passed using the following two methods:

```
ansible-galaxy install git+https://github.com/geerlingguy/ansible-role-awx.git,1.0.0
```

```
ansible-galaxy install git+https://github.com/geerlingguy/ansible-role-awx.git,version=1.0.0
```

#### Expected Result

- The above commands should install version 1.0.0 of the role in the content path, as pictured below.

- The subdirectory name containing the installed role should follow the Galaxy server convention for legacy roles. Start with the repository name, remove any leading *ansible-* and *role-*, and prepend the SCM namespace + '.' The resulting name should be *geerlingguy.awx* 

- The path to the installed role should be `~/.ansible/content/roles/geerlingguy.awx`.

- The contents of *~/.ansible/content/roles/.galaxy_install_role* should reflect that version 1.0.0 of the role is installed.

```
~/.ansible/content/
    roles/
        .galaxy_install_info
        geerlingguy.awx/
            defaults/
                main.yml
            meta/
                main.yml
            tasks/
                awx-install-playbook.yml
                main.yml
            tests/
                README.md
                custom_travis_wait.sh
                requirements.yml
                test-no-playbook.yml
                test.yml
            vars/
                Debian.yml
                RedHat.yml
            .gitignore/
            .travis.yml
            LICENSE
            README.md
```