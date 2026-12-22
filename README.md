# Red Hat Communities of Practice AAP Configuration Collection

[![pre-commit tests](https://github.com/redhat-cop/infra.aap_configuration/actions/workflows/pre-commit.yml/badge.svg)](https://github.com/redhat-cop/infra.aap_configuration/actions/workflows/pre-commit.yml)
[![Release - Automated](https://github.com/redhat-cop/infra.aap_configuration/actions/workflows/release_auto.yml/badge.svg)](https://github.com/redhat-cop/infra.aap_configuration/actions/workflows/release_auto.yml)
<!-- Further CI badges go here as above -->

[![Google Calendar invite](https://ssl.gstatic.com/calendar/images/dynamiclogo_2020q4/calendar_20_2x.png)](https://raw.githubusercontent.com/redhat-cop/infra.aap_configuration/devel/docs/aap_config_as_code_public_meeting.ics)

This Ansible collection allows for easy interaction with AAP 2.5+ via Ansible roles using the modules from the certified collections.

## Getting Started

**New to this collection?** Check out our [Getting Started Guide](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/docs/GETTING_STARTED.md) for a step-by-step introduction to using the `dispatch` role and configuring your AAP environment.

## Getting Help

We are on the Ansible Forums and Matrix, if you want to discuss something, ask for help, or participate in the community, please use the #infra-config-as-code tag on the form, or post to the chat in Matrix.

[Ansible Forums](https://forum.ansible.com/tag/infra-config-as-code)

[Matrix Chat Room](https://matrix.to/#/#aap_config_as_code:ansible.com)

## Requirements

The supported collections that contains the modules are required for this collection to work, you can copy this requirements.yml file example.

```yaml
---
collections:
  - name: ansible.platform
    version: ">=2026.12.0,<2027.0.0"
  - name: ansible.hub
  - name: infra.aap_configuration
...
```

## Links to Ansible Automation Platform Collections

|                                      Collection Name                                |            Purpose            |
|:-----------------------------------------------------------------------------------:|:-----------------------------:|
| [ansible.platform repo](https://github.com/ansible/ansible.platform)                | Platform gateway, Automation controller and EDA modules |
| [ansible.hub repo](https://github.com/ansible-collections/ansible_hub)              | Automation hub modules        |

## Links to other Validated Configuration Collections for Ansible Automation Platform

|                                      Collection Name                                                  |                      Purpose                      |
|:-----------------------------------------------------------------------------------------------------:|:-------------------------------------------------:|
| [AAP <= 2.4 Controller Configuration](https://github.com/redhat-cop/infra.controller_configuration)   | Automation controller configuration               |
| [AAP Configuration Extended](https://github.com/redhat-cop/aap_configuration_extended)                | Where other useful roles that don't fit here live |
| [EE Utilities](https://github.com/redhat-cop/ee_utilities)                                            | Execution Environment creation utilities          |
| [AAP installation Utilities](https://github.com/redhat-cop/aap_utilities)                             | Ansible Automation Platform Utilities             |
| [AAP Configuration Template](https://github.com/redhat-cop/aap_configuration_template)                | Configuration Template for this suite             |
| [Ansible Validated Gitlab Workflows](https://gitlab.com/redhat-cop/infra/ansible_validated_workflows) | Gitlab CI/CD Workflows for ansible content        |
| [Ansible Validated GitHub Workflows](https://github.com/redhat-cop/infra.ansible_validated_workflows) | GitHub CI/CD Workflows for ansible content        |

## Included content

Click the `Content` button to see the list of content included in this collection.

## Installing this collection

You can install the infra.aap_configuration collection with the Ansible Galaxy CLI:

```console
ansible-galaxy collection install infra.aap_configuration
```

You can also include it in a `requirements.yml` file and install it with `ansible-galaxy collection install -r requirements.yml`, using the format:

```yaml
---
collections:
  - name: infra.aap_configuration
    # If you need a specific version of the collection, you can specify like this:
    # version: ...
```

## Conversion from controller_configuration

If you were using a version of infra.controller_configuration, please refer to our Conversion Guide here: [Conversion Guide](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/docs/CONVERSION_GUIDE.md)

## Using This Collection

**Install This Collection:**
Ensure this collection (`infra.aap_configuration`) is installed:

```bash
ansible-galaxy collection install infra.aap_configuration
```

**Run Playbooks from This Collection:**
To execute a playbook packaged within this collection (e.g., `configure_aap.yml`):

```console
ansible-playbook infra.aap_configuration.configure_aap.yml
```

**Troubleshooting "couldn't resolve module/action":**
This error usually means the required Ansible collection (e.g., `infra.aap_configuration` or a dependency like ansible.platform) is:

* Not installed.
* Incorrectly named in the playbook.
* Not found in Ansible's configured collection paths.

Verify installation with `ansible-galaxy collection list` and that you have all the stated dependencies listed above in the requirements section.

For Ansible Automation Platform 2.5 and later, set `aap_hostname` to the externally reachable **platform gateway** URL (the same URL users use to access AAP), not a direct Automation Controller service URL. Define it with your authentication variables in `aap_configs/controller_auth.yml` or in the playbook, for example:

```yaml
---
aap_hostname: https://gateway.example.com
aap_username: admin
# Store the password in Ansible Vault rather than in plain text.
aap_password: "{{ vault_aap_password }}"
...
```

You can also specify authentication by a combination of either:

* `aap_hostname`, `aap_username`, `aap_password`
* `aap_hostname`, `aap_token`

The OAuth2 token is the preferred method. You can obtain the token through the preferred `aap_token` module, or through the
AWX CLI [login](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html/automation_execution_api_overview/controller-api-auth-methods)
command.

AAP token module would be invoked with this code:

```yaml
    - name: Create a new token using platform username/password
      ansible.platform.token:
        description: 'Creating token to test controller jobs'
        scope: "write"
        state: present
        aap_hostname: "{{ aap_hostname }}"
        aap_username: "{{ aap_username }}"
        aap_password: "{{ aap_password }}"

```

### Error Handling

> **Note:** The `ansible.platform` modules do not run asynchronously: they ignore `async`/`poll` and return the final result immediately.
> Roles that call them process their objects one at a time and skip the wait step described below. Roles that call `ansible.hub` modules still run asynchronously.
> This is tracked in [AAP-105699](https://redhat.atlassian.net/browse/AAP-105699) and should be resolved once `ansible.platform` implements async execution.

Many of the roles in this collection use asynchronous tasks to perform their
actions. By default the first failed asynchronous task will cause the playbook to
fail. Setting the `aap_configuration_collect_logs` variable to `true` will
enable collecting all asynchronous task failure messages and allow the playbook
to run to completion.

When `aap_configuration_collect_logs` is enabled the reported errors are
collected in a variable called `aap_configuration_role_errors`. This variable is
a dictionary where each key is the type of the configuration item that failed to
be applied. The value of each key is a list of all the failures of that type.

When the `dispatch` role is used and `aap_configuration_collect_logs` is enabled
it will display any errors encountered while applying the configurations and
fail.

Example Output when using the `dispatch` role and encoutering failures:

```yaml
fatal: [localhost]: FAILED! => {
    "msg": [
        "Errors encountered applying configurations:",
        {
            "aap_organizations_errors": [
                {
                    "ERROR_MESSAGE": "Request to /api/controller/v2/instance_groups/?name=not-real returned 0 items, expected 1",
                    "name": "Test Organization"
                },
                {
                    "ERROR_MESSAGE": "Request to /api/controller/v2/instance_groups/?name=not-real returned 0 items, expected 1",
                    "name": "Test Organization 2"
                }
            ],
            "controller_applications_errors": [
                {
                    "ERROR_MESSAGE": "Request to /api/controller/v2/organizations/?name=UnknownOrg returned 0 items, expected 1",
                    "name": "controller_application-failed-app1",
                    "organization": "UnknownOrg"
                },
                {
                    "ERROR_MESSAGE": "value of authorization_grant_type must be one of: password, authorization-code, got: password2",
                    "name": "controller_application-failed-app2",
                    "organization": "Default"
                }
            ],
        }
    ]
}
```

### Registering values

As of version 4.0.0 of this collection, you can now collect information from the items which are created or modified by this collection. You can either add `register: <var>` to any item which is created to capture the outputs of that item, or set a value for `aap_configuration_register` which will capture all objects created. This functionality may be particularly useful for capturing IDs of objects to enable performing further actions.

Below is an example for adding a register to a single item:

```yaml
controller_templates:
  - name: myjt1
    project: Demo Project
    playbook: install_product_demos.yml
    inventory: Demo Inventory
    register: register_var
```

The resulting variable from setting `aap_configuration_register` will be as follows:

```json
"aap_register_var": {
        "job_templates": [
            {
                "ansible_job_id": "j994617402834.25953",
                "attempts": 4,
                "changed": false,
                "failed": false,
                "finished": 1,
                "id": 11,
                "results_file": "/Users/tpage/.ansible_async/j994617402834.25953",
                "started": 1,
                "stderr": "",
                "stderr_lines": [],
                "stdout": "",
                "stdout_lines": []
            },
            {
                "ansible_job_id": "j666467675004.25976",
                "attempts": 1,
                "changed": false,
                "failed": false,
                "finished": 1,
                "id": 12,
                "results_file": "/Users/tpage/.ansible_async/j666467675004.25976",
                "started": 1,
                "stderr": "",
                "stderr_lines": [],
                "stdout": "",
                "stdout_lines": []
            }
        ]
    }
```

### Automate the Automation

Every Ansible Controller instance has it's own particularities and needs. Every administrator team has it's own practices and customs. This collection allows adaptation to every need, from small to large scale, having the objects distributed across multiple environments and leveraging Automation Webhook that can be used to link a Git repository and Ansible automation natively.

#### Scale at your needs

The input data can be organized in a very flexible way, letting the user use anything from a single file to an entire file tree to store the controller objects definitions, which could be used as a logical segregation of different applications, as needed in real scenarios.

### Controller Export

The awx command line can export json that is compatible with this collection.
In addition there is an ansible.platform export module that exports Controller and Gateway resources.
[More details can be found here](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/docs/EXPORT_README.md)

### Template Example

A [Template to use in order to start using the collections can be found here](https://github.com/redhat-cop/aap_configuration_template)

### See Also

[Ansible Using collections](https://docs.ansible.com/ansible/latest/user_guide/collections_using.html) for more details.

## Release and Upgrade Notes

For details on changes between versions, please see [the changelog for this collection](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/CHANGELOG.rst).

## Releasing, Versioning and Deprecation

This collection follows [Semantic Versioning](https://semver.org/). More details on versioning can be found [in the Ansible docs](https://docs.ansible.com/ansible/latest/dev_guide/developing_collections.html#collection-versions).

We plan to regularly release new minor or bugfix versions once new features or bugfixes have been implemented.

Releasing the current major version happens from the `devel` branch.

## Roadmap

Adding the ability to use direct output from the awx export command in the roles along with the current data model.

## Contributing to this collection

We welcome community contributions to this collection. If you find problems, please open an issue or create a PR against the [Controller Configuration collection repository](https://github.com/redhat-cop/aap_configuration).
More information about contributing can be found in our [Contribution Guidelines.](https://github.com/redhat-cop/aap_configuration/blob/devel/.github/CONTRIBUTING.md)

We have a community meeting every 4 weeks. Find the agenda in the [issues](https://github.com/redhat-cop/infra.aap_configuration/issues) and the calendar invitation here: [![Google Calendar invite](https://ssl.gstatic.com/calendar/images/dynamiclogo_2020q4/calendar_20_2x.png)](https://raw.githubusercontent.com/redhat-cop/infra.aap_configuration/devel/docs/aap_config_as_code_public_meeting.ics)

## Code of Conduct

This collection follows the Ansible project's
[Code of Conduct](https://docs.ansible.com/ansible/latest/community/code_of_conduct.html).
Please read and familiarize yourself with this document.

## Licensing

GNU General Public License v3.0 or later.

See [LICENSE](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/LICENSE) to see the full text.

## Support

This collection is [Ansible Validated Content](https://access.redhat.com/articles/3166901). It is reviewed and tested by Red Hat but is not supported under a Red Hat SLA. For reporting issues and requesting improvements, file an issue at the [AAP Configuration repository](https://github.com/redhat-cop/infra.aap_configuration/issues). Community help is also available on the [Ansible Forum](https://forum.ansible.com/tag/infra-config-as-code).
