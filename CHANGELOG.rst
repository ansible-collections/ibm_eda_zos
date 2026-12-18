===============================
ibm.ibm\_eda\_zos Release Notes
===============================

.. contents:: Topics

v1.2.0
======

Release Summary
---------------

Release Date: '2026-12-18'

Release 1.2.0 of the ibm.ibm_eda_zos collection adds an automated response
workflow for zSecure alert C2P1109I (SPECIAL authority used by a non-SPECIAL
user). The new *1109_special_authority* rulebook launches an AAP workflow
that investigates the user with RACF profile and SMF type 80 history,
requests approval from the security team by email, and then ends the user's
TSO session and revokes the user. The new *uaudit_user* playbook sets the
UAUDIT attribute on a user. Playbooks that gather information or change
users now handle an unreachable z/OS host, so the alert email is still sent
and the summary report shows ``Failed``. Rulebooks now use the Kafka
``cafile`` option, and playbooks read module output from ``stdout_lines``.
This release requires ibm.ibm_zos_core 2.1.0 or later.

Minor Changes
-------------

- Added *uaudit_user* playbook for setting UAUDIT attribute on a user
- Added the *1109_investigate* playbook, which reads the user's RACF profile with zos_user_info, reads the user's recent SMF type 80 command history with a zSecure CARLa batch job submitted with zos_job_submit, and emails an approval request to the security team.
- Added the *1109_notify_investigate* playbook, which emails the outcome (success, partial, failed, denied or investigation failed) to the security team.
- Added the *1109_special_authority* rulebook, which launches the "EDA - Alert 1109 Response Workflow" in AAP when zSecure alert C2P1109I (SPECIAL authority used by a non-SPECIAL user) is received.
- Added the *tso_cancel_user* and *racf_revoke* playbooks, which end the user's TSO session and revoke the user after approval. *racf_revoke* checks the result with zos_user_info.
- Raised the minimum version of the ibm.ibm_zos_core collection in collections/requirements.yml from 1.13.1 to 2.1.0, because the 1109 playbooks use zos_user_info.

Bugfixes
--------

- Renamed the 1107/1108 alert email template from *racf_1107_1108_alert.j2* to *racf_1107_1108_alert.html.j2*.
- Updated the *1607_diagnostic*, *gather_listuser_information* and *gather_password_policy_information* playbooks so that the status line in the summary report shows ``Failed`` when the z/OS host is unreachable, instead of ``Success``.
- Updated the *1607_diagnostic*, *gather_listuser_information*, *gather_password_policy_information* and *remove_uid_access* playbooks to read module output from ``stdout_lines`` instead of ``content``, to match the ibm.ibm_zos_core 2.1.0 output attributes.
- Updated the *gather_password_policy_information* and *gather_listuser_information* playbooks so that an unreachable z/OS host no longer stops the play before the alert email is sent. The ``SETROPTS LIST`` and ``LU`` tasks now use ``ignore_unreachable``, and the alert email reports the fallback values.
- Updated the *quarantine_user*, *unquarantine_user*, *remove_uid_access*, *uaudit_user* and *setr_jes_batchallracf* playbooks so that an unreachable z/OS host no longer fails the job and the email notification is still sent.
- Updated the rulebooks for alerts 1101, 1103, 1107/1108, 1111, 1212, 1213 and 1607 to pass the Kafka CA certificate with the ``cafile`` option instead of ``ssl_cafile``.

v1.1.0
======

Release Summary
---------------

Release Date: '2026-09-16'

Release 1.1.0 of the ibm.ibm_eda_zos collection adds new rulebooks for
detecting READ/UPDATE access to sensitive data sets (alerts 1212, 1213) and
SMF record flood events (alert 1607). The ``security_alerts`` event filter
is extended with ``dataset``, ``resource``, ``smf``, and UNIX authority
fields for richer event data extraction. Includes a Slack integration via the
*send_slack_message* playbook for real-time security alert notifications.

Minor Changes
-------------

