Role metadata is found in `meta/main.yml` at the root of the role directory tree. It's a YAML file containing two sections: *galaxy_info* and *dependencies*. 

The *galaxy_info* section is used to pass information about the role to the Galaxy server, when the role is imported into Galaxy. The information contained here does not influence how Ansible will execute the role. Its sole function is to help inform the Galaxy search index.

The *dependencies* section is a list. It can be an empty list, or it can contain a set of dependent roles that will be executed by Ansible, prior to running the role. For more on how roles dependencies are handled and executed by Ansible, plus examples of specifying roles in the *dependencies* section, [view the Roles guide on the Ansible Docs site](https://docs.ansible.com/ansible/devel/user_guide/playbooks_reuse_roles.html#id4). 

Below is an example, showing all of the available attributes that can be set by a content creator in *meta/main.yml*

```
```