# Ansible Role infra.aap_configuration.gateway_service_types

## Description

An Ansible Role to manage service types on automation platform gateway.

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
| `gateway_service_types` | `service_types` | no | Service Types to manage. When the role is called directly and this variable is unset, the role uses `service_types`, which defaults to an empty list. | |

### Secure Logging Variables

The following Variables complement each other.
If Both variables are not set, secure logging defaults to false.
The role defaults to false as normally the add ee_registry task does not include sensitive information.
gateway_service_types_secure_logging defaults to the value of aap_configuration_secure_logging if it is not explicitly called. This allows for secure logging to be toggled for the entire suite of automation hub configuration roles with a single variable, or for the user to selectively use it.

| Variable Name                       | Default Value | Required | Description                                                                                                                                                      |
| :---:                               | :---:         | :---:    | :---:                                                                                                                                                            |
| `gateway_service_types_secure_logging` | `false`       | no       | Whether or not to include the sensitive Registry role tasks in the log.  Set this value to `true` if you will be providing your sensitive values from elsewhere. |
| `aap_configuration_secure_logging`  | `false`       | no       | This variable enables secure logging as well, but is shared across multiple roles, see above.                                                                    |

### Asynchronous Retry Variables

The following Variables set asynchronous retries for the role.
If neither of the retries or delay or retries are set, they will default to their respective defaults.
This allows for all items to be created, then checked that the task finishes successfully.
This also speeds up the overall role.

| Variable Name                          | Default Value                     | Required | Description                                                                                                                                                 |
| :---:                                  | :---:                             | :---:    | :---:                                                                                                                                                       |
| `aap_configuration_async_retries`      | 50                                | no       | This variable sets the number of retries to attempt for the role globally.                                                                                  |
| `gateway_service_types_async_retries`     | `aap_configuration_async_retries` | no       | This variable sets the number of retries to attempt for the role.                                                                                           |
| `aap_configuration_async_delay`        | 1                                 | no       | This sets the delay between retries for the role globally.                                                                                                  |
| `gateway_service_types_async_delay`       | `aap_configuration_async_delay`   | no       | This sets the delay between retries for the role.                                                                                                           |
| `aap_configuration_loop_delay`         | 0                                 | no       | This variable sets the loop_delay for the role globally.                                                                                                    |
| `gateway_service_types_loop_delay`        | `aap_configuration_loop_delay`    | no       | This variable sets the loop_delay for the role.                                                                                                             |
| `aap_configuration_async_dir`          | `null`                            | no       | Sets the directory to write the results file for async tasks. The default value is set to `null` which uses the Ansible Default of `/root/.ansible_async/`. |

## Data Structure

### Service Type Arguments

Options for the `gateway_service_types` variable:

| Variable Name | Default Value | Required | Type | Description |
| :--- | :---: | :---: | :---: | :--- |
| `name` | N/A | yes | str | The name of the service type, must be unique |
| `new_name` | N/A | no | str | Setting this option will change the existing name (looked up via the name field) |
| `ping_url` | N/A | no | str | Ping/status API path for the service type |
| `login_path` | N/A | no | str | API path to login for the service type |
| `logout_path` | N/A | no | str | API path to logout for the service type |
| `service_index_path` | N/A | no | str | API path to the resource service index endpoint for the service type |
| `state` | `present` | no | str | Desired state of the resource |
| `register` | "" | no | str | Variable to set based on the result of the object creation/modification |

**Unique value:**

- `name`

## Usage

### Json Example

```json
{
  "gateway_service_types": [
    {
      "name": "my_service",
      "ping_url": "/api/my_service/v1/ping/",
      "login_path": "/api/my_service/login/",
      "logout_path": "/api/my_service/logout/",
      "service_index_path": "/api/my_service/v1/"
    }
  ]
}
```

### Yaml Example

File name: `data/gateway_service_types.yml`

```yaml
---
gateway_service_types:
- name: my_service
  ping_url: /api/my_service/v1/ping/
  login_path: /api/my_service/login/
  logout_path: /api/my_service/logout/
  service_index_path: /api/my_service/v1/
```

## License

[GPLv3+](https://github.com/redhat-cop/infra.aap_configuration/blob/devel/LICENSE)
