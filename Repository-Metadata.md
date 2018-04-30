## Summary

Traditional Ansible role repositories store metadata in a `meta/main.yml` file, located at the root of the project. This document details a new metadata file, `ansible-galaxy.yml`, that will be used in new, non-traditional repositories containing multiple types of Ansible content.

The intention of the 'ansible-galaxy.yml' file  is to provide metadata to the Galaxy import process, and the Galaxy CLI *install* command. The metadata includes the types and paths of the content available in the repo, and content-level tags, and dependencies.

The manifest file is optional. Both the import process and install process will look for `ansible-galaxy.yml` in the root of the repository directory structure. If the file does not exist, both the import and install process will proceed, looking for content in the default paths. 

*NOTE*: Dependencies are limited to Ansible content types. This specification does not include Python dependencies, or other non-Ansible content. Such dependencies may be included in future iterations.

## Galaxy Import

If present, `ansible-galaxy.yml` will be read and used to determine which content to import, and where to find the content. Only content enumerated in the metadata will be imported.

The import process will store the metadata in the Galaxy database, making the information available in both the web UI, and the Galaxy API.

If NOT present, content will be imported by doing the following:

Look for `meta/main.yml` in the repository root. If present, treat the repository as a traditional Ansible role, importing and indexing only the role.

If no `meta/main.yml`, then look for and import content found in each of the following root level directories:

/library
/roles
/module_utils
/action_plugins
/filter_plugins
/connection_plugins
/inventory_plugins
/lookup_plugins
/shell_plugins
/strategy_plugins
/netconf_plugins

## Galaxy Install

We enumerated the refactor of the `ansible-galaxy install` command on Galaxy Issue #245. No need to repeat it here.

What is important to take away from this doc, is that the client can consume the metadata directly from `ansible-galaxy.yml` or from the Galaxy API. In either case, the metadata will determine where a particular piece of content can be found within a repo, and what dependencies, if any,
are installed for a particular piece of content.

## Sample metadata file

```
# ansible-galaxy.yml

meta_version: ‘0.1’  #metadata format version
repo_name: 
namespace: 

roles:
 - path: playbooks/roles/*
 - path: not_playbooks/roleb/
    dependencies:
     - src: namespace.repo_name.module_name
       type: module_utils
     - src: ssh://git@github.com/acme/ansible-example.git
       type: module
       version: master
       scm: git
       path: /library/*
     - src: namespace.repo_name.roleA
       type: role

modules:
 - path: playbooks/modules/*
 - path: modules/module_b
    tags: 
    - foo
    - bar
    cloud_platforms:
    - aws
   dependencies:
     - src: /module_utils
 - path: modules/module_c.py
   dependencies:
     - src: namespace.repo_name.module_name
       type: module_utils
     - src: ssh://git@github.com/acme/ansible-example.git
       type: module_utils
       version: master
       scm: git
       path: common/utils/*
     - src: namespace.repo_name.plugin_name
       type: action_plugin

module_utils:
 - path: common/utils -> Content: utils
 - path: common/utils/* -> Content: a, b
   dependencies:
     - src: namespace.repo_name.module_name
       type: module_utils
     - src: ssh://git@github.com/acme/ansible-example.git
       type: module_utils
       version: master
       scm: git
       path: common/utils/*

action_plugins:
    - path: plugins/action/foo -> Content: utils
    - path: action_plugins/* -> Content: a, b
         dependencies:
        - src: namespace.repo_name.module_name
           type: module_utils
        - src: ssh://git@github.com/acme/ansible-example.git
          type: module_utils
          version: master
          scm: git
          path: common/utils/*
    - src: namespace.repo_name.plugin_name
type: connection_plugin

filter_plugins:
    - path: plugins/filter/foo -> Content: utils
    - path: filter_plugins/* -> Content: a, b
         dependencies:
        - src: namespace.repo_name.module_name
           type: module_utils
        - src: ssh://git@github.com/acme/ansible-example.git
          type: module_utils
          version: master
          scm: git
          path: common/utils/*
    - src: namespace.repo_name.plugin_name
      type: filter_plugin
    - src: namespace.repo_name.roleB
      type: role
```