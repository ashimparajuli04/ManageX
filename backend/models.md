# Models

All SQLAlchemy models, defined as subclasses of `Base` (`app/core/database.py`).

## User — `app/user/models.py`

Table: `users`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| email | str | unique, indexed |
| username | str | unique, indexed |
| first_name | str | |
| middle_name | str \| None | nullable |
| last_name | str | |
| password_hash | str | |
| is_active | bool | default `True` |

Relationships:
- `organization_users` -> `OrganizationUser`
- `owned_organizations` -> `Organization` (via `owner_id`)
- `invitations` -> `Invite`

## Organization — `app/organization/models.py`

Table: `organizations`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| name | str | not null |
| owner_id | int | FK -> `users.id`, indexed |

Relationships:
- `organization_users` -> `OrganizationUser`
- `owner` -> `User`
- `roles` -> `Role`

## Invite — `app/invite/models.py`

Table: `invites`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| organization_id | int | FK -> `organizations.id` (ondelete CASCADE), indexed |
| user_identifier | str | indexed |
| invited_by | int | FK -> `users.id` (ondelete CASCADE), indexed |
| status | InviteStatus | stored as str, default `pending`, indexed |
| created_at | datetime (tz) | default `datetime.now(UTC)` |

Unique constraint: `unique_invite` (`organization_id`, `user_identifier`, `invited_by`)

Enum `InviteStatus`:
- `PENDING` = `pending`
- `ACCEPTED` = `accepted`
- `REJECTED` = `rejected`
- `SEEN` = `seen`

## ModuleInstance — `app/module_instance/models.py`

Table: `module_instances`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| name | str | |
| template | str | |
| organization_id | int | FK -> `organizations.id`, indexed |

Unique constraint: `unique_module_instance_name_organization` (`name`, `organization_id`)

## OrganizationUser — `app/organization_user/models.py`

Table: `organization_users`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| user_id | int | FK -> `users.id`, indexed |
| organization_id | int | FK -> `organizations.id`, indexed |
| date_joined | datetime (tz) | default `datetime.now(UTC)` |
| role_id | int \| None | FK -> `roles.id`, indexed, nullable |
| is_active | bool | default `True` |

Unique constraint: `unique_user_organization` (`user_id`, `organization_id`)

Relationships:
- `user` -> `User`
- `organization` -> `Organization`
- `role` -> `Role`

## Role — `app/role_management/role/models.py`

Table: `roles`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| name | str | |
| organization_id | int | FK -> `organizations.id`, indexed |

Unique constraint: `unique_name_organization` (`name`, `organization_id`)

## SystemPermission — `app/role_management/system/system_permission/models.py`

Table: `system_permissions`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| feature | Feature | stored as str |
| action | Action | stored as str |

Unique constraint: `uc_feature_action` (`feature`, `action`)

Enum `Feature`:
- `ORGANIZATION` = `organization`
- `ROLE` = `role`
- `USER` = `user`
- `MEMBER` = `member`

Enum `Action`:
- `VIEW` = `view`
- `CREATE` = `create`
- `EDIT` = `edit`
- `DELETE` = `delete`
- `INVITE` = `invite`
- `REMOVE` = `remove`

## RoleSystemPermission — `app/role_management/system/role_system_permission/models.py`

Table: `role_system_permissions` (association table, composite PK)

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| role_id | int | FK -> `roles.id`, PK |
| system_permission_id | int | FK -> `system_permissions.id`, PK |

## SystemPermissionOverride — `app/role_management/system/system_permission_override/models.py`

Table: `system_permission_override`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| user_id | int | FK -> `users.id` |
| permission_id | int | FK -> `system_permissions.id` |
| effect | bool | |

## InstancePermission — `app/role_management/instance/instance_permission/models.py`

Table: `instance_permissions`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| instance_id | int | FK -> `module_instances.id`, indexed |
| action | Action | stored as str |

Unique constraint: `uc_instance_action` (`instance_id`, `action`)

`Action` enum is reused from `system_permission/models.py`.

## RoleInstancePermission — `app/role_management/instance/role_instance_permission/models.py`

Table: `role_instance_permissions` (association table, composite PK)

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| role_id | int | FK -> `roles.id`, PK |
| instance_permission_id | int | FK -> `instance_permissions.id`, PK |

## InstancePermissionOverride — `app/role_management/instance/instance_permission_override/models.py`

Table: `instance_permission_override`

| Column | Type | Constraints |
| ------ | ---- | ----------- |
| id | int | PK |
| user_id | int | FK -> `users.id` |
| instance_permission_id | int | FK -> `instance_permissions.id` |
| effect | bool | |

## Model index — `app/core/all_models.py`

Registers every model for Alembic autogeneration:

| Model | Module |
| ----- | ------ |
| User | `app/user/models.py` |
| Organization | `app/organization/models.py` |
| Invite | `app/invite/models.py` |
| ModuleInstance | `app/module_instance/models.py` |
| OrganizationUser | `app/organization_user/models.py` |
| Role | `app/role_management/role/models.py` |
| SystemPermission | `app/role_management/system/system_permission/models.py` |
| RoleSystemPermission | `app/role_management/system/role_system_permission/models.py` |
| SystemPermissionOverride | `app/role_management/system/system_permission_override/models.py` |
| InstancePermission | `app/role_management/instance/instance_permission/models.py` |
| RoleInstancePermission | `app/role_management/instance/role_instance_permission/models.py` |
| InstancePermissionOverride | `app/role_management/instance/instance_permission_override/models.py` |
