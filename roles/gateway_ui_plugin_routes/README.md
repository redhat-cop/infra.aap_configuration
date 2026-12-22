# Ansible Role infra.aap_configuration.gateway_ui_plugin_routes

## Description

An Ansible Role to manage UI plugin routes on automation platform gateway.

## Variables

| Variable Name                    | Default Value | Required | Description                                                                                                                                                                                                                          | Example   |
| :---                             | :---:         | :---:    | :---                                                                                                                                                                                                                                 | :---      |
| `platform_state`                 | "present"     | no       | The state all objects will take unless overridden by object default                                                                                                                                                                  | 'absent'  |
| `aap_hostname`                   | ""            | yes      | URL to the Ansible Automation Platform Server.                                                                                                                                                                                       | 127.0.0.1 |
| `aap_validate_certs`             | `true`        | no       | Whether or not to validate the Ansible Automation Platform Server's SSL certificate.                                                                                                                                                 |           |
| `aap_username`                   | ""            | no       | Admin User on the Ansible Automation Platform Server. Either username / password or oauthtoken need to be specified.                                                                                                                 |           |
| `aap_password`                   | ""            | no       | Platform Admin User's password on the Server.  This should be stored in an Ansible Vault at vars/platform-secrets.yml or elsewhere and called from a parent playbook.                                                                |           |
| `aap_token`                      | ""            | no       | Controller Admin User's token on the Ansible Automation Platform Server. This should be stored in an Ansible Vault at or elsewhere and called from a parent playbook. Either username / password or oauthtoken need to be specified. |           |
| `aap_request_timeout`            | `10`          | no       | Specify the timeout in seconds Ansible should use in requests to the Ansible Automation Platform host.                                                                                                                               |           |
| `aap_configuration_collect_logs` | `false`       | no       | Specify whether to collect async results and continue for all failed async tasks instead of failing on the first error. Collected results are available in the `aap_configuration_role_errors` variable.                             |           |
| `aap_configuration_register`     | ""            | no       | Specify a variable to register the values of all aap_configuration tasks. This will create an object with each aap object as an element containing a list of each item created.                                                      |           |
| `gateway_ui_plugin_routes` | `ui_plugin_routes` | no | UI Plugin Routes to manage. When the role is called directly and this variable is unset, the role uses `ui_plugin_routes`, which defaults to an empty list. | |

### Secure Logging Variables

The following Variables complement each other.
If Both variables are not set, secure logging defaults to false.
The role defaults to false as normally the add ee_registry task does not include sensitive information.
gateway_ui_plugin_routes_secure_logging defaults to the value of aap_configuration_secure_logging if it is not explicitly called. This allows for secure logging to be toggled for the entire suite of automation hub configuration roles with a single variable, or for the user to selectively use it.

| Variable Name                       | Default Value | Required | Description                                                                                                                                                      |
| :---:                               | :---:         | :---:    | :---:                                                                                                                                                            |
| `gateway_ui_plugin_routes_secure_logging` | `false`       | no       | Whether or not to include the sensitive Registry role tasks in the log.  Set this value to `true` if you will be providing your sensitive values from elsewhere. |
| `aap_configuration_secure_logging`  | `false`       | no       | This variable enables secure logging as well, but is shared across multiple roles, see above.                                                                    |

### Asynchronous Retry Variables

The following Variables set asynchronous retries for the role.
If neither of the retries or delay or retries are set, they will default to their respective defaults.
This allows for all items to be created, then checked that the task finishes successfully.
This also speeds up the overall role.

| Variable Name                          | Default Value                     | Required | Description                                                                                                                                                 |
| :---:                                  | :---:                             | :---:    | :---:                                                                                                                                                       |
| `aap_configuration_async_retries`      | 50                                | no       | This variable sets the number of retries to attempt for the role globally.                                                                                  |
| `gateway_ui_plugin_routes_async_retries`     | `aap_configuration_async_retries` | no       | This variable sets the number of retries to attempt for the role.                                                                                           |
| `aap_configuration_async_delay`        | 1                                 | no       | This sets the delay between retries for the role globally.                                                                                                  |
| `gateway_ui_plugin_routes_async_delay`       | `aap_configuration_async_delay`   | no       | This sets the delay between retries for the role.                                                                                                           |
| `aap_configuration_loop_delay`         | 0                                 | no       | This variable sets the loop_delay for the role globally.                                                                                                    |
| `gateway_ui_plugin_routes_loop_delay`        | `aap_configuration_loop_delay`    | no       | This variable sets the loop_delay for the role.                                                                                                             |
| `aap_configuration_async_dir`          | `null`                            | no       | Sets the directory to write the results file for async tasks. The default value is set to `null` which uses the Ansible Default of `/root/.ansible_async/`. |

## Data Structure

> **Note:** the gateway stores `ui_plugin_path` without leading or trailing slashes. Supply it that way (for example `my_plugin`), otherwise the task reports `changed` on every run.

### UI Plugin Route Arguments

Options for the `gateway_ui_plugin_routes` variable:

| Variable Name | Default Value | Required | Type | Description |
| :--- | :---: | :---: | :---: | :--- |
| `name` | N/A | yes | str | The name of the UI plugin route, must be unique |
| `new_name` | N/A | no | str | Setting this option will change the existing name (looked up via the name field) |
| `description` | N/A | no | str | The description of the UI plugin route |
| `ui_plugin_path` | N/A | no | str | The relative path to the UI plugin on the service cluster. Required when creating a new route |
| `http_port` | N/A | no | str | Name or ID referencing the HTTP port. Required when creating a new route |
| `service_cluster` | N/A | no | str | Name or ID referencing the service cluster. Required when creating a new route |
| `is_service_https` | `false` | no | bool | Whether or not the service cluster uses https |
| `service_port` | N/A | no | int | Port on the service cluster to route traffic to. Required when creating a new route |
| `node_tags` | N/A | no | str | Comma separated string selecting which (tagged) nodes receive traffic from this route |
| `order` | N/A | no | int | The order to apply the routes in; lower numbers are first |
| `request_timeout_seconds` | N/A | no | int | The request timeout in seconds for this route |
| `idle_timeout_seconds` | N/A | no | int | The idle timeout in seconds for this route |
| `state` | `present` | no | str | Desired state of the resource |
| `register` | "" | no | str | Variable to set based on the result of the object creation/modification |

**Unique value:**

- `name`

## Usage

### Json Example

```json
{
  "gateway_ui_plugin_routes": [
    {
      "name": "my_plugin_route",
      "ui_plugin_path": "my_plugin",
      "http_port": "API port",
      "service_cluster": "my_cluster",
      "service_port": 8080,
      "order": 10
    }
  ]
}
```

### Yaml Example

File name: `data/gateway_ui_plugin_routes.yml`

```yaml
---
gateway_ui_plugin_routes:
- name: my_plugin_route
  ui_plugin_path: my_plugin
  http_port: API port
  service_cluster: my_cluster
  service_port: 8080
  order: 10
```

## License

[GPLv3+](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/LICENSE)
