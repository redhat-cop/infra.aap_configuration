======================================
infra.aap\_configuration Release Notes
======================================

.. contents:: Topics

v4.13.1
=======

Bugfixes
--------

- Some roles - Correct the documented secure logging variable names to match the variables used by each role.
- `gateway_services` role - Correct the YAML example to use `gateway_services` instead of `gateway_service_clusters`.
- controller_credentials and other async roles - Loop the ``collect_async_status`` wait tasks over result indexes and rebuild the original loop item in task ``vars`` instead of looping over the item itself. On ansible-core 2.18, ``no_log`` on a looped ``include_role``/``include_tasks`` does not censor the loop item in the ``runner_item_on_ok`` ``event_data.res`` field, so credential inputs could appear in Automation Controller job-event logs even with secure logging enabled. The same index-loop pattern is applied to the other looped includes whose loop items are configuration entries. ansible-core 2.19 already censors these events (https://github.com/redhat-cop/infra.aap_configuration/issues/1529).
- fixing the documented async timeout variable for the `hub_ee_registry_sync` role to `hub_configuration_ee_registry_sync_async_timeout`
- fixing the documented default value of `aap_configuration_loop_delay` for the `hub_ee_registry_sync` role to `0`

v4.13.0
=======

Minor Changes
-------------

- eda roles - Rename the misleading ``Add ...`` task names to ``Managing ...`` in ``eda_controller_tokens``, ``eda_credential_input_sources``, ``eda_credential_types``, ``eda_credentials``, ``eda_decision_environments``, ``eda_event_streams``, ``eda_projects``, ``eda_rulebook_activations``, and ``eda_users`` since the roles also update and delete objects (https://github.com/redhat-cop/infra.aap_configuration/issues/1510).
- eda_decision_environments - Forward the ``pull_policy`` option to ansible.eda 2.10.0 or later, allowing always, missing, or never (https://github.com/redhat-cop/infra.aap_configuration/issues/1508).
- eda_projects - Forward ``update_revision_on_launch`` and ``scm_update_cache_timeout`` to ansible.eda 2.12.0 or later, and accept ``scm_credential`` as an alias for ``credential`` (https://github.com/redhat-cop/infra.aap_configuration/issues/1507).
- hub roles - Rename the misleading ``Add ...`` task names to ``Managing ...`` in ``hub_collection_remote``, ``hub_collection_repository``, ``hub_ee_image``, ``hub_ee_registry``, ``hub_ee_repository``, ``hub_group``, ``hub_group_roles``, ``hub_namespace``, ``hub_role``, ``hub_team_roles``, and ``hub_user`` since the roles also update and delete objects (https://github.com/redhat-cop/infra.aap_configuration/issues/1510).

Bugfixes
--------

- collect_async_status - change check for async task completion to use syntax which avoids issues detecting completion correctly
- controller_job_templates - Pass an explicitly empty ``scm_branch`` to clear the branch override and use the project default. An omitted or null value continues to follow ``controller_configuration_job_templates_enforce_defaults`` (https://github.com/redhat-cop/infra.aap_configuration/issues/1505).
- dispatch - Add the missing ``hub_team_roles`` entry to the ``aap_configuration_all_vars`` wildcard variable list so the dispatcher picks up ``hub_team_roles`` definitions from all variable files (https://github.com/redhat-cop/infra.aap_configuration/issues/1484).
- dispatch - Run ``hub_ee_repository_sync`` when ``hub_ee_repositories`` is defined, the variable that role reads. Before, the dispatcher checked an unused ``hub_ee_repository_sync`` variable, so repository syncs were skipped. The unused variable is also removed from the ``aap_configuration_all_vars`` wildcard variable list (https://github.com/redhat-cop/infra.aap_configuration/issues/1517).
- dispatch role - Hide wildcard variable merge task results by default to protect credentials. Set ``dispatch_wildcard_vars_secure_logging`` to ``false`` to show the results when debugging.
- eda_controller_tokens - Forward the ``state`` of each token to the module so tokens can be deleted, and resolve the operation translation from the loop item state instead of referencing the task's own async register variable, which is undefined at evaluation time (https://github.com/redhat-cop/infra.aap_configuration/issues/1510).
- eda_credential_input_sources - Change the unsupported parameter ``controller_oauthtoken`` to the supported ``controller_token`` for the ansible.eda.credential_input_source module (https://github.com/redhat-cop/infra.aap_configuration/issues/1524).
- eda_credential_types - Convert escaped Jinja opening delimiters in ``injectors`` to standard Jinja syntax and preserve explicit empty mappings (https://github.com/redhat-cop/infra.aap_configuration/issues/1506).
- hub_ee_registry_sync - Resolve the operation translation from the loop item state instead of referencing the task's own async register variable, which is undefined at evaluation time.
- hub_namespace - Stop sending empty defaults for ``new_name``, ``description``, ``company``, ``avatar_url``, ``resources``, and ``links``. Omitted metadata no longer triggers namespace updates by itself. The ``ansible.hub.ah_namespace`` module in ansible.hub 1.1.2 still treats omitted ``groups`` as an empty list (https://github.com/redhat-cop/infra.aap_configuration/issues/1486).

v4.12.0
=======

Minor Changes
-------------

- Allow maintainers to configure trusted GitHub accounts for automatic CI approval on pull requests from their own forks.
- Start CI automatically when the pull request author and event sender are trusted and the branch is in the same repository or the author's own fork.

Bugfixes
--------

- Add and use dedicated loop delay settings in EDA roles, separate from async retry delays.
- Correct misnamed role overrides, misleading defaults, and unsupported settings in role documentation and argument specifications.
- Correct the documented loop delay variable for the Hub EE registry sync role.
- Honor role-specific async delay and retry settings when collecting controller role definitions, gateway role definitions, and gateway team role assignments.
- Honor the documented Hub group and Gateway HTTP port inputs while retaining their previous input names as fallbacks.
- hub_publish - Run the collection version lookup in check mode too. With ``hub_skip_existing_collections`` enabled (the default), check mode failed with ``object of type 'dict' has no attribute 'status'`` because the skipped ``uri`` task has no ``status`` (https://github.com/redhat-cop/infra.aap_configuration/issues/1494).

v4.11.1
=======

Bugfixes
--------

- meta_dependency_check - Fix aap_validate_certs undefined error when aap_validate_certs is not defined

v4.11.0
=======

Minor Changes
-------------

- Add aap_version verification to the meta_dependency_check role
- Add hub_team_roles role to manage team role assignments in Automation Hub using the ansible.hub.team_roles module.
- Documentation - Clarify that ``aap_hostname`` points to the AAP platform gateway and add direct role usage and enterprise LDAP authenticator examples.
- eda_rulebook_activations - Add support for ``new_name``, ``restart_on_project_update``, ``enable_persistence``, and ``rule_engine_credential_id`` parameters from ``ansible.eda.rulebook_activation``.

Security Fixes
--------------

- controller_users role - ``controller_user_default_password`` no longer defaults to the literal ``change_me``, which was applied to every entry in ``aap_user_accounts`` that did not set a password of its own. Because ``ansible.controller.user`` defaults ``update_secrets`` to ``true``, the value was also written over the password of accounts that already existed, including token-only service accounts intended to have no usable password. The default is now empty.
- controller_users role - an entry in ``aap_user_accounts`` that creates a new account without a ``password`` no longer gets ``change_me``; the controller API rejects it instead. Declare ``password`` on new accounts, or set ``controller_user_default_password`` explicitly to keep the previous behavior.

Bugfixes
--------

- Apply check-mode aware async handling across gateway, hub, and eda roles. Async tasks now use ``ansible_check_mode | ternary(0, <timeout>)``, report ``changed`` from the module result in check mode, set ``error_flag`` on check-mode failures for dispatch, and continue to skip async wait/cleanup when running with ``--check``. Also complete the same pattern on remaining controller and gateway partial gaps (role definitions, workflow link nodes, applications, organizations). Skip the ``hub_collection`` post-async sleep when running in check mode.
- Use the task-level fallback for ``aap_request_timeout`` when AAP credentials inject an empty value, rather than failing role argument validation.
- collect_async_status - Use Ansible's ``finished`` test when polling async job status to avoid conditional type deprecation warnings.
- controller_execution_environments - Allow deleting an execution environment without specifying its image.
- controller_inventories - Preserve explicitly empty ``kind``, ``host_filter``, and ``variables`` so standard inventories are idempotent and empty values are not treated as unset (https://github.com/redhat-cop/infra.aap_configuration/issues/1459).
- controller_inventory_sources - Only apply enforce_defaults empty values for SCM-only fields (source_project, source_path, scm_branch) when the inventory source type is scm, preventing project lookup failures for non-SCM sources such as ec2.
- controller_inventory_sources - Preserve an explicitly configured verbosity of 0 instead of treating it as an undefined value.
- controller_job_templates, controller_schedules, controller_workflow_job_templates - Preserve explicitly empty ``job_tags``, ``skip_tags``, and ``limit`` instead of omitting them via ``default(..., true)``.
- controller_license - Stage the license manifest with ``ansible.builtin.tempfile`` instead of hardcoded ``/tmp/controller_license_manifest.zip``. The destination is configurable via ``controller_license_manifest_path`` for hosts where the Ansible temp directory is not writable (https://github.com/redhat-cop/infra.aap_configuration/issues/1446).
- controller_schedules - Omit the inventory launch override for inventory-update schedules, which the Controller API rejects.
- dispatch - reorder gateway_role_definitions before gateway_authenticator_maps to prevent failures when an authenticator map references a custom role definition
- dispatch role - exclude reserved per-resource control variables (``_secure_logging``, ``_async_retries``, ``_async_delay``, ``_loop_delay`` and ``_enforce_defaults``) from ``dispatch_include_wildcard_vars`` discovery so they are not merged into user-defined wildcard variables and no longer cause templating type errors.
- gateway roles now do not set ``changed_when`` meaning that the tasks updating gateway configuration correctly report the change status.
- gateway_organizations - dispatch task vars for assign_galaxy_credentials_to_org and other assign_* flags blocked playbook-level overrides. Renamed dispatch vars to _dispatch_assign_* so users can set assign_* at the playbook level.

v4.10.0
=======

Minor Changes
-------------

- Automatically create labels defined on job templates and workflow job templates when `aap_configuration_autocreate_labels` is set to `true`.
- Define the var list for include_wildcard_vars.yml in vars/, make it possible to use it outside of the collection.
- Minor wildcard handling improvement and optimization.
- allow for using hub_token for EE/collection management
- eda_rulebook_activations - Add per-object ``force_restart`` option to stop a running rulebook activation before applying changes and start it again afterward.
- hub_publish - Skip clone, build, and upload when a collection version already exists in Automation Hub. Use hub_overwrite_existing or per-item force to re-publish. Optional namespace, name, and collection_version fields enable pre-clone skip checks. Set hub_skip_existing_collections to false to restore the previous always-build behavior.

Bugfixes
--------

- Allow fork pull request checkout in pre-commit workflow via allow-unsafe-pr-checkout after maintainer approval gate.
- Correcting the documentation for the controller_credentials role to indicate that credential_type is a required field.
- Default aap_request_timeout to 10 seconds in global_vars and coerce empty or unset credential-injected values to that default in all roles so GitOps jobs using the Red Hat Ansible Automation Platform credential without request_timeout configured do not pass an invalid empty string to module request_timeout parameters.
- Fix ansible-lint failures in test playbooks and role test files by adding YAML document end markers, simplifying controller_api lookup plugin detection, and configuring ansible-lint mock modules/roles for job_wait and collection role references.
- Fix markdownlint MD040 failure in dispatch README by adding a language to the fenced code block.
- Fix pre-commit CI failures by adding the missing YAML document end marker in dispatch vars_only task and using the PR merge ref for fork pull request checkouts.
- Fix release tarball upload by using the workflow GITHUB_TOKEN instead of the expired GH_WORKFLOW_KEY secret.
- Fix the Rulebook Activation yaml definition example for organization is mandatory when state=present and DE is now called 'Hub Default Decision Environment' instead of 'Automation Hub...'
- Install Python 3.11 through 3.14 in pre-commit CI so ansible-test sanity tox environments can find required interpreters.
- Reorder all_vars list in include_wildcard_vars.yml to match the role call order by the dispatch role.
- configure_aap.yml: `Added ignore_unknown_extensions: true` to include_vars task to prevent errors when non-YAML files (e.g., README.md) are present in the configs directory
- controller_hosts - Skip deleting hosts when their inventory is also marked for deletion, avoiding failures from inventory cascade deletes (https://github.com/redhat-cop/infra.aap_configuration/issues/1421).
- controller_job_templates, controller_workflow_job_templates, controller_schedules - Preserve explicitly empty association lists such as ``labels: []`` so they clear existing associations instead of being converted to omit (https://github.com/redhat-cop/infra.aap_configuration/issues/1430).
- controller_workflow_job_templates - Do not send an empty workflow-level limit when ``limit`` is unset or null. Exported workflow definitions commonly use ``limit: null``, which was rendered as an empty string and stored in ``char_prompts``, causing workflow node limits to be ignored at runtime.

v4.7.0
======

Minor Changes
-------------

- Also handle {% .. %} like {{ .. }} in controller_credential_types.injectors.
- Remove unused gateway_teams/tasks/async_gateway_team.yml file.
- Updated the ``submit-pr`` agent skill to target ``redhat-cop/infra.aap_configuration`` on the ``devel`` branch, with generic fork-owner resolution for ``gh pr create``.

Bugfixes
--------

- Correct inverted ``changed_when`` on async module tasks across gateway, hub, eda, and controller roles. Roles without check mode support now use ``changed_when: false``; roles with check mode support use the same ``(changed if ansible_check_mode else false)`` pattern as other controller roles.
- Fix YAML parsing failure when applying inline object roles with lookup_organization.
- Fix inline object role assignments for credentials, projects, and instance groups by removing quotes around teams and users so they render as YAML lists, preventing failures on Ansible 2.20.
- Fix inline role assignments when ``new_name`` is specified on controller resources. Now uses the new name for role assignment.
- Improve error messages in collect_async_status by checking detail and error keys before falling back to Unknown Error.
- Include lookup_organization when applying inline roles on organization-scoped controller resources so duplicate object names resolve correctly.
- Prevent inline role assignments from being applied to pre-existing objects when the resource creation/update fails during a ``new_name`` operation.
- Setting state: absent on a fully defined workflow with nodes defined will no longer throw an error.
- Skip inline role assignments when the parent object has state absent.
- Updates argument_specs for host groups to use the variable names in the controller_host_groups role
- Updates documentation for host groups to use the variable names in the controller_host_groups role

v4.6.1
======

Bugfixes
--------

- dispatch - Run hub_collection after hub_collection_repository so collections referencing a repository distribution are created successfully (https://github.com/redhat-cop/infra.aap_configuration/issues/1361)
- hub_collection - Added missing ``repository``, ``timeout``, and ``interval`` variables to role documentation. Fixed incorrect default values for ``timeout`` and ``interval`` in the README (https://github.com/redhat-cop/infra.aap_configuration/issues/1214).

v4.6.0
======

Minor Changes
-------------

- controller_license - Added support for Red Hat service account authentication via ``redhat_subscription_client_id`` and ``redhat_subscription_client_secret`` for subscription lookup. Added clear validation error when ``use_lookup`` is enabled but no credentials are provided. Added missing ``use_lookup``, ``filters``, ``list_num``, and ``state`` sub-options to argument specs. Fixed typo in secure logging variable name in argument specs. Added Limitations section to documentation (https://github.com/redhat-cop/infra.aap_configuration/issues/1214).

Bugfixes
--------

- controller_license - Fixed subscription lookup routing so that ``use_lookup: true`` is considered when deciding whether to include the subscription tasks. Previously the role silently did nothing when ``use_lookup`` was set without ``redhat_subscription_username``/``redhat_subscription_password`` (https://github.com/redhat-cop/infra.aap_configuration/issues/1214).
- docs/CONVERSION_GUIDE.md - correct incorrect reference to ansible.gateway by replacing it with ansible.platform in the conversion guide documentation

v4.5.0
======

Minor Changes
-------------

- README - Standardized collection links tables and added Support section for certification review.

Bugfixes
--------

- Tags used across filetree_read/object_diff (aap_configuration_extended) and dispatch (this collection) were inconsistent (e.g. eda_credentials vs credential, hub_namespaces vs namespaces, controller_credentials vs credentials).
- eda_projects, eda_credentials, eda_credential_types, eda_decision_environments, eda_event_streams, eda_rulebook_activations, eda_users - Fixed roles to honor the global ``platform_state`` variable, making them consistent with other AAP configuration roles (https://github.com/redhat-cop/infra.aap_configuration/issues/1319).

v4.4.0
======

Minor Changes
-------------

- Added controller_role_user_assignments and controller_role_team_assignments to support AAP 2.5 and custom role definitions.

Bugfixes
--------

- Added tag 'always' to tasks in the dispatch role for include_wildcard_vars to ensure they run regardless of applied tags.

v4.3.0
======

Minor Changes
-------------

- Add hub_repository variable to hub_publish role allowing collections to be published to any repository, not just staging.
- Added the controller_role_definitions role; this allows AAP 2.5 compatibility with creating roles

Bugfixes
--------

- Fix "argument 'variables' is of type str" error on ansible 2.19+ by avoiding regex_replace on non-string values.
- Fix EDA credentials failing when inputs is not specified by defaulting to an empty dict when state is present.
- Fix controller_license argument_specs, re-allow parameters that should be allowed
- Fix dispatch ordering so credential_types, credentials, and credential_input_sources are processed before instance_groups.
- Fix gateway_users role sending default password when none specified, causing failures for externally authenticated users.
- Fix role assignment failing when users/teams are specified as lists in job_templates, inventories, and workflow_job_templates roles blocks.
- Fixed labels and notification_templates not being applied when defined directly in user data because the Jinja2 expressions checked ``related.*`` (API-exported format) before the direct user value. Reordered the fallback chain to check the direct value first, matching the existing correct pattern used by ``credentials``. Affected roles - controller_job_templates, controller_schedules, controller_workflow_job_templates, controller_projects, controller_inventory_sources, controller_organizations, gateway_organizations (https://github.com/redhat-cop/infra.aap_configuration/issues/1270).
- Removing enforce defaults for schedules on execution environments because the it causes the api to return an error
- api endpoint for get_stats playbook was incorrect, fixed to match the correct endpoint for users and subscription info

v4.2.1
======

Bugfixes
--------

- Fix incorrectly applied direct roles to projects

v4.2.0
======

Minor Changes
-------------

- Add role for creation of EDA credential input sources.
- Avoid duplicates in hub_configuration_dispatcher_roles and allow including publish roles
- Correctly set task labels during workflow management
- Use labels where appropriate in hub_publish

Bugfixes
--------

- controller_license - Make controller_license role compatible with license module by replacing pool_id parameter with subscription_id.
- controller_license - remove eula_accepted which has been deprecated and effectively removed by being unusable with this collection for many versions.

v4.1.0
======

Minor Changes
-------------

- Allow conditionally preventing object roles to be added to objects directly.

v4.0.0
======

Major Changes
-------------

- Added ability to attach roles directly to projects, credentials, inventories, instance groups, workflows and job_templates
- Adds ability to set a var to register values for each item, or as a whole by setting `aap_configuration_register`.

Minor Changes
-------------

- Make it possible to exclude roles from the default list in the dispatch role
- Use just one task to combine wildcard variables in the dispatch role

v3.9.1
======

Bugfixes
--------

- Fix wildcard variable handling for gateway_settings

v3.9.0
======

Minor Changes
-------------

- added proxy option to eda_projects
- added the option of project sync to eda_projects

Bugfixes
--------

- Improve error handling output for collection uploads. Now displays path and namespace.

v3.8.4
======

Bugfixes
--------

- Add `kind: constructed` in controller_inventories role document
- Fix missing wildcard variable tasks for gateway_http_portsgateway_role_definitions, and gateway_role_team_assignments to ensure all variables defined in defaults are properly handled
- Rename variable to fix conflict between hub_collections variable used in hub_collections and hub_publish roles
- Updated get_stats playbook to have validate_certs be a var
- fixing eda roles that were missing aap_token arguments even though it was shown in the arg spec
- fixing examples for gateway_role_definitions and gateway_role_team_assignments

v3.8.3
======

Bugfixes
--------

- Unnecessary gather_facts set to false in configure_aap.yml

v3.8.2
======

Bugfixes
--------

- fixing gateway_role_definitions loop_var `__gateway_role_definition_item` to `__gateway_role_definitions_item`
- fixing role_team_assignments var typo `__gateway_role_team_assignment_item` to `__gateway_role_team_assignments_item`

v3.8.1
======

Bugfixes
--------

- Added `gateway_role_definitions` role to dispatch roles
- Added `gateway_role_team_assignments` role to dispatch roles
- Updated the async retries default to 50 for the roles to be consistent across the collection.

v3.8.0
======

Minor Changes
-------------

- Added `gateway_role_definitions` role for AAP 2.6+
- Added `gateway_role_team_assignments` role for AAP 2.6+
- Updated `gateway_role_user_assignments` role these changes will only work in AAP 2.6+
- added include_wildcard_vars option to dispatch role.
- updated vars to `hub_` from `ah_` that were missed in hub_publish role

Bugfixes
--------

- Add enhance async handling to the controller_settings role
- Added logic to better label the collect_async_status role/tasks to more easily understand where automation is at any given point
- Fix usage of aap_configuration_collect_logs variable
- Update role readme files to be consistently worded for the aap_configuration_collect_logs variable

v3.7.0
======

Minor Changes
-------------

- Set async log collection default once

Bugfixes
--------

- fixing `controller_configuration_workflow_async_delay` to what it was supposed to be `controller_configuration_workflow_job_templates_async_delay`
- fixing `controller_configuration_workflow_async_retries` to what it was supposed to be `controller_configuration_workflow_job_templates_async_retries`
- fixing `controller_configuration_workflow_loop_delay` to what it was supposed to be `controller_configuration_workflow_job_templates_loop_delay`

v3.6.0
======

Minor Changes
-------------

- added a sync option to collection_repository_sync role to allow more easily skipping of specific repositories

Bugfixes
--------

- changing `workflow_job_templates_secure_logging` to fit standard `controller_configuration_workflow_job_templates_secure_logging`
- fixing `workflow_job_templates_async_delay` to what it was supposed to be `controller_configuration_workflow_async_delay`
- fixing `workflow_job_templates_async_retries` to what it was supposed to be controller_configuration_workflow_async_retries`

v3.5.2
======

Bugfixes
--------

- fixing bug that got introduced in 3.5.1 causing no_log issues

v3.5.1
======

Bugfixes
--------

- Fix accidentally removed usage of '_async_delay' and '_async_retries' variables
- Fixes issue when adding workflow schemas where the job_id is not defined because a failure state has occurred

v3.5.0
======

Minor Changes
-------------

- Add object_ids parameter to gateway_role_user_assignments role
- Add the ability to collect error logs while configuring the object, instead of failing on the first error.
- Fix variable name in dispatch role.
- gateway_role_user_assignments - ansible.platform.role_user_assignment as of version 2.5.20250702 supports the objects_ids parameters and marks object_id as deprecated. pull request

Bugfixes
--------

- Corrected README for controller_credentials, API URL reference was pointed to AAP 2.4 API not 2.5

v3.4.1
======

Bugfixes
--------

- Reverts the aap_token being applied to hub roles. Instead hub_token is now used.

v3.4.0
======

Minor Changes
-------------

- Defaulted the new variables 'hub_state', 'hub_path_prefix', 'hub_token' to the old ones for backward compatibility.
- Dependent collections added to galaxy.yml
- Moved some docs to the docs folder
- Removed all references to awx.awx because we no longer support that officially
- Renamed 'ah_state', 'ah_path_prefix', 'ah_token' variables to 'hub_state', 'hub_path_prefix', 'hub_token' in hub roles.
- Updated links to use FQDN vs short links so they will work outside of github

Bugfixes
--------

- The 'auto_migrate_users_to' field can't be 'false' as default. Omit instead.
- changes the 2 places that authenticator_maps_list was used vs gateway_authenticator_maps

v3.3.0
======

Minor Changes
-------------

- The creation order for the workflows is 'workflow -> workflow nodes'. The deletion order is the same one, but in reverse.
- added auto_migrate_users_to option to the gateway authenticator role.
- added dependencies to our galaxy.yml, the lowest version has been set to collections compatible with AAP 2.5, which this collection already requires, This should not be a breaking or major change for anyone, just codifies our dependencies, now that a bug in console.redhat.com has been fixed.
- added scm_branch option to the eda_projects role, this requires ansible.eda >2.8.0, and fixes

Breaking Changes / Porting Guide
--------------------------------

- In order to comply with stricter linting rules and to make the collection more explicit, controller roles were chagned to be explicit with ansible.controller. awx.awx was not compatible and this just codifies the change. Please transition to using the certified ansible.controller collection to continue using this collection.

v3.2.0
======

Major Changes
-------------

- Dispatch no longer calls the controller_organizations role by default, as the gateway_organizations role should be sufficient.
- Restucture the gateway_organizations role so that only one role needs to be called to create and configure the organization. Adds the logic which existed from the controller_organizations role previously.

Bugfixes
--------

- Correct README.md to indicate destroy_current_nodes is bool
- Fixed the object creation order for the gateway staf.
- Update loop label to only show name of credential type instead of entire json object
- Update loop label to only show name of job template instead of entire json object
- Update loop label to only show name of workflow job template instead of entire json object
- added missing references to controller_roles in dispatcher defaults
- added missing references to eda_credential_types and eda_event_streams in dispatcher defaults

v3.1.0
======

Major Changes
-------------

- renamed some more vars that got missed in the new naming convention.

Bugfixes
--------

- updated gateway services async and no log vars to correct naming convention.

v3.0.0
======

Release Summary
---------------

| Release Date: 2024-10-31
| The collection has been updated for AAP 2.5 use and has only been tested against AAP 2.5, it has been updated to include the previously separated hub, eda, and gateway collection roles.
| `Conversion Guide <https://github.com/redhat-cop/infra.aap_configuration/blob/devel/CONVERSION_GUIDE.md>`__

Major Changes
-------------

- Introduction of roles for gateway
- Rename of collection to infra.aap_configuration
- Roles from infra.ah_configuration and infra.eda_configuration have migrated into this collection

Breaking Changes / Porting Guide
--------------------------------

- Major overhaul to all code completed, variables have changed, role names have changed, please see the Conversion guide for more details.

Removed Features (previously deprecated)
----------------------------------------

- ee_namespace role has been removed, this was removed in AAP 2.4, and was depreciated then.

Bugfixes
--------

- Controller credentials role now includes request timeout option.
- meta_dependency_check set to default to false. This is due to feature not working on controller, or in offline environments without a hub. Set controller_dependency_check to 'true' to re-enable feature.

v2.11.0
=======

Minor Changes
-------------

- Add ability to disable dependency check

Bugfixes
--------

- Fixed issue with loops that were getting always empty list of objects

v2.10.3
=======

Minor Changes
-------------

- Added meta role to perform dependency checks. No changes needed from a user perspective.
- filetree_create able export proper approval role
- filetree_create able export proper approval role (user roles)
- filetree_create able to bulk export role for objects
- filetree_create able to create files without id values
- filetree_create able to export project with update_project state
- filetree_create able to export scm_refspec of project
- filetree_create able to export single worfklow with related job_templates and projects
- filetree_create able to filter by schedule_id
- filetree_create able to remove $encrypted$ while exporting job template and workflow
- filetree_create able to use defined organization for organizationless objects
- filetree_create is missing double quote
- filetree_read speed tuning
- fix memory leak when there are plenty of job templates
- fix project export while exporting related objects to job template

Bugfixes
--------

- Fix "approval" role permission name in object diff.
- Fixed missing execution environemnt while exporting the project
- filetree_create export extra_vars with escaping any variable brackets

v2.9.0
======

Minor Changes
-------------

- Added `controller_configuration_loop_delay` and role specific var to give users the option to add a pause during the async loop to slow it down a bit when they are seeing controller API overloaded.
- Added the option assign_instance_groups_to_org to allow skipping this when creating an org if desired
- filetree_create able to filter by project_id, workflow_job_template_id or job_template_id

Bugfixes
--------

- fixes an issue where spaces are stripped from variables applied to the inventories, inventory_sources, hosts, groups, credential_types and notification_templates roles

v2.8.1
======

v2.8.0
======

Minor Changes
-------------

- Add two playbooks to simplify management of Configuration as Code files
- Added option to not removing '$encrypted$' string in filetree_create credentials output
- added new_name as an option to organization role

Bugfixes
--------

- Adjusted output of boolean filetree_create fields to provide ansible-lint compatible values.
- Avoid the groups populated by a constructed inventory to be removed during object_diff.
- Fix "adhoc" role permission name in object diff.
- Fix changed_when statement in all roles to show correct state
- Fixed the empty credential scenario where the playbook looks for credential names and fails with undefied value.
- fixed a bug where int values were being set to 0 it was being dropped and value was not being pushed to controller
- fixed a bug where when verbosity was set to 0 it was being dropped and value was not being pushed to controller

v2.7.1
======

Minor Changes
-------------

- Add `assign_notification_templates_to_org` option to organization role to allow conditional assigning of notification templates
- Updated dispatch role with `assign_notification_templates_to_org` option assigned to organization as False on first run and True on second run by default.
- instance role - add missing arguments introduced in ansible.controller 4.5.0 or awx.awx 23.0.0

Bugfixes
--------

- Constructed inventories can only be exported when AAP version is >= 4.5.0
- Fixed roles diff when the role is set at the organization level for an user/team
- Fixed roles diff when the roles are provided as a list, in a single entry
- Organization not defined when exporting some inventory sources from Tower 3.7.2

v2.6.0
======

Minor Changes
-------------

- The role 'filetree_create' will now allow to export all the objects of one kind into a single file, so it can be loaded by both ansible `group_vars` syntax and `filetree_read` tool.
- added improvements to checkmod where it will run faster with the async tasks. In addition added an additional fail check at end of dispatch that will likely fail if dependencies are missing, as expected.
- added mandatory check to workflow launch name option
- filetree_create - Add the constructed inventory exportation fields from the API endpoint `api/v2/constructed_inventories`

Bugfixes
--------

- Fixed an issue where the diff doesn't work correctly when explicitly setting state present
- Fixed an issue where the usage access to instance_groups were removed
- Fixed member removal of teams
- The role 'credentials' have had the enforced defaults removed from team, user, and organization options. This was causing an error with these parameters were mutally exclusive.
- The role 'inventory_sources' will now skip when the source parameter is `constructed`. These sources are auto created and not meant to be edited. However they can still be synced with the inventory_source_update.
- The role 'workflow_job_templates' Default enforced value set for workflow templates limit was 0, was corrected to be an empty string.

v2.5.2
======

Bugfixes
--------

- Fixed issue with organization creation with instance group. Execute instance and instance_group before organizations.
- dispatch - Fixed the order and behavior to run as a single task with options for organization behavior.
- filetree_create - Fixed the misspelled variable name that caused exported job_templates yaml files containing incorrect name.
- filetree_create and object_diff- Subelement filter is executed before when and it was causing a failure when the list was not defined.

v2.5.1
======

Minor Changes
-------------

- Adds request_timeout to controller_export_diff module, and roles
- licence role now uses a boolean of controller_license.use_looup to determine whether to lookup subscriptions. A lookup is only needed to refresh the available pools, or if it has never been done. See Role Readme for details.

Bugfixes
--------

- Fixed issue with licence role not operating properly, when a controller never had credentials provided for subscription lookup. See Role Readme for proper usuage.
- Fixed issue with organization role not acceppting default environments option correctly.

v2.5.0
======

Minor Changes
-------------

- Added roles option to roles role to allow setting multiple roles in one item rather than repeating entire sections of code
- ansible.cfg removed from root and galaxy.yml added to enable install from source

Bugfixes
--------

- Added more attributes to be expanded and used by the comparison
- Fixed lintering issues

v2.4.1
======

Minor Changes
-------------

- Add option to change async directory, and set the default to null. /tmp/.ansible_async was a workaround while the default was broken previously.
- Change from lookup to query in the object_diff task files
- add organizations tag in a dispatch task which is in charge of applying galaxy credencitals in the organization.
- added the instance_groups filed to the roles role.
- added the possibility to export schedules through the filetree_create role
- filetree_create now allows to export objects for the specified organization
- remove depencency of CONTROLER_USERNAME variable for object_diff role by calling the API with api/me instead of calling the api/users and filtering by username

Bugfixes
--------

- Changes default value for `*_enforce_defaults` to false instead of the truthy value (due to the quotes), 'false'.
- Fix addition of `state: present` when `with_present: true`
- Temporarily fixed an error when installing docker-compose using pip (see https://stackoverflow.com/questions/76708329/docker-compose-no-longer-building-image-attributeerror-cython-sources for more information)
- When exporting job templates it was failing when missing some input information.
- When exporting schedules, the diff_mode was not treated correctly
- When importing the exported notification templates, the types of some values are not as expected.
- When importing the exported settings, fields like `AUTOMATION_ANALYTICS_LAST_GATHER: 2023-07-17T13:22:06.445818Z` caused problems with the multiple `:`.
- fix 'credentials' role ignoring 'update_secrets false' and forcing to default 'true'
- fixed an the users and teams field on the roles role to be correct and not singular.

v2.4.0
======

Minor Changes
-------------

- Added Roles bulk_host_create, bulk_job_launch.
- Added new_name option to the roles applications, credential_types, execution_environments, inventories, projects, users.
- Added new_username option to user role.
- Added option to multiple roles to enforce defaults. This is described in each of the roles readmes and will slowly be rolled out to all applicable roles. This option enforces module/api defaults in order to prevent config drift. This makes it so if an option is NOT specified in a configuration it enforces the default value. It is not enabled by default.
- Added scm_branch option to inventory_sources role.
- Corrected various readmes.
- Credentials role credential type set to mandatory. This would fail in the past if it was not set, this just codifies it.
- If someone wants to have the old behavior, or only update projects with dispatch, the dispatch variable controller_configuration_dispatcher_roles can be overwritten and customized.
- Instances role - changed default of node_type and node_state to omit, as generally these cannot be changed on existing instances unless deploying new instances.
- Inventory role - added input_inventories option for constructed inventories.
- Removed project_update from dispatch. This is because with bringing update_project option in line with the module options, it was running twice both in project and project update. Since both roles use the same variable controller_projects.
- Set the default behavior of project_update to run the update as true, unless the user explicitly sets the variable update_project to overide the default behavior. This is because if the user is specifically calling project_update it should by default update the project.
- Updated workflow job template options to use non depreciated names for options. This should not affect any operations.
- added alias's for applicable roles to use the variables set by the awx cli export.
- added get_stats.yml playbook in the playbook folder to get some basic info on a Tower/Controller instance
- added option for using the export form of default execution environment.
- added option to roles role to support upcoming change to allow lists of teams and users to be used in the module.
- added options to license role to allow use of subcription lookup or pool_id.

Bugfixes
--------

- Fixed defaults for values that are lists.
- Fixed filetree read to error when organization not defined.
- Fixed rrule in schedules to not be mandatory.

v2.3.1
======

Bugfixes
--------

- Added argument_spec for all roles
- Ensures vars get loaded properly by dispatch role

v2.3.0
======

Minor Changes
-------------

- Adapt filetree_read role tests playbook config-controller-filetree.yml.
- Add new type of objects for object_diff role:  applications, execution environments, instance groups, notifications and schedules
- Add no_log to all tasks that populates data to avoid exposing encrypted data
- Add task to add Galaxy credentials and Execution Environments to Organization.
- Added argument_spec for all roles
- Set the variables to assign_galaxy_credentials_to_org and assign_default_ee_to_org to false in the task to run all roles at dispatch role.
- avoid to create orgs during drop_diff
- fixed an extra blank line in schedules readme that was breaking the table
- removed references to redhat_cop as a collection namespace in the readme files.

Breaking Changes / Porting Guide
--------------------------------

- updated object_diff role to use the infra namespace, that means to use the role it requires the infra version of the collection. Previous version required the redhat_cop

Bugfixes
--------

- Fixed name of task for inventory source update
- Fixed variable definitions in readmes
- Removed master_role_example as no longer required (this wasn't a functional role)

v2.2.5
======

Minor Changes
-------------

- Add max_forks, max_concurrent_jobs as options to instance_groups role
- Add no_log everywhere controller_api_plugin is used to avoid to expose sensitive information in case of crashes.
- Add no_log everywhere controller_api_plugin is used to avoid to expose sensitive information in case of crashes.
- Add or fix some variables or extra_vars exported from objects like notifications, inventory, inventory_source, hosts, groups, jt or wjt.
- Add roles object to object_diff role and controller_object_diff lookup plugin.
- Fix one query with controller_password to change it and set oauth_token=controller_oauthtoken.
- Fixed typos in README.md.
- Improve template to export settings with filetree_create role. Settings will be in yaml format.
- Renamed the field `update` to `update_project` to avoid colliding with the Python dict update method
- Renamed variable controller_workflow_job_templates to controller_workflows (the previos one was not used at all).
- Renamed variable controller_workflow_job_templates to controller_workflows (the previos one was not used at all).
- return_all: true has been added to return the maximum of max_objects=query_controller_api_max_objects objects.

Bugfixes
--------

- Enable the ability to define simple_workflow_nodes on workflow_job_templates without the need to set the `state` on a workflow_job_template (https://github.com/redhat-cop/controller_configuration/issues/297).

v2.2.4
======

Minor Changes
-------------

- Update release process to avoid problems that have happened and automate it.
- removed all examples from repo outside of readmes

Breaking Changes / Porting Guide
--------------------------------

- infra.controller_configuration 2.2.3 is broken, it is aap_utilities release. We are bumping the version to minimize the issues.
- rewrote playbooks/controller_configure.yml and removed all other playbooks

Removed Features (previously deprecated)
----------------------------------------

- update_on_project_update in inventory_source as an option due to the awx module no longer supports this option.

v2.1.9
======

Major Changes
-------------

- Added instance role to add instances using the new awx.awx.instance module.

Minor Changes
-------------

- Update options on inventories, job templates, liscence, projects, schedules, and workflow_job_templates roles to match latest awx.awx release

v2.1.8
======

Minor Changes
-------------

- Add a way to detect which of `awx.awx` or `ansible.controller` collection is installed. Added to the playbooks and examples.
- Add markdown linter
- Add the current object ID to the corresponding output yaml filename.
- Fix all linter reported errors
- Move linter configurations to root directory
- Organize the output in directories (one per each object type).
- Remove json_query and jmespath dependency from filetree_create role.
- Update linter versions

Bugfixes
--------

- Fixed optional lists to default to omit if the list is empty.
- Reduce the memory usage on the filetree_create role.

v2.1.7
======

Major Changes
-------------

- Adds Configuration as Code filetree_create - A role to export and convert all  Controller's objects configuration in yaml files to be consumed with previous roles.
- Adds Configuration as Code filetree_read role - A role to load controller variables (objects) from a hierarchical and scalable directory structure.
- Adds Configuration as Code object_diff role - A role to get differences between code and controller. It will give us the lists to remove absent objects in the controller which they are not in code.

Minor Changes
-------------

- Adds credential and organization options for schedule role.
- inventory_sources - update ``source_vars`` to parse Jinja variables using the same workaround as inventories role.

v2.1.6
======

Bugfixes
--------

- Fixed broken documentation for controller_object_diff plugin

v2.1.5
======

Major Changes
-------------

- Adds dispatch role - A role to run all other roles.

Bugfixes
--------

- Changed default interval for inventory_source_update, project_update and project to be the value of the role's async delay value. This still defaults to 1 if the delay value is not set as previously.

v2.1.4
======

Bugfixes
--------

- Fixes async to work on default execution enviroments.
- Fixes inventories hardcoded 'no_log' true on the async job check task.

v2.1.3
======

Minor Changes
-------------

- Added asynchronous to {organizations,credentials,credential_types,inventories,job_templates} task to speed up creation.
- Allow setting the organization when creating users.
- Update to controller_object_diff lookup plugin to better handle group, host, inventory, credential, workflow_job_template_node and user objects.
- Update to controller_object_diff lookup plugin to better handle organizations.

Breaking Changes / Porting Guide
--------------------------------

- galaxy credentials in the organization role now require assign_galaxy_organizations_to_org to be true.

Bugfixes
--------

- Fixes option of `survey_spec` on job_templates role.

v2.1.1
======

Minor Changes
-------------

- Allows for using the roles for deletion to only use required fields.
- Changed default to omit for several fields for notification templates and inventor sources.
- These changes are in line with the modules required fields.

Bugfixes
--------

- warn on default if the api list fed to controller_object_diff lookup is empty

v2.1.0
======

Major Changes
-------------

- added diff plugin and tests for diff plugin to aid in removal tasks

Minor Changes
-------------

- Added new options for adding manifest to Ansible Controller inc. from a URL and from b64 encoded content
- added tests for the project and inventory source skips

Bugfixes
--------

- Fixed readme's to point in right direction for workflows and the export model in examples
- Moved Example playbooks to the example directory
- Removes json_query which is not in a RH Certified collection so does not receive support and replaced with native ansible filters
- Updated workflow inventory option to be able to use workflows from the export model.
- added default to organization as null on project as it is not required for the module, but it is highly recommended.
- added when to skip inventory source update when item is absent
- added when to skip project update when item is absent

v2.0.0
======

Major Changes
-------------

- Created awx and controller playbook that users can invoke for using the collection

Minor Changes
-------------

- Additional module options have been added such as instance_groups and copy_from where applicable.
- All role tests have been converted to use one format.
- Created Readme for playbook in the playbooks directory
- Removed the playbook configs folder, it was previously moved to the .github/playbooks directory

Breaking Changes / Porting Guide
--------------------------------

- All references to tower have been changed to Controller.
- Changed all module names to be in line with changes to awx.awx as of 19.2.1.
- Changed variable names for all objects from tower_* to controller_*.
- Removed depreciated module options for notification Templates.

Bugfixes
--------

- Changed all references for ansible.tower to ansible.controller
- Fixed issue where `credential` was not working for project and instead the old `scm_credential` option remained.

v1.5.0
======

Major Changes
-------------

- Removed testing via playbook install that was removed in awx 18.0.0.
- Updated testing via playbook to use minikube + operator install.

Breaking Changes / Porting Guide
--------------------------------

- Examples can also be found in the playbooks/tower_configs_export_model/tower_workflows.yml
- If you do not change the data model, change the variable 'workflow_nodes' to 'simplified_workflow_nodes'.
- More information can be found either in the Workflow Job Template Readme or on the awx.awx.tower_workflow_job_template Documentation.
- The Tower export model is now the default to use under workflow nodes. This is documented in the workflow job templates Readme.
- Users using the tower export model previously, do not need to make any changes.
- Workflow Schemas to describe Workflow nodes have changed.

Bugfixes
--------

- Allow tower_hostname and tower_validate_certs to not be set in favour of environment variables being set as per module defaults.
- Changes all boolean variables to have their default values omitted rather than using the value 'default(omit, true)' which prevents a falsy value being supplied.

v1.4.1
======

Major Changes
-------------

- Added execution environments option for multiple roles.
- Added execution environments role.

Bugfixes
--------

- Fix tower_templates default

v1.3.0
======

Bugfixes
--------

- Fixed an issue where certain roles were not taking in tower_validate_certs

v1.2.0
======

Breaking Changes / Porting Guide
--------------------------------

- removed awx.awx implicit dependency, it will now be required to manually install awx.awx or ansible.tower collection

v1.1.0
======

Major Changes
-------------

- Added the following roles - ad_hoc_command, ad_hoc_command_cancel, inventory_source_update, job_launch, job_cancel, project_update, workflow_launch
- Updated collection to use and comply with ansible-lint v5

Minor Changes
-------------

- Fixed default filters to use true when necessary and changed a few defaults to omit rather then a value or empty string.
- updated various Readmes to fix typos and missing information.

Breaking Changes / Porting Guide
--------------------------------

- Removed kind from to credentials role. This will be depreciated in a few months. Kind arguments are replaced by the credential_type and inputs fields.
- Updated to allow use of either awx.awx or ansible.tower

Bugfixes
--------

- Corrected README for tower_validate_certs variable defaults on all roles

v1.0.2
======

Minor Changes
-------------

- added alias option for survey to survey_spec in workflows.
- updated documentation on surveys for workflows and job templates

v1.0.0
======

Major Changes
-------------

- Updated Roles to use the tower_export model from the awx command line.
- credential_types Updated to use the tower_export model from the awx command line.
- credentials Updated to use the tower_export model from the awx command line.
- inventory Updated to use the tower_export model from the awx command line.
- inventory_sources Updated to use the tower_export model from the awx command line.
- job_templates Updated to use the tower_export model from the awx command line.
- projects Updated to use the tower_export model from the awx command line.
- teams Updated to use the tower_export model from the awx command line.
- users Updated to use the tower_export model from the awx command line.

Minor Changes
-------------

- updated to allow vars in messages for notifications.
- updated tower workflows related role `workflow_job_templates` to include `survey_enabled` defaulting to `false` which is a module default and `omit` the `survey_spec` if not passed.
- updated various roles to include oauth token and tower config file.

Breaking Changes / Porting Guide
--------------------------------

- Removed depreciated options in inventory sources role (source_regions, instance_filters, group_by)
- Renamed notifications role to notification_templates role as in awx.awx:15.0. The variable is not tower_notification_templates.

v0.2.1
======

Minor Changes
-------------

- Changelog release cycle

v0.2.0
======

Minor Changes
-------------

- Added pre-commit hook for local development and automated testing purposes
- Standardised and corrected all READMEs

Bugfixes
--------

- Removed defaulted objects for all roles so that they were not always run if using a conditional against the variable. (see https://github.com/redhat-cop/tower_configuration/issues/68)

v0.1.0
======

Major Changes
-------------

- Groups role - Added groups role to the collection
- Labels role - Added labels role to the collection
- Notifications role - Added many options to notifications role
- Workflow Job Templates role - Added many options to WJT role

Minor Changes
-------------

- GitHub Workflows - Added workflows to run automated linting and integration tests against the codebase
- Hosts role - Added new_name and enabled options to hosts role
- Housekeeping - Added CONTRIBUTING guide and pull request template
- Inventory Sources role - Added notification_templates_started, success, and error options. Also added verbosity and source_regions options.
- Teams role - Added new_name option to teams role
- Test Configs - Added full range of test objects for integration testing

Bugfixes
--------

- Fixed an issue where tower_validate_certs and validate_certs were both used as vars. Now changed to tower_validate_certs
