# infra.aap_configuration.eda_rulebook_activations

## Description

An Ansible Role to create rulebook activations in EDA Controller.

## Variables

|Variable Name|Default Value|Required|Description|Example|
|:---|:---:|:---:|:---|:---|
|`platform_state`|"present"|no|The state all objects will take unless overridden by object default|'absent'|
|`aap_hostname`|""|yes|URL to the Ansible Automation Platform Server.|127.0.0.1|
|`aap_validate_certs`|`true`|no|Whether or not to validate the Ansible Automation Platform Server's SSL certificate.||
|`aap_username`|""|no|Admin User on the Ansible Automation Platform Server. Either username / password or oauthtoken need to be specified.||
|`aap_password`|""|no|Platform Admin User's password on the Server.  This should be stored in an Ansible Vault at vars/platform-secrets.yml or elsewhere and called from a parent playbook.||
|`aap_token`|""|no|Controller Admin User's token on the Ansible Automation Platform Server. This should be stored in an Ansible Vault at or elsewhere and called from a parent playbook. Either username / password or oauthtoken need to be specified.||
|`aap_request_timeout`|`10`|no|Specify the timeout in seconds Ansible should use in requests to the controller host.||
|`aap_configuration_collect_logs`|`false`|no|Specify whether to collect async results and continue for all failed async tasks instead of failing on the first error. Collected results are available in the `aap_configuration_role_errors` variable.||
|`aap_configuration_register`|""|no|Specify a variable to register the values of all aap_configuration tasks. This will create an object with each aap object as an element containing a list of each item created.||
|`eda_rulebook_activations`|`see below`|yes|Data structure describing your users Described below.||

### Secure Logging Variables

The following Variables complement each other.
If Both variables are not set, secure logging defaults to false.
The role defaults to false as normally the add group_roles task does not include sensitive information.
eda_configuration_rulebook_activations_secure_logging defaults to the value of aap_configuration_secure_logging if it is not explicitly called. This allows for secure logging to be toggled for the entire suite of automation hub configuration roles with a single variable, or for the user to selectively use it.

|Variable Name|Default Value|Required|Description|
|:---:|:---:|:---:|:---:|
|`eda_configuration_rulebook_activations_secure_logging`|`false`|no|Whether or not to include the sensitive Registry role tasks in the log.  Set this value to `true` if you will be providing your sensitive values from elsewhere.|
|`aap_configuration_secure_logging`|`false`|no|Whether or not to include the sensitive Registry role tasks in the log.  Set this value to `true` if you will be providing your sensitive values from elsewhere.|

### Asynchronous Retry Variables

The following Variables set asynchronous retries for the role.
If neither of the retries or delay or retries are set, they will default to their respective defaults.
This allows for all items to be created, then checked that the task finishes successfully.
This also speeds up the overall role.

|Variable Name|Default Value|Required|Description|
|:---:|:---:|:---:|:---:|
|`aap_configuration_async_retries`|50|no|This variable sets the number of retries to attempt for the role globally.|
|`eda_configuration_rulebook_activations_async_retries`|`aap_configuration_async_retries`|no|This variable sets the number of retries to attempt for the role.|
|`aap_configuration_async_delay`|1|no|This sets the delay between retries for the role globally.|
|`eda_configuration_rulebook_activations_async_delay`|`aap_configuration_async_delay`|no|This sets the delay between retries for the role.|
|`aap_configuration_loop_delay`|0|no|This variable sets the loop_delay for the role globally.|
|`eda_configuration_rulebook_activations_loop_delay`|`aap_configuration_loop_delay`|no|This variable sets the pause between each item in the loop for the role.|
|`aap_configuration_async_dir`|`null`|no|Sets the directory to write the results file for async tasks. The default value is set to `null` which uses the Ansible Default of `/root/.ansible_async/`.|

### Restart Variables

The following variable sets the default for the `restart_on_change` option of each rulebook activation. See [Updating running rulebook activations](#updating-running-rulebook-activations).

|Variable Name|Default Value|Required|Description|
|:---:|:---:|:---:|:---:|
|`eda_configuration_rulebook_activations_restart_on_change`|`false`|no|When `true`, a running rulebook activation whose definition differs is restarted to apply it. An activation whose definition is unchanged is not restarted. Can be overridden per activation with `restart_on_change`.|

### Troubleshooting missing rulebooks after project sync

If activation fails because EDA cannot find the rulebook file, check that the referenced project has finished syncing and that the file exists on the configured branch. When managing multiple activations, try setting `eda_configuration_rulebook_activations_loop_delay` to a few seconds to give the sync more time before later activations are launched. If you sync multiple projects in the same run, `eda_configuration_projects_loop_delay` can also help by spacing out the project requests.

These settings pause between items. If the first or only activation fails while the sync is still running, wait for the project sync to finish before running the activation role.

## Data Structure

### ⚠️ WARNING

**The `restart_on_change` and `force_restart` options restart a running rulebook activation. The activation does not receive events while it restarts, so events and alerts can be missed. `restart_on_change` restarts an activation only when its definition changes; `force_restart` restarts it on every run. Only use these options when you understand and accept this impact.**

### Rulebook activation Variables

|Variable Name|Default Value|Required|Type|Description|
|:---:|:---:|:---:|:---:|:---:|
|`name`|""|yes|str|Rulebook activation name. Must be lower case containing only alphanumeric characters and underscores.|
|`new_name`|""|no|str|Setting this option will change the existing name (looked up via the name field).|
|`description`|""|no|str|Description to use for the Activation.|
|`project`|""|no|str|Project to use for the Activation.|
|`rulebook`|""|yes|str|rulebook to use for the Activation.|
|`decision_environment`|""|yes|str|Decision_environment to use for the Activation.|
|`restart_policy`|"always"|no|str|Restart_policy to use for the Activation, choice of ["always", "never", "on-failure"]|
|`restart_on_project_update`|`false`|no|bool|Whether the activation should restart after a project update.|
|`extra_vars`|""|no|str|Extra_vars to use for the Activation.|
|`awx_token`|""|no|str|The token used to authenticate to controller.|
|`enabled`|"true"|no|str|Whether the rulebook activation is automatically enabled to run.|
|`state`|`present`|no|str|Desired state of the rulebook activation.|
|`register`|""|no|str|Variable to set based on the result of the object creation/modification|
|`organization`|""|no|str|The name of the organization.|
|`eda_credentials`|""|no|list|A list of IDs for EDA credentials used by the rulebook activation.|
|`k8s_service_name`|""|no|str|The name of the Kubernetes service associated with this rulebook activation.|
|`swap_single_source`|"true"|no|bool|Allow swapping of single sources in a rulebook without name match.|
|`event_streams`|""|no|list|A list of dicts defining event streams for this rulebook activation. Each dict requires `event_stream` (str, the event stream name) and one of `source_name` (str) or `source_index` (int) to identify the source. `source_name` and `source_index` are mutually exclusive. See the YAML example below.|
|`log_level`|""|no|str|Allow setting the desired log level. Choices: ["debug", "info", "error"].|
|`enable_persistence`|`false`|no|bool|Enable event persistence for this activation.|
|`rule_engine_credential_id`|""|no|int|The ID of the Event-Driven Ansible Rule Engine Credential.|
|`restart_on_change`|`eda_configuration_rulebook_activations_restart_on_change`|no|bool|When the activation is running and its definition differs, stop it, apply the definition and start it again. An activation whose definition is unchanged is not restarted. Ignored with `state: disabled`. See the warning above.|
|`force_restart`|`false`|no|bool|Stop the rulebook activation, apply the definition, and start it again when the desired state is `present` or `enabled`, on every run, even when nothing changed. Takes precedence over `restart_on_change`. An activation that does not exist yet is created. See the warning above.|
|`wait`|`true`|no|bool|Wait for a disabled activation to finish stopping or starting before enabling or updating it.|

### Updating running rulebook activations

The EDA API only accepts changes to a disabled rulebook activation, and the role does not restart a running activation unless you ask it to. For an existing activation, depending on `state`:

|Desired `state`|Activation is disabled|Activation is running, definition unchanged|Activation is running, definition differs|
|:---|:---|:---|:---|
|`present` or `enabled`|The definition is applied and the activation is started|Nothing changes|Default: `present` fails, `enabled` leaves the activation unchanged with a warning. With `restart_on_change: true`: restarted once with the new definition|
|`disabled`|The definition is applied; the activation stays disabled|The activation is disabled|The activation is disabled and the definition is applied|
|`absent`|Deleted|Deleted|Deleted|

With `force_restart: true`, a running activation is restarted on every run, whether or not its definition differs.

### Standard rulebook activation Data Structure

#### Yaml Example

```yaml
---
eda_rulebook_activations:
  - name: Github Hook
    description: Hook to listen for changes in GitHub
    project: EDA_example
    rulebook: git-hook-deploy-rules.yml
    decision_environment: Hub Default Decision Environment
    organization: Default
    restart_on_project_update: true
    enable_persistence: false
    log_level: error
    event_streams:
      - event_stream: "Example Event Stream"
        source_name: "Sample source"
        source_index: 0
    extra_vars:
      provider: github-local
      repo_url: https://github.com/ansible/ansible-rulebook.git
    enabled: false
    state: present
  - name: Alert Router
    description: Routes alerts to the right job templates
    project: EDA_example
    rulebook: alert-routing-rules.yml
    decision_environment: Hub Default Decision Environment
    organization: Default
    restart_on_change: true
    state: enabled
  - name: Github Hook
    new_name: Github Hook Renamed
    description: Hook to listen for changes in GitHub
    project: EDA_example
    rulebook: git-hook-deploy-rules.yml
    decision_environment: Automation Hub Default Decision Environment
    organization: Default
    force_restart: true
    state: present
```

## Playbook Examples

### Standard Role Usage

```yaml
---
- name: Add rulebook activation to EDA Controller
  hosts: localhost
  connection: local
  gather_facts: false
  vars:
    eda_validate_certs: false
  # Define following vars here, or in eda_configs/eda_auth.yml
  # controller_host: ansible-eda-web-svc-test-project.example.com
  # eda_token: changeme
  pre_tasks:
    - name: Include vars from eda_configs directory
      ansible.builtin.include_vars:
        dir: ./vars
        extensions: ["yml"]
      tags:
        - always
  roles:
    - infra.aap_configuration.eda_rulebook_activations
```

## License

[GPLv3+](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/LICENSE)

## Author

[Tom Page](https://github.com/Tompage1994/)
