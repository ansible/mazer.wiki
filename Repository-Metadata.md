- [Summary](#summary)
- [Galaxy Import](#galaxy-import)
- [Galaxy Install](#galaxy-install)
- [Dependencies](#dependencies)
- [Namespace](#namespace)
- [Sample Metadata File](#sample-metadata-file)

## Summary

**Note: This is no longer planned**

Traditional Ansible role repositories store metadata in a `meta/main.yml` file, found in the root of the project. This document details a new metadata file, `ansible-galaxy.yml`, that will be used in new, non-traditional repositories containing multiple types of Ansible content.

The intention of the 'ansible-galaxy.yml' file  is to provide metadata to the Galaxy import process, and the Galaxy CLI *install* command. The metadata includes the types and paths of the content available in the repo, and content-level tags, and dependencies.

The manifest file is optional. Both the import process and install process will look for `ansible-galaxy.yml` in the root of the repository directory structure. If the file does not exist, both the import and install process will proceed, looking for content in the default paths. 

## Galaxy Import

If present, `ansible-galaxy.yml` will be read and used to determine which content to import, and where to find the content. Only content enumerated in the metadata will be imported.

The import process will store the metadata in the Galaxy database, making the information available in both the web UI, and the Galaxy API.

If NOT present, content will be imported by doing the following:

- Look for `meta/main.yml` in the repository root. If present, treat the repository as a traditional Ansible role, importing and indexing only the role.
- If no `meta/main.yml`, then look for and import content found in each of the following root level directories:

  - /library
  - /roles
  - /module_utils
  - /action_plugins
  - /filter_plugins
  - /connection_plugins
  - /inventory_plugins
  - /lookup_plugins
  - /shell_plugins
  - /strategy_plugins
  - /netconf_plugins

## Galaxy Install

The Galaxy CLI can consume the metadata directly from `ansible-galaxy.yml`, or from the Galaxy API. In either case, the metadata will determine where a particular piece of content can be found within a repo, and what dependencies, if any, are required to be installed with the content.

## Dependencies

Dependencies are limited to Ansible content types. This specification does not include Python dependencies, or other non-Ansible content. Such dependencies may be included in future iterations.

Dependencies are specified here for the purposes of the Galaxy import and install processes. In the case of roles, dependent roles will still be specified in the role's metadata file. For roles, use *dependencies* in `ansible-galaxy.yml` to insure any dependent modules, plugins, and other required non-role content types are made known to users on the Galaxy server, and downloaded and installed by the Galaxy CLI.

## Namespace

When importing content into Galaxy, a provider namespace (e.g., GitHub organization, GitHub username, etc.) is first associated with a Galaxy namespace. Any content imported from repositories found in the provider namespace are automatically associated with the Galaxy namespace.

Once imported into Galaxy, content can be installed using the following Galaxy naming conventions:

- ansible-galaxy install galaxy_namespace.repository_name*
- ansible-galaxy install -t content-type galaxy_namespace.repository_name.content_name

In both cases above, the namespace of the content is determined by the Galaxy defined namespace, not the SCM namespace or organization.

When installing content directly from an SCM, by specifying the SCM+URL, the Galaxy namespace can be provided in the `ansible-galaxy.yml` metadata file. See the example metadata file below.

If available, the *namespace* attribute from the metadata will be used to namespace content on the local filesystem, as required in the install process. If not available, then the installer will use the SCM namespace (i.e., organization, username, etc.).

## Sample Metadata File

```
# ansible-galaxy.yml

meta_version: ‘0.1’             #metadata format version
namespace: my-galaxy-content    #optional, namespace to use when installing content via SCM+URL
license: GLPv3                  #optional, License to surface on the Galaxy server 

roles:
 - path: foo/roles/*
 - path: other_foo/roleb/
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
 - path: foo/modules/*
 - path: modules/module_b
   tags: 
     - foo
     - bar
   dependencies:
     - src: /module_utils
 - path: modules/module_c.py
   tags: 
     - foo
     - bar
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
 - path: common/utils/*
   tags: 
     - foo
     - bar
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