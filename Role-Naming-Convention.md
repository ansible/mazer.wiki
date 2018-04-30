When installing a role from a traditional role (i.e., the repo contains a single role), the following will be used to set the role name on the target file system:

    - Use `galaxy_info.role_name`, if set in `meta/main.yml`
    - When `galaxy_info.role_name` is not set, then start with the SCM repository name, and remove /^ansible-role-/, remove /^ansible-/, and remove /^role-/

When installing a role from a multi-content repository, the following will be used to set the role name on the Galaxy server:
    
    - Use `galaxy_info.role_name`, if set in `role_directory_name/meta/main.yml`
    - When `galaxy_info.role_name` is not set, then start with the role's directory name , and remove /^ansible-role-/, remove /^ansible-/, and remove /^role-/
