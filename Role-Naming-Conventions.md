~~A traditional Ansible role is contained in a repository with a `meta/main.yml` file in the project root. When installing a role from a traditional role, the Galaxy CLI will use the following rules to set the role name on the target file system:~~

- ~~Use *galaxy_info.role_name*, if set in `meta/main.yml`.~~
- ~~When *galaxy_info.role_name* is not set, then start with the SCM repository name, and remove /^ansible-role[-_+.]/, remove /^ansible[-_+.]/, and remove /^role[-_+.]/~~

~~A multi-content repository does not contain a `meta/main.yml` file at the root level, and may contain different Ansible content types, including one or more Ansible roles. When installing a role from such a repository, the Galaxy CLI will use the following rules to set the role name on the target file system:~~
    
- ~~Use *galaxy_info.role_name*, if set in `role_directory_name/meta/main.yml`~~
- ~~When *galaxy_info.role_name* is not set, then start with the role's directory name , and remove /^ansible-role[-_+.]/, remove /^ansible[-_+.]/, and remove /^role[-_+.]/~~
