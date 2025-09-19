📌 What the file is

It’s a ServiceNow update set export (sys_remote_update_set).

Update sets in ServiceNow capture configuration changes (dictionary, ACLs, roles, modules, applications, etc.) so they can be moved between instances (like from development → test → production).

The file you provided is an XML representation of those captured changes.

📋 Main contents of this update set

From the records inside, the update set includes:

Application & Module Creation

A custom application called “Operations related” (sys_app_application).

Related modules (sys_app_module and sys_ui_module) that make the application visible in the navigation pane.

Custom Table (u_operations_related)

A new table u_operations_related is defined.

Dictionary entries (fields) created for this table, for example:

u_name (String, length 40)

u_issue (String, length 40)

u_assigned_to_group (Reference to sys_user_group)

u_ticket_raised_date (Date field)

Field Labels / Documentation

Labels for the fields above, e.g. “Name,” “Issue,” “Assigned to group,” “Ticket raised Date,” etc.

Access Control Rules (ACLs)

ACLs created to manage read/write/create permissions on the u_operations_related table and its fields.

Example: u_operations_related.u_name → Write ACL.

Example: u_operations_related.u_service_request_no → Write ACL.

User Roles

Custom roles created, such as:

Certification_role (for handling certification issues).

Platform_role

u_operations_related_user

These roles are linked to ACLs for restricting table access.

Role-to-ACL Mappings

Records connecting the custom roles to ACLs.

Example: Certification_role mapped to the ACL for u_operations_related.

CMDB Workspace Metadata

One record for CMDB Workspace multisource class metadata, specifically for the cmdb_ci_hardware table (100% CI count).

📝 In summary

This update set (New Update Set) is mainly about creating and configuring a custom application “Operations related” in ServiceNow, with:

A new custom table (u_operations_related)

Custom fields (Name, Issue, Assigned to group, Ticket raised Date)

Field labels for UI clarity

ACLs for security and permissions

Custom roles (Certification_role, Platform_role, u_operations_related_user)

Application and navigation modules so users can access the table

A CMDB workspace metadata entry
