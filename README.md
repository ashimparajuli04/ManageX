# ManageX

<p align="center">
  <strong>A modular, multi-tenant management platform with fine-grained RBAC and realtime collaboration.</strong>
  <br>
  Built to explore the architecture behind real-world organization-based management systems.
</p>

<p align="center">
  🚧 <strong>Under active development</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Alembic-5C2D91?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" />
</p>

---

## 🧩 What is ManageX?

ManageX is a management platform designed around **organizations, members, roles, permissions, and modular features**.

Users can belong to multiple organizations, each organization can define its own roles and access rules, and individual module instances can have their own permissions.

The project is intentionally being built beyond a basic CRUD application, with a focus on:

* Multi-tenant architecture
* Fine-grained authorization
* Modular feature design
* Relational database modeling
* REST API architecture
* Realtime collaboration
* Scalable backend design

ManageX is currently under construction, with the backend architecture being developed before the platform's larger management modules are added.

---

## 🏗️ Architecture

ManageX is organized around several interconnected domains:

| Domain               | Responsibility                          |
| -------------------- | --------------------------------------- |
| 👤 **Identity**      | Users and authentication                |
| 🏢 **Organizations** | Organizations and their members         |
| 🎭 **Roles**         | Organization-specific roles             |
| 🔐 **Permissions**   | System and instance-level authorization |
| 🧩 **Modules**       | Reusable module instances               |
| ✉️ **Invitations**   | Organization membership invitations     |
| ⚡ **Realtime**       | Presence, broadcasts, and live activity |

<details>
<summary><strong>View detailed data model</strong></summary>

```text
                           ┌──────────────┐
                           │     User     │
                           └──────┬───────┘
                                  │
                                  ▼
                       ┌────────────────────┐
                       │ OrganizationUser   │
                       └─────────┬──────────┘
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │    Organization     │
                      └──────┬─────────┬────┘
                             │         │
                   ┌─────────┘         └─────────────┐
                   ▼                                 ▼
              ┌──────────┐                   ┌────────────────┐
              │   Role   │                   │ ModuleInstance │
              └────┬─────┘                   └───────┬────────┘
                   │                                  │
          ┌────────┴────────┐                         ▼
          ▼                 ▼                ┌──────────────────┐
┌──────────────────┐ ┌──────────────────┐    │InstancePermission│
│SystemPermission  │ │RoleSystemPerm.   │    └────────┬─────────┘
└──────────────────┘ └──────────────────┘             │
          ▲                                           ▼
          │                                  ┌──────────────────┐
          │                                  │RoleInstancePerm. │
          │                                  └──────────────────┘
          │
          │
   ┌──────┴─────────────┐
   │                    │
   ▼                    ▼
┌──────────────┐  ┌─────────────────┐
│   System     │  │    Instance     │
│   Override   │  │    Override     │
└──────────────┘  └─────────────────┘
```

</details>

---

## 🔐 Authorization

Authorization is one of the core parts of ManageX.

Rather than relying on a fixed set of hard-coded roles, organizations can define their own roles and assign permissions to them.

### System Permissions

System permissions control organization-wide features.

```text
organization.view
organization.edit

role.view
role.create
role.edit
role.delete

member.view
member.invite
member.remove
```

### Instance Permissions

Some modules can exist as multiple independent instances within an organization.

For example:

```text
Inventory #1
├── view
├── create
├── edit
└── delete

Inventory #2
├── view
└── edit
```

This allows access to be controlled at the **individual module-instance level**, rather than only at the module level.

### Permission Overrides

Roles provide the normal permission set for a user, but individual users can also receive explicit permission overrides.

```text
Role
 │
 ├── System permissions
 │
 └── Instance permissions
          │
          ▼
    User-specific
      overrides
       ├── allow
       └── deny
```

This makes it possible to handle cases such as:

> A Manager can edit inventory, but a particular Manager can be denied access to one specific inventory instance.

---

## ⚡ Realtime Collaboration

Realtime collaboration is planned as part of the platform.

The goal is to allow users working inside the same module instance to see each other's presence and activity.

For example:

```text
┌─────────────────────────────────┐
│ Inventory                       │
│                                 │
│  👤 Ashim     👤 Bob            │
│  ● viewing    ● editing         │
│                                 │
│  2 people currently here        │
└─────────────────────────────────┘
```

Planned realtime functionality includes:

* 👥 User presence
* 🟢 Join/leave events
* ⌨️ Activity and typing indicators
* 📡 Broadcast events
* 🔄 Live updates
* 🧩 Module-instance-specific channels

### Realtime Architecture

The planned deployment architecture separates **application authority** from **realtime communication**.

```text
                         ┌─────────────────┐
                         │     Next.js     │
                         │    Frontend     │
                         └────────┬────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                  REST                       Realtime
                    │                           │
                    ▼                           ▼
           ┌─────────────────┐        ┌─────────────────┐
           │     FastAPI     │        │    Supabase     │
           │                 │        │    Realtime     │
           │ Authentication  │        │                 │
           │ Authorization   │        │ Presence        │
           │ Business Logic  │        │ Broadcasts      │
           │ REST API        │        │ Activity        │
           └────────┬────────┘        └─────────────────┘
                    │
                    ▼
           ┌─────────────────┐
           │   PostgreSQL    │
           │    Supabase     │
           └─────────────────┘
```

**FastAPI remains the authority.**

