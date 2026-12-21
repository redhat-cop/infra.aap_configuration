# infra.aap_configuration.controller_roles

## Description

An Ansible Role to create/update/remove RBAC Entries on Ansible Controller using the legacy `controller_roles` data structure.

`ansible.platform` has no equivalent of the legacy `ansible.controller.role` module, so this role converts each entry into
role assignments made with `ansible.platform.role_user_assignment` and `ansible.platform.role_team_assignment`.
Each legacy role name is mapped to a managed role definition (see [Role](#role)).
For new configuration, consider using the `controller_role_user_assignments` and `controller_role_team_assignments` roles directly.

## Requirements

The `ansible.platform` collection.

## Variables

|Variable Name|Default Value|Required|Description|Example|
|:---|:---:|:---:|:---|:---|
|`platform_state`|"present"|no|The state all objects will take unless overridden by object default|'absent'|
|`aap_hostname`|""|yes|URL to the Ansible Automation Platform Server.|127.0.0.1|
|`aap_validate_certs`|`true`|no|Whether or not to validate the Ansible Automation Platform Server's SSL certificate.||
|`aap_username`|""|no|Admin User on the Ansible Automation Platform Server. Either username / password or oauthtoken need to be specified.||
|`aap_password`|""|no|Platform Admin User's password on the Server.  This should be stored in an Ansible Vault at vars/platform-secrets.yml or elsewhere and called from a parent playbook.||
|`aap_token`|""|no|Controller Admin User's token on the Ansible Automation Platform Server. This should be stored in an Ansible Vault at or elsewhere and called from a parent playbook. Either username / password or oauthtoken need to be specified.||
|`aap_request_timeout`|`10`|no|Specify the timeout in seconds Ansible should use in requests to the Ansible Automation Platform host.||
|`aap_configuration_collect_logs`|`false`|no|Specify whether to collect async results and continue for all failed async tasks instead of failing on the first error. Collected results are available in the `aap_configuration_role_errors` variable.||
|`aap_configuration_register`|""|no|Specify a variable to register the values of all aap_configuration tasks. This will create an object with each aap object as an element containing a list of each item created.||
|`controller_roles`|`see below`|yes|Data structure describing your RBAC entries described below.||

### Enforcing defaults

Role assignments have no optional fields, so `controller_configuration_role_enforce_defaults` has no effect on this role. It is kept for compatibility.

### Role Definition Mapping

|Variable Name|Default Value|Required|Description|
|:---:|:---:|:---:|:---:|
|`controller_configuration_role_definition_map`|`{}`|no|Additions to or overrides of the built-in legacy role name to role definition mapping, keyed by assignment object type and then legacy role name.|

For example, to map the legacy `read` role on inventories to a custom role definition named `Inventory Read`:

```yaml
controller_configuration_role_definition_map:
  awx.inventory:
    read: Inventory Read
```

### Secure Logging Variables

The following Variables complement each other.
If Both variables are not set, secure logging defaults to false.
The role defaults to false as normally the add rbac task does not include sensitive information.
`controller_configuration_role_secure_logging` defaults to the value of `aap_configuration_secure_logging` if it is not explicitly called. This allows for secure logging to be toggled for the entire suite of configuration roles with a single variable, or for the user to selectively use it.

|Variable Name|Default Value|Required|Description|
|:---:|:---:|:---:|:---:|
|`controller_configuration_role_secure_logging`|`false`|no|Whether or not to include the sensitive rbac role tasks in the log.  Set this value to `true` if you will be providing your sensitive values from elsewhere.|
|`aap_configuration_secure_logging`|`false`|no|This variable enables secure logging as well, but is shared across multiple roles, see above.|

### Asynchronous Retry Variables

The following Variables set asynchronous retries for the role.
If neither of the retries or delay or retries are set, they will default to their respective defaults.
This allows for all items to be created, then checked that the task finishes successfully.
This also speeds up the overall role.

|Variable Name|Default Value|Required|Description|
|:---:|:---:|:---:|:---:|
|`aap_configuration_async_retries`|50|no|This variable sets the number of retries to attempt for the role globally.|
|`controller_configuration_role_async_retries`|`{{ aap_configuration_async_retries }}`|no|This variable sets the number of retries to attempt for the role.|
|`aap_configuration_async_delay`|1|no|This sets the delay between retries for the role globally.|
|`controller_configuration_role_async_delay`|`aap_configuration_async_delay`|no|This sets the delay between retries for the role.|
|`aap_configuration_loop_delay`|0|no|This sets the pause between each item in the loop for the roles globally. To help when API is getting overloaded.|
|`controller_configuration_role_loop_delay`|`aap_configuration_loop_delay`|no|This sets the pause between each item in the loop for the role. To help when API is getting overloaded.|
|`aap_configuration_async_dir`|`null`|no|Sets the directory to write the results file for async tasks. The default value is set to `null` which uses the Ansible Default of `/root/.ansible_async/`.|

## Data Structure

### Role Variables

|Variable Name|Default Value|Required|Type|Description|
|:---:|:---:|:---:|:---:|:---:|
|`user`|""|no|str|The user for which the role applies|
|`users`|""|no|list|The users for which the role applies|
|`team`|""|no|str|The team for which the role applies|
|`teams`|""|no|list|The teams for which the role applies|
|`roles`|""|no|str (see note below)|The roles which are applied to one of {`target_team`, `inventory`, `job_template`, `target_team`, `inventory`, `job_template`} for either `user` or `team`|
|`role`|""|no|str (see note below)|The role which is applied to one of {`target_team`, `inventory`, `job_template`, `target_team`, `inventory`, `job_template`} for either `user` or `team`|
|`target_team`|""|no|str|The team the role applies against|
|`target_teams`|""|no|list|The teams the role applies against|
|`inventory`|""|no|str|The inventory the role applies against|
|`inventories`|""|no|list|The inventories the role applies against|
|`job_template`|""|no|str|The job template the role applies against|
|`job_templates`|""|no|list|The job templates the role applies against|
|`workflow`|""|no|str|The workflow the role applies against|
|`workflows`|""|no|list|The workflows the role applies against|
|`credential`|""|no|str|The credential the role applies against|
|`credentials`|""|no|list|The credentials the role applies against|
|`organization`|""|no|str|The organization the role applies against|
|`organizations`|""|no|list|The organizations the role applies against|
|`lookup_organization`|""|no|str|Organization the target teams, inventories, credentials, job templates, projects, or workflows exist in. Used to help lookup the object, for organization roles see organization. If not provided, will lookup by name only, which does not work with duplicates.|
|`project`|""|no|str|The project the role applies against|
|`projects`|""|no|list|The project the role applies against|
|`instance_group`|""|no|str|The instance group the role applies against|
|`instance_groups`|""|no|list|The instance groups the role applies against|
|`state`|`present`|no|str|Desired state of the resource.|
|`register`|""|no|str|Variable to set based on the result of the object creation/modification|

#### Role

Each entry is expanded into one role assignment per user or team, role and target object.
`role` (or each item of `roles`) is either a legacy role name from the table below, or the name of a role definition, which is passed through unchanged.
A legacy role name that has no role definition for the target object type (for example `read` on anything other than an organization) is skipped, and the skipped entries are listed in a debug message before any change is made. To apply it, use a role definition name or add it to `controller_configuration_role_definition_map`.

|Target|Legacy role|Role definition|
|:---|:---|:---|
|`organization`, `organizations`|`admin`|Organization Admin|
||`member`|Organization Member|
||`auditor`, `read`|Organization Audit|
||`execute`|Organization Execute|
||`approval`, `approve`|Organization Approval|
||`project_admin`|Organization Project Admin|
||`inventory_admin`|Organization Inventory Admin|
||`credential_admin`|Organization Credential Admin|
||`workflow_admin`|Organization WorkflowJobTemplate Admin|
||`notification_admin`|Organization NotificationTemplate Admin|
||`job_template_admin`|Organization JobTemplate Admin|
||`execution_environment_admin`|Organization ExecutionEnvironment Admin|
|`target_team`, `target_teams`|`admin`|Team Admin|
||`member`|Team Member|
|`inventory`, `inventories`|`admin`|Inventory Admin|
||`use`|Inventory Use|
||`adhoc`|Inventory Adhoc|
||`update`|Inventory Update|
|`project`, `projects`|`admin`|Project Admin|
||`use`|Project Use|
||`update`|Project Update|
|`credential`, `credentials`|`admin`|Credential Admin|
||`use`|Credential Use|
|`job_template`, `job_templates`|`admin`|JobTemplate Admin|
||`execute`|JobTemplate Execute|
|`workflow`, `workflows`|`admin`|WorkflowJobTemplate Admin|
||`execute`|WorkflowJobTemplate Execute|
||`approval`, `approve`|WorkflowJobTemplate Approve|
|`instance_group`, `instance_groups`|`admin`|InstanceGroup Admin|
||`use`|InstanceGroup Use|

Note that the `roles` option takes precedence over the `role` option and simply allows to specify multiple roles for a user or team (or set of users or teams).

### Standard RBAC Data Structure

#### Json Example

```json
{
  "controller_roles": [
    {
      "user": "jdoe",
      "target_team": "My Team",
      "role": "member"
    },
    {
      "team": "My Team",
      "organization": "Default",
      "roles": [
        "execute",
        "read"
      ]
    }
  ]
}
```

#### Yaml Example

```yaml
---
controller_roles:
- user: jdoe
  users:
    - thing1
    - thing2
  target_team: "My Team"
  role: member
- team: "My Team"
  organization: "Default"
  roles:
    - execute
    - read
```

## Playbook Examples

### Standard Role Usage

```yaml
---
- name: Playbook to configure ansible controller post installation
  hosts: localhost
  connection: local
  # Define following vars here, or in aap_configs/auth.yml
  # aap_hostname: aap.example.com
  # aap_username: admin
  # aap_password: changeme
  pre_tasks:
    - name: Include vars from platform_configs directory
      ansible.builtin.include_vars:
        dir: ./yaml
        ignore_files: [controller_config.yml.template]
        extensions: ["yml"]
  roles:
    - {role: infra.aap_configuration.controller_roles, when: controller_roles is defined}
```

## License

[GPLv3+](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/LICENSE)

## Author

[Tom Page](https://github.com/Tompage1994)