- Added *smf_1607_alert_email* HTML email template for formatted SMF record flood alert notifications including alert summary, correlated IFA780A message, and display the SMF diagnostic output
- Added ``dataset`` sub-object to ``security_alerts`` event filter with fields ``dataset_name``, ``pds_member``, ``volume_serial``, and ``program_name`` for extracting z/OS data set attributes from predefined zSecure alert messages.
- Added ``resource`` sub-object to ``security_alerts`` event filter with fields ``resource_class`` and ``resource_name`` for extracting RACF resource information from predefined zSecure alert messages.
- Added ``smf`` sub-object to ``security_alerts`` event filter with fields ``smf_record_type``, ``smf_subsystem``, ``smf_records_lost``, and ``wto_msgid`` for extracting SMF and WTO diagnostic data from predefined zSecure alert messages.
- Added ``unix_path``, ``access_level``, ``authority_type``, and ``user_category`` fields to ``security_alerts`` event filter for extracting UNIX path, access, and authority metadata from predefined zSecure alert messages.
- Added playbook *send_slack_message* for sending Slack notifications to security administrators when a zSecure alert is detected
- Added rulebook *1212_access_read_data_set* for detecting READ-or-higher access to sensitive data sets (alert 1212)
- Added rulebook *1213_access_update_data_set* for detecting UPDATE-or-higher access to sensitive data sets (alert 1213)
- Added rulebook for detecting SMF record flood events using two-event correlation between the IFA780A WTO message and zSecure alert C2P1607I (alert 1607)
- Created *1607_diagnostic* playbook to display SMF output(D SMF) and extract the flooded SMF record type from the correlated IFA780A event

v1.0.0
======

Release Summary
---------------

Release Date: '2026-06-18'
Initial release of the ibm.ibm_eda_zos collection, providing Event Driven Ansible
solutions for IBM Z security monitoring and automated response capabilities.
This collection integrates with zSecure alerts and provides comprehensive
security event handling for z/OS environments.

Major Changes
-------------

- Added security_alerts event filter plugin for processing zSecure alerts from Kafka
- Initial release of ibm.ibm_eda_zos collection for Event Driven Ansible on IBM Z

Minor Changes
-------------

- Add documentation for collection usage and examples
- Added HTML email templates for formatted security alert notifications with alert-specific layouts
- Added rulebook for detecting invalid password limit exceeded events (alert 1111)
- Added rulebook for detecting logon attempts by unknown users (alert 1101)
- Added rulebook for monitoring superuser logon events (alert 1103)
- Added rulebook for tracking group authorization status changes (alerts 1107/1108)
- Created *gather_listuser_information* playbook for user account details
- Created *gather_password_policy_information* playbook for policy compliance checks
- Created *quarantine_user* playbook for automated account suspension
- Created *remove_uid_access* playbook for emergency access revocation
- Created *send_alert_email* playbook for security notification distribution
- Created *setr_jes_batchallracf* playbook for JES batch security configuration
- Created *unquarantine_user* playbook for account restoration
- Included base template with consistent styling and reusable components for RACF user information

Known Issues
------------

- **Alert Format Compatibility**: The *security_alerts* event filter extracts
  attributes based on user-specific zSecure alert message patterns. Some custom
  or non-standard alert formats may not be fully parsed.

  **Workaround**: For unsupported formats, you can use Ansible-supported operators
  in rule conditions to identify specific alerts, and Jinja2 filters (including 
  Python string methods) in the action section to extract data for playbook variables.

  **Example Event Structure**

  Below is an example of an incoming Kafka event for alert "Update on APF data set (1204)":

  .. code-block:: json

     {
       "headerName": "zOS-SYSLOG-Console:1.0.0",
       "hasHeaderTopic": "true",
       "metadata": "sample_host.ibm.com,SYSLOG,1.0.0,zOS-SYSLOG-Console,ZOS_HOST-SYSLOG,-0400,XESDEV,ZOS_HOST,1774419235120",
       "message": "NC,002B,26083 23.13.55.120 -0700,ZOS_HOST,TSU00121,USRT004 ,00000000000000000000000000000000,00000210,USRT004 ,80,\" C2P1204I Update by user C##ASCH on APF data set C##A.D.C##NEW.APF.LOAD\""
     }

  **Custom Parsing Example**

  The following rulebook demonstrates how to parse custom alert formats using
  Ansible operators in conditions and Jinja2 filters in actions:

  .. code-block:: yaml

     - name: Process APF dataset alert
       hosts: all
       sources:
         - ansible.eda.kafka:
             host: localhost
             port: 9092
             topic: zsecure-alerts
       rules:
         - name: Extract username and dataset from APF alert
           # Condition: Use Ansible operator to match specific alert code C2P1204I
           condition: event.body.message is search("C2P1204I", ignore_case=false)
           
           action:
             run_playbook:
               name: handle_apf_alert.yml
               extra_vars:
                 # Action: Use Jinja2 filters to extract username (C##ASCH) and
                 # dataset name (C##A.D.C##NEW.APF.LOAD) to pass to playbook
                 username: "{{ event.body.message.split('user')[1].strip().split()[0] }}"
                 dataset_name: "{{ event.body.message.split('data set')[1].strip().split()[0] }}"
                 full_event: "{{ event }}"

  This approach allows you to handle any alert format by customizing the parsing
  logic in your rulebooks.