Supabase Realtime is only intended to provide realtime communication such as presence and broadcasts.

Authentication, authorization, permissions, and business rules remain under the control of the FastAPI backend.

Realtime clients are never treated as an authority for determining whether an operation is allowed.

---

## 🗄️ Database Models

ManageX currently contains **12 interconnected SQLAlchemy models** covering identity, organizations, roles, permissions, modules, and authorization relationships.

<details>
<summary><strong>View database models</strong></summary>

### User

| Column          | Type       | Constraints     |
| --------------- | ---------- | --------------- |
| `id`            | int        | PK              |
| `email`         | str        | unique, indexed |
| `username`      | str        | unique, indexed |
| `first_name`    | str        |                 |
| `middle_name`   | str | None | nullable        |
| `last_name`     | str        |                 |
| `password_hash` | str        |                 |
| `is_active`     | bool       | default `True`  |

### Organization

| Column     | Type | Constraints     |
| ---------- | ---- | --------------- |
| `id`       | int  | PK              |
| `name`     | str  | not null        |
| `owner_id` | int  | FK → `users.id` |

### OrganizationUser

| Column            | Type       | Constraints             |
| ----------------- | ---------- | ----------------------- |
| `id`              | int        | PK                      |
| `user_id`         | int        | FK → `users.id`         |
| `organization_id` | int        | FK → `organizations.id` |
| `date_joined`     | datetime   |                         |
| `role_id`         | int | None | FK → `roles.id`         |
| `is_active`       | bool       | default `True`          |

Unique constraint:

```text
(user_id, organization_id)
```

### Invite

Handles organization membership invitations.

```text
organization_id
user_identifier
invited_by
status
created_at
```

Supported states:

```text
pending
accepted
rejected
seen
```

### Role

Roles belong to an organization.

```text
id
name
organization_id
```

Role names are unique within an organization.

### SystemPermission

Defines organization-wide permissions.

```text
id
feature
action
```

Examples:

```text
role.create
role.delete
member.invite
organization.edit
```

### RoleSystemPermission

Association table between roles and system permissions.

```text
role_id
system_permission_id
```

Uses a composite primary key.

### ModuleInstance

Represents an individual instance of a module inside an organization.

```text
id
name
template
organization_id
```

### InstancePermission

Defines permissions available for a particular module instance.

```text
id
instance_id
action
```

### RoleInstancePermission

Association table between roles and instance permissions.

```text
role_id
instance_permission_id
```

Uses a composite primary key.

### SystemPermissionOverride

Allows individual users to override system-level permissions.

```text
id
user_id
permission_id
effect
```

### InstancePermissionOverride

Allows individual users to override permissions for specific module instances.

```text
id
user_id
instance_permission_id
effect
```

</details>

---

## 🛠️ Tech Stack

### Backend

* **Python**
* **FastAPI**
* **SQLAlchemy**
* **Pydantic**
* **Alembic**

### Database

* **PostgreSQL**
* **Supabase**

### Frontend

* **Next.js**
* **React**

### Realtime

* **Supabase Realtime**

---

## 📌 Current Progress

* [x] User authentication
* [x] Organization creation
* [x] Organization membership
* [x] Organization invitations
* [x] Custom organization roles
* [x] System permissions
* [x] Module instances
* [x] Instance-level permissions
* [x] User permission overrides
* [x] Database migrations with Alembic
* [x] REST API
* [ ] Complete permission enforcement
* [ ] Management modules
* [ ] Realtime user presence
* [ ] Realtime broadcasts
* [ ] Live activity indicators
* [ ] Frontend
* [ ] Automated tests
* [ ] Production deployment

---

## 🗺️ Roadmap

```text
Foundation
    │
    ├── Authentication ──────────────── ✓
    ├── Organizations ──────────────── ✓
    ├── Membership ─────────────────── ✓
    └── Invitations ────────────────── ✓
    │
    ▼
Authorization
    │
    ├── Roles ──────────────────────── ✓
    ├── System permissions ─────────── ✓
    ├── Instance permissions ───────── ✓
    ├── Permission overrides ───────── ✓
    └── Permission enforcement ─────── 🚧
    │
    ▼
Modules
    │
    ├── Module architecture ────────── 🚧
    ├── Management features ────────── 📋
    └── Module workflows ───────────── 📋
    │
    ▼
Realtime
    │
    ├── Supabase Realtime ──────────── 📋
    ├── User presence ──────────────── 📋
    ├── Broadcast events ───────────── 📋
    └── Activity indicators ────────── 📋
    │
    ▼
Platform
    │
    ├── Frontend ───────────────────── 📋
    ├── Testing ────────────────────── 📋
    └── Production deployment ─────── 📋
```

**Legend:** ✓ Complete · 🚧 In progress · 📋 Planned

---

## 🎯 Project Goals

ManageX is being built as a large-scale portfolio project to explore the architectural problems that appear in real-world management platforms.

The main goals are:

* Build a proper multi-tenant architecture
* Implement fine-grained RBAC
* Support instance-level authorization
* Explore user-specific permission overrides
* Build modular management features
* Design a relational database around real application requirements
* Build and maintain a REST API
* Explore realtime collaboration
* Learn production-oriented deployment architecture

The project is still under construction, and the architecture will continue to evolve as new requirements are introduced.

---

<p align="center">
  <strong>ManageX is being built, one subsystem at a time.</strong>
</p>
