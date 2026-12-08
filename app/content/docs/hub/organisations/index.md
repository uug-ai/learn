---
title: "Organisations and projects"
description: "Understand how organisations, projects, memberships, roles, and resources fit together."
lead: "Understand how organisations and projects separate ownership, access, and resources."
date: 2026-08-11T00:00:00+00:00
lastmod: 2026-12-08T09:00:00+00:00
draft: false
images: []
menu:
  hub:
    parent: "hub"
weight: 303
toc: true
podcast: organisations-v2
---

An **organisation** is the tenant boundary for shared resources. A **project** separates operational resources inside that organisation. A **workspace** is the organisation/project pair selected for a session; it is not a separate stored entity.

A user can own or belong to more than one organisation without creating another login. Membership, resource ownership, authorization, and the currently selected workspace are separate concerns: selecting a workspace does not grant access to it.

> [!NOTE] Feature flags
> Organisation and project controls are opt-in and hierarchical. The organisation umbrella can override both families; otherwise their group and child flags apply independently. See [Feature flags]({{< ref "/docs/hub/feature-flags" >}}#organisations-and-projects) before enabling switching, creation, or settings.

## Core concepts

| Concept | Responsibility |
| --- | --- |
| Organisation | Owns shared Hub resources and organisation-level company, billing, and regional settings. |
| Project | Provides an operational and access boundary inside one organisation. Every project belongs to exactly one organisation. |
| Membership | Connects a user to an organisation, with its own status and optional expiry. Membership alone grants no capabilities. |
| Current organisation | Selects the organisation context used by organisation-aware Hub activity. |
| Current project | Selects the project context used by project-aware Hub activity. It is navigation state, not proof that the user may access the project. |
| Owner | A member holding the Owner role, which grants every permission in every project. An organisation has at least one owner; `ownerId` names the primary owner. |
| Role | A named set of permissions, defined once per organisation. A role is assignable at one level: organisation roles administer the organisation, project roles act on project resources. Roles never carry resources. |
| Role assignment | Grants one role to a principal (a member or a team) with an explicit scope, and optionally a time window and expiry. See [Authorization and rollout](#authorization-and-rollout) for when assignments decide access. |
| Team | A group of members inside one organisation that holds role assignments like a member. It is either managed in Hub or synced from an identity provider group. A team grants nothing by itself. |
| Identity provider connection | An organisation's own OpenID Connect provider, through which its people sign in and which can provision them with SCIM. See [Identity providers and SCIM]({{< ref "/docs/hub/identity-providers" >}}). |

## Organisation and project structure

An organisation is the parent identity, membership, billing, and policy boundary. A project is a child boundary used to isolate operational resources and access within that organisation.

```mermaid
flowchart TB
    O["Organisation<br/>Ownership, members, roles and billing"]
    O --> P1["Project 1<br/>Deterministic default project"]
    O --> P2["Another project"]
    P1 --> R1["Sites, groups and devices<br/>Recordings and derived results"]
    P2 --> R2["Sites, groups and devices<br/>Recordings and derived results"]
```

The same user identity can be a member of several organisations. In the shared assignment model, a project role is granted inside one project; a member who works in several projects holds one assignment per project. Organisation roles grant nothing inside projects. In an organisation in `rbac` mode, Hub decides access from these assignments; in a `legacy` organisation it still uses the existing account roles (see [Authorization and rollout](#authorization-and-rollout)). Hub does not create a separate user account for each project.

The records have separate responsibilities:

| Record | Relationship | Responsibility |
| --- | --- | --- |
| User | One person or service identity | Sign-in, profile, preferences, and current organisation/project selections. |
| Organisation membership | User + organisation | Membership lifecycle such as pending, active, suspended, revoked, or expired. It grants no capabilities by itself. |
| Project | Project + organisation | Names an access and resource boundary inside the organisation. |
| Role | Role + organisation | Defines capabilities such as viewing live video or managing devices, at organisation or project level. |
| Role assignment | Principal + organisation + role + scope | Grants a role to a member or a team and says where, and optionally when, that grant applies. |
| Team and team member | Team + organisation; user + team | Groups members so that one set of assignments applies to all of them. A synced team's members come from an identity provider group. |
| Identity provider connection | Connection + organisation | Signs the organisation's people in through its provider, links their accounts, and syncs their teams. |
| Operational resource | Resource + organisation + project | Places a site, group, device, recording, or derived result inside one project boundary. |

Organisation memberships and role assignments are sibling records joined by the same user and organisation identifiers. Assignments are not embedded in the membership, so membership lifecycle and authorization lifecycle can be managed independently.

## Model diagram

These diagrams show the shared domain models and their logical relationships, not database-enforced foreign keys.

### Go-model UML overview

The overview below combines the nineteen organisation/project-related types from the shared Go models: `User`, `Organisation`, `Project`, `OrganisationUser`, `Role`, `RoleAssignment`, `Principal`, `RoleAssignmentScope`, `TimeWindow`, `TimeWindowRange`, `OrganisationInvitation`, `InvitationAssignment`, `Team`, `TeamIdentityProvider`, `TeamMember`, `IdentityProviderConnection`, `IdentityProviderClaims`, `IdentityProviderScim`, and `IdentityLink`. ObjectID relationships and cardinalities are drawn explicitly because Go types alone do not identify the referenced entities.

![UML overview of users, organisations, projects, memberships, roles, assignments, invitations, teams, identity provider connections and identity links, and their embedded principals, scopes, and time windows](organisation-project.svg)

[Open the full-size SVG](organisation-project.svg) · [Download the PlantUML source](organisation-project.puml)

The diagram is a snapshot of the Go definitions. Only identity and selection fields are shown for `User`; supporting company, settings, audit, and operational resource types are not expanded, and methods are hidden. The records SCIM keeps per connection (`IdentityProviderScimUser`, `IdentityProviderScimGroup`) are not shown. Go field names and types are shown, not JSON/BSON field spellings or an API response schema. Credential fields identify model fields only; no credential values are included.

Every organisation has at least one **logical** project: its deterministic default. The `1..*` relationship includes that project even before its metadata document is materialized. Principals, scopes, and time windows are embedded values, not references to shared documents; an invitation embeds the same scope and time-window types for each assignment it will create.

> [!NOTE] Model versus runtime
> This diagram describes the shared model, not runtime authorization. Assignments, to members and to teams, decide access only in organisations in `rbac` mode, and identity provider connections are available only there. See [Authorization and rollout](#authorization-and-rollout).

The following smaller diagrams split ownership and access for readability. `ProjectResource` represents project-owned models such as `Site`, `Group`, `Device`, and `Media`; there is no collection with that name. Embedded company, settings, subscription, and audit fields are omitted from these smaller views.

### Ownership and membership

```mermaid
erDiagram
    User ||--o{ Organisation : owns
    User ||--o{ OrganisationUser : joins
    Organisation ||--o{ OrganisationUser : has_members
    Organisation ||--|{ Project : contains
    Project ||--o{ ProjectResource : owns

    User {
        ObjectID id PK
        ObjectID organisationId
        ObjectID projectId
    }
    Organisation {
        ObjectID id PK
        ObjectID ownerId FK
        string name
        string slug
        boolean isActive
    }
    OrganisationUser {
        ObjectID id PK
        ObjectID userId FK
        ObjectID organisationId FK
        string status
        datetime expiresAt
    }
    Project {
        ObjectID id PK
        ObjectID organisationId FK
        string name
        string slug
        boolean isActive
    }
    ProjectResource {
        ObjectID id PK
        string organisationId
        ObjectID projectId FK
    }
```

### Roles, assignments, and invitations

Each of these records belongs to an organisation. An assignment references a principal and one role; an invitation lists the assignments to create for its recipient on acceptance. Membership and assignments are joined through the user ID and `organisationId`, not a `membershipId` field.

```mermaid
erDiagram
    Role ||--o{ RoleAssignment : grants
    OrganisationInvitation ||--o{ InvitationAssignment : creates_on_accept
    Role ||--o{ InvitationAssignment : proposed_role

    Role {
        ObjectID id PK
        ObjectID organisationId FK
        string name
        string kind
        string key
        string assignableAt
        string grants
        string_array permissions
        object origin
        boolean isActive
    }
    RoleAssignment {
        ObjectID id PK
        ObjectID organisationId FK
        object principal
        ObjectID roleId FK
        object scope
        object timeWindow
        string source
        boolean isActive
        datetime expiresAt
    }
    OrganisationInvitation {
        ObjectID id PK
        ObjectID organisationId FK
        string email
        string tokenHash
        string status
        datetime expiresAt
    }
    InvitationAssignment {
        ObjectID roleId FK
        object scope
        object timeWindow
        datetime expiresAt
    }
```

### Teams and identity providers

A team holds assignments like a member does (`Principal.type` is `team`). Its members are separate `TeamMember` records. A synced team names its connection by name and its group by the provider's ID. An `IdentityLink` ties an account to a connection through the provider's subject. A membership that a connection's SCIM removed records that connection in `closedByConnectionId`.

```mermaid
erDiagram
    Organisation ||--o{ Team : has
    Team ||--o{ TeamMember : has_members
    User ||--o{ TeamMember : belongs_to
    Team ||--o{ RoleAssignment : principal_type_team
    Organisation ||--o{ IdentityProviderConnection : connects
    IdentityProviderConnection ||--o{ IdentityLink : links
    User ||--o{ IdentityLink : linked_as
    IdentityProviderConnection |o--o{ Team : syncs_by_name
    IdentityProviderConnection |o--o{ OrganisationUser : closed_membership

    Team {
        ObjectID id PK
        ObjectID organisationId FK
        string name
        string source
        string identityProvider_provider
        string identityProvider_externalGroupId
    }
    TeamMember {
        ObjectID id PK
        ObjectID teamId FK
        ObjectID userId FK
        string source
    }
    IdentityProviderConnection {
        ObjectID id PK
        ObjectID organisationId FK
        string name
        string issuer
        string clientId
        object claims
        boolean joinOnSignIn
        string provisioning
        boolean enabled
        object scim
    }
    IdentityLink {
        ObjectID id PK
        ObjectID userId FK
        ObjectID connectionId FK
        string subject
        string email
    }
```

### Identity and ownership fields

- `Organisation.ownerId` points to the **primary owner**: the accountable contact for billing and the contract. Ownership itself is the Owner role, which several members can hold; the primary owner must always hold it, and changing the primary owner changes nobody's role. `ownerId` is not the organisation's identifier, except where a legacy owner and its deterministic organisation deliberately share the same ID.
- `OrganisationUser` is the membership join. Its states are `pending`, `active`, `suspended`, and `revoked`. Expiry is an additional time constraint, not a fifth stored membership state. Its source records how the person joined: `invitation`, `onboarding`, `identityProvider`, or `manual`. A membership that an identity provider connection's SCIM removed stays `revoked` with `closedByConnectionId`, so no other connection brings the person back.
- `RoleAssignment` references a role and a principal within an organisation. The principal is `{type, id}`, with type `user` or `team`. A team's members receive its assignments, never Owner, while their own membership is effectively active. `source` records how the assignment was created: `manual`, `invitation`, or `migration`. Its own `isActive` and `expiresAt` are independent of membership status, but a membership that is not effectively active disables all of that member's assignments.
- `OrganisationInvitation` stores the invited email and a list of assignments (role, scope, optional time window and expiry) to create with the membership on acceptance. Only a hash of the invitation token is stored; the token itself is returned once, when the invitation is created. Its states are `pending`, `accepted`, `expired`, and `revoked`. In an organisation in `rbac` mode, invitations are sent from the **Members** tab, with organisation roles and teams, or by an identity provider connection's SCIM.
- `Team` belongs to one organisation and is either managed in Hub (`source: manual`) or synced (`source: identityProvider`, with the connection's name and the provider's group ID). Members are separate `TeamMember` documents, one per team and user. A synced team's members change only through its identity provider.
- `IdentityProviderConnection` belongs to one organisation: its OpenID Connect settings, claim mapping, whether new people join on sign-in, how SCIM provisions people, and a hashed SCIM token. The client secret is write-only. Accounts are linked to a connection by the provider's subject.
- `User.organisationId` and `User.projectId` store selection state, not a membership or grant. There is no separate project-membership model: project restrictions are represented in assignment scope.
- `Role.kind` is `system` or `legacy` for roles defined by the platform, which carry a stable `key` and are read-only, and `custom` for roles the organisation defines. `Role.origin` records the legacy tier or legacy role a migrated role came from; it is provenance only and grants nothing.

Use the declared field types when integrating with MongoDB. Core organisation, project, membership, and assignment identifiers use BSON ObjectIDs. Operational models such as `Site`, `Group`, `Device`, and `Media` store `organisationId` as a hex string and `projectId` as an optional BSON ObjectID. JSON uses hex strings for ObjectIDs. Do not convert every ownership field to one BSON type or assume that legacy fields all share the same spelling.

### Role levels and permissions

Permissions come from a versioned catalog in the shared models, such as `devices.read`, `live.stream`, or `members.invite`. Every permission has a level, and a role holds permissions of its own `assignableAt` level only:

| Level | Examples | Effective |
| --- | --- | --- |
| `organisation` | `organisation.update`, `members.invite`, `roles.update`, `billing.manage`, `projects.manageAccess` | Through an organisation-level assignment. Grants nothing inside projects. |
| `project` | `devices.read`, `live.stream`, `ptz.control`, `media.export`, `project.manageAccess` | Inside the project and resources the assignment covers. |

Some capabilities are graded: a higher permission implies the lower ones, for example `live.stream` implies `live.preview`, and `ptz.presets` implies `ptz.control`, which implies `ptz.panTilt` and `ptz.zoom`. A role stores the permissions it was given; implied ones are derived.

For the full permission catalog, what each built-in role can and cannot do, and which permissions only owners can grant, see [Roles and permissions]({{< ref "/docs/hub/roles" >}}#the-new-permission-model).

Every role states explicitly what it grants in `grants`:

| `grants` | Meaning |
| --- | --- |
| `selected` | Exactly the permissions listed in `permissions`. An empty list grants nothing. |
| `all` | Every permission, including ones added to the catalog later. Only the Owner role uses it, and it lists no permissions. |

A role without `grants` is invalid, so an empty permission list never means "everything".

Organisation permissions that affect the whole organisation, such as billing, storage, the role catalog, removing members, or updating organisation settings, are **tenant-wide**. A role holding any tenant-wide permission can only be assigned to cover all projects.

The platform defines two families of read-only roles, copied into every organisation under a stable key:

- **System roles** such as Owner, Organisation manager, Billing admin, Project admin, Editor, and Viewer. Owner is the one role that spans every project: it has `grants: all`, so it holds every permission, including ones added to the catalog later. It is assigned to users only, always covers all projects, and has no time window or expiry.
- **Legacy roles** that reproduce the access of the existing guest, editor, and admin tiers exactly. They let existing accounts move to the new model without gaining or losing access, and can be replaced by system or custom roles afterwards.

### Assignment scope

`RoleAssignment.scope` is embedded and always states its level explicitly. Its `level` must match the role's `assignableAt`.

| Field | Level | Meaning |
| --- | --- | --- |
| `level` | both | `organisation` or `project`. Required. |
| `projects` | organisation | `all` or `selected`. Which projects the organisation permissions apply to, for example where a delegated manager may grant access. |
| `projectIds` | organisation | The covered projects when `projects` is `selected`; at least one. |
| `projectId` | project | The one project the assignment applies to. Required. |
| `resources` | project | `all` for every resource in the project, or `selected`. |
| `siteIds`, `groupIds`, `deviceIds` | project | The selected resources when `resources` is `selected`. |

Selected resources combine as a **union**: the assignment covers the devices in the selected sites, the devices in the selected groups, and the selected devices. Sites and groups resolve to their current devices, so a device added to a selected site later is covered.

A member who needs different roles in different places holds several assignments, which add up. For example, an Editor assignment on site A and a Viewer assignment on site B in the same project. There is at most one assignment per principal, role, and project; granting the same role on more resources widens that assignment's selection.

{{< callout type="warning" >}}
An empty field never means "everything". A scope without a `level`, or without the fields its level requires, fails validation. To add a member to a project before choosing resources, use `resources: selected` with no IDs: the member is in the project but has no resource access yet.
{{< /callout >}}

### Time windows

An assignment can carry a `timeWindow` that limits when it is in force, for example for a night-shift operator. The window belongs to the assignment, not the role.

- `timezone` is an IANA timezone set by whoever grants the assignment. It is never taken from the member's profile.
- `ranges` lists daily intervals: the days they apply to and a start and end in minutes after local midnight. The start is inclusive and the end exclusive; an overnight shift is two ranges.
- The window compares local wall-clock time, so daylight-saving changes do not shift it. A window that cannot be evaluated, for example because of an unknown timezone, keeps the assignment out of force.

## Runtime architecture

The workspace context passes through the UI, authenticated session, Hub API, and storage layer. Background processing uses the source resource's context instead of an interactive user's mutable selection.

```mermaid
flowchart TB
    UI["Hub workspace selector"]
    SWITCH["Hub API<br/>Validate organisation and project"]
    SESSION["Save selection and issue scoped token"]
    REQUEST["Authenticated request<br/>Session organisation and project"]
    AUTH["Route permissions and legacy resource allow-lists"]
    SCOPE["Organisation ownership AND project filter"]
    DB[("MongoDB resources")]
    SOURCE["Stored device or recording ownership"]
    PIPE["Media pipeline and workflow processing<br/>Preserve source organisation and project"]
    UI --> SWITCH --> SESSION --> REQUEST
    REQUEST --> AUTH --> SCOPE --> DB
    SOURCE --> PIPE --> DB
```

### Interactive requests

1. The selector submits an organisation/project pair to `PATCH /workspace/current`. The API verifies organisation access and that the selected project belongs to that organisation and is active.
2. The pair is saved together on the user record and a refreshed JWT pins it to the switching session. Updating one session's selection does not repoint another existing session's token.
3. Request handling uses the authenticated context, not arbitrary client-supplied ownership fields. The access-token path also revalidates its stored binding.
4. The interactive project resolver uses the selected project, or the deterministic default if none is selected. Resource readers apply both ownership axes; interactive creation uses the resolved workspace.

`PATCH /organisations/current` selects an organisation and resets the project to its default. `PATCH /projects/current` updates the stored project selection but is not the token-refreshing workspace-switch operation used by the UI.

### Background processing

Pipeline intake resolves the stored device's organisation and project and propagates them with the event. Workflow runs persist that scope and carry it to workers in their user-context projection. Derived recordings, detections, markers, and other results must retain the source ownership pair.

The distinction is important: an interactive user can switch to Project B while a recording from Project A is still being processed. That switch must not cause the result to be stored in Project B.

## Authorization and rollout

Each organisation has an authorization **mode**, stored on the organisation and read by every service that decides access, so they all switch at the same moment:

| Mode | Who decides access |
| --- | --- |
| `legacy` | The existing account roles, page permissions, and site/group/camera allow-lists. Role assignments are not consulted. A missing mode means `legacy`. |
| `shadow` | Legacy still decides. Hub also computes the RBAC decision and records mismatches, to prove that both agree before cutover. |
| `rbac` | Stored role assignments decide, for members and for teams. A missing membership or assignment fails closed. Hub writes the matching legacy fields back, so services that still read them, and a rollback to `legacy`, keep working. |

Existing organisations move to `rbac` one by one, after their users are migrated and shadow mode shows no wider grants. With `RBAC_ORGANISATIONS_ENABLED=true` on hub-api (chart value `kerberoshub.api.rbacOrganisations.enabled`), every **new** organisation starts in `rbac` mode, as does the organisation created during onboarding. The **Members**, **Teams**, **Roles**, project **Access**, and **Identity provider** tabs are available only in organisations in `rbac` mode.

In an organisation in `legacy` mode:

| Layer | Behavior |
| --- | --- |
| Organisation selection | Resolves accessible organisations using ownership, current context, and active, unexpired memberships. |
| Project selection | Validates the project against the selected organisation and its active state; supports the logical default even before its document exists. It does not evaluate role assignment scopes. |
| Role and resource permissions | Existing built-in/custom account roles, page/feature permissions, and endpoint-specific site/group/camera allow-lists remain in use. |
| Organisation/project administration | Organisation updates, project creation/updates, and project credential operations use owner/admin role gates in addition to the applicable organisation/project checks. |
| Canonical role assignments | Shared model is present, but the assignment-based request resolver and user-facing assignment-management API are not wired into these flows. |

Project **data isolation** is implemented through ownership filters and session scope. This is not the same as **per-member project entitlement** through scoped assignments. Do not rely on inserting a canonical assignment to grant or restrict a user's current API access.

The assignment design separates **what** a member may do (the role) from **where** (the scope). It can represent a security-operator role in Project A and a viewer role in Project B as separate assignments for the same user and organisation. A future live assignment resolver must retain that role/scope association and require valid membership; flattening permissions and project IDs separately would incorrectly combine grants.

Sites and groups organize operational resources, not people. They must remain within the appropriate organisation/project boundary. There is no separate project membership collection: a member is in a project when they hold an assignment there.

Assignments name a principal, which is a member or a **team**. A team's assignments apply to all its members, and add up with their own. Teams are managed in Hub or synced from an identity provider: the identity provider decides who belongs to a synced team, and assignments in Hub decide what the team can do. See [Identity providers and SCIM]({{< ref "/docs/hub/identity-providers" >}}#synced-teams).

For the account and custom-role controls of `legacy` organisations, see [Roles]({{< ref "/docs/hub/roles" >}}). Their **Users** tab continues to lead to that account-management flow.

## Ownership and isolation

Organisation ownership and project scope are separate filters. A project filter narrows an already tenant-scoped query; it never replaces the organisation boundary. Personal profile, sign-in credentials, preferences, and selection state remain attached to the user.

For project-owned resources, reads combine the resolved organisation, project, and applicable permissions. Writes preserve the same ownership pair. A recording and its derived workflow results must follow the source resource's ownership, not whichever workspace a user has selected since the recording was created.

### The default project

Every organisation has a deterministic default project:

```text
defaultProjectId(organisationId) = organisationId
initial name = "Project 1"
reserved slug = "project-1"
```

The default project is a real project identity, not a wildcard meaning "all projects". Its document can be materialized lazily with that ID. Its display name can change; its reserved slug and identity are not an invitation to create a second default. Other projects have their own IDs.

### Legacy compatibility without a required migration

Historical project-scoped resources may not contain canonical ownership fields. A valid stable legacy owner/tenant ID supplies both missing axes:

```text
legacy ownerId = X
resolved organisationId = X
resolved projectId = X
```

This is a runtime interpretation, not a requirement to rewrite the document first:

1. Preserve an existing non-empty canonical organisation.
2. Preserve an existing non-empty project assignment.
3. Resolve missing organisation ownership from the collection's stable legacy owner/tenant field.
4. Resolve a missing project to that organisation's deterministic default.

The default project's compatibility reads include unstamped project records. A different project's reads require an explicit matching project ID, so historical resources do not appear in every project.

Legacy field names and BSON types vary by collection. Creator, actor, recipient, and payer fields are provenance, not alternate ownership once a higher-precedence canonical or tenant field exists. Changing a user's current workspace must not move their historical resources.

Backfills are optional normalization for eventual removal of compatibility paths. They are **not a prerequisite for visibility, isolation, authorization, or correct processing**. If an unmigrated resource disappears from its valid owner's default project, investigate the runtime ownership resolver rather than treating a backfill as the fix.

## Creating an organisation

When organisation creation is enabled, open the workspace menu below the Hub logo and select **Create organisation**. A deployment can reserve creating organisations to itself (`organisations.create: deployment` in the Helm chart, `ORGANISATION_CREATE` on hub-api): then only the admin API creates them, and Hub hides registration and **Create organisation**. The API requires authentication; frontend flags control whether the action is shown, not whether an API request is authorized. The creator becomes the owner and receives an active membership.

The form is divided into three tabs:

- **General** contains the organisation name, domain, and description. The name is required and must contain between 2 and 120 characters.
- **Company** contains the legal name, trading name, industry, and website.
- **Contact & location** contains a company email address and phone number, together with the billing street, city, region, postal code, and country.

All fields except the organisation name are optional. After creation, the frontend selects the new organisation, stores the refreshed session token, and reloads the application.

The optional organisation domain is metadata stored on the organisation. It does not configure the subdomain-based login feature described in [Domains]({{< ref "/docs/hub/domains" >}}), and plays no part in sign-in.

Owners can also set the organisation's **sign-in name** on the **General** tab. It uses lowercase letters, digits and single hyphens, and must be unique. People sign in through the organisation's identity provider at `/sso/<sign-in name>`, so a connection cannot be enabled without it. It can be changed but not removed.

## Switching organisations and projects

The sidebar shows the current workspace. When organisation and project switching are enabled:

1. Open the workspace menu.
2. Select an organisation to browse its available projects. This is a draft selection; browsing alone does not change the active session.
3. Select a project to switch the organisation/project pair.
4. Hub validates the selection, saves it, returns a refreshed token, and reloads the application to discard the previous workspace's cached view.

The frontend uses the workspace-selection endpoint even for a project switch inside the same organisation. This refreshes the session's scope rather than only changing a database preference. When the project switcher is disabled, selecting an organisation uses the organisation-selection endpoint and its default project.

Switching does not create memberships, grant permissions, or transfer resources. Only organisations and projects allowed by the backend should be selectable.

### Creating and managing projects

When project creation is enabled, create a project in the currently active organisation through the workspace menu. Provide its name, slug, and optional description. After creation, Hub selects the new project. Browsing a different organisation in the menu is not sufficient to create a project there; switch to it first.

Project settings include the current project's general details and integration credentials. The project model holds its public/private keys, legacy key pair, encryption key, and PIN-code state. These belong to the project, not to an individual member's profile. Ordinary project JSON responses omit the secret fields; dedicated credential operations control their retrieval and generation.

Deleting a project through the API deactivates it rather than deleting its resources. The default project cannot be deleted.

## Members and access

Ownership, membership, and roles answer different access questions:

- **Ownership** is the Owner role. Creating an organisation makes the creator its primary owner. Several members can be owners, and an organisation always keeps at least one; only owners can grant or revoke Owner, and never to themselves.
- **Membership** allows a non-owner to select an organisation. Only active memberships that have not expired are included in the organisation switcher, and membership alone grants no capabilities.
- **Roles and permissions** come from role assignments, to the member and to their teams, in an organisation in `rbac` mode. In a `legacy` organisation they still come from the existing account role and resource allow-lists.

The organisation model supports pending, active, suspended, and revoked memberships, as well as an optional expiry date.

In an organisation in `rbac` mode, access is managed in **Organisation settings**:

- **Members** lists the members and what each one holds. **Invite member** sends an invitation, which can carry organisation roles and teams. Organisation roles are changed here, and **Remove** ends a membership. Removing a member deletes their own assignments and their memberships of teams managed in Hub, and keeps their account. Nobody removes themselves, only an owner removes an owner, and the primary owner and the last owner stay.
- **Teams** groups members. A team holds organisation roles and project roles, and every member of the team receives them. A team is managed in Hub, where you add and remove its members, or synced from an identity provider group.
- **Roles** lists the system and legacy roles that come with Hub and the organisation's custom roles.
- Each project's **Access** tab gives members and teams a role in that project, with a selection of resources. Project access is not part of an invitation: give it on the project's **Access** tab once the person has joined, or straight away through a team that holds it.
- **Identity provider** (owners only) connects the organisation's own identity provider. People can then join on their first sign-in, synced teams follow the provider's groups, and SCIM can provision and offboard people. See [Identity providers and SCIM]({{< ref "/docs/hub/identity-providers" >}}).

In a `legacy` organisation, account and sub-account administration on the **Users** tab remains the way to manage user access.

For permission details, see [Roles]({{< ref "/docs/hub/roles" >}}).

## Organisation settings

Organisation records can hold shared company details, billing information, regional defaults, contacts, and access-policy settings. These values belong to the organisation and therefore remain the same regardless of which member is viewing it.

The **Workspace** settings page at `/workspace` exposes the organisation's general details (including its sign-in name), company information, billing address, contacts, regional defaults, and subscription, alongside the current project's settings. An organisation in `rbac` mode also has the **Members**, **Teams**, **Roles**, and **Identity provider** tabs, and each project an **Access** tab, as described in [Members and access](#members-and-access). A `legacy` organisation has a **Users** tab instead. The navigation entry is feature-gated and shown to eligible users; the API independently checks access.

The **Users** tab of a `legacy` organisation links to the existing account-management screen; it is not an invitation or role-assignment editor. The presence of policy fields such as `forceMFA` or `allowedDomains` in the shared model does not by itself establish a complete UI or enforcement flow for those policies.

User profile settings remain personal and follow the user when they switch organisations.

## Domains and organisations

A login domain and an organisation solve different multi-tenancy problems:

- A **login domain** provides a sign-in and username namespace through the Hub hostname. It allows the same visible username to exist in different domains.
- An **organisation** owns resources and provides the context in which members work after signing in.

A domain does not automatically combine its users into one organisation. Existing domain-prefixed users keep their login namespace when organisations are introduced. Likewise, setting the domain field on an organisation does not create DNS records or enable domain-based login.

An organisation's **sign-in name** takes over the job of a login domain for single sign-on. On multi-tenant deployments, the subdomain `<sign-in name>.<base domain>` and the sign-in page's **Domain** field then do two things: for passwords they still name the account's login namespace, and for single sign-on they name the organisation whose identity providers the page offers. Usernames and their stored domains are never changed.

To give organisations their legacy domain as sign-in name, run the cli action `organisations-domain-slugs` once per deployment. It is a dry run by default. It copies a domain only when exactly one organisation uses it, the domain is a valid sign-in name, and the organisation has none yet; it reports every other case for an operator.

For login-domain configuration, see [Domains]({{< ref "/docs/hub/domains" >}}).

## Configuration and rollout

Organisation and project controls are available in the Helm chart, but remain opt-in. The umbrella values are empty by default and the individual switcher, creation, and settings flags default to `"false"`. For example:

```yaml
kerberoshub:
  frontend:
    features:
      organisations:
        enabled: ""
        switcherEnabled: "true"
        creationEnabled: "true"
        settingsEnabled: "true"
      projects:
        enabled: ""
        switcherEnabled: "true"
        creationEnabled: "true"
        settingsEnabled: "true"
```

An explicit organisation umbrella overrides both feature families; when it is empty, the project group and individual flags apply. Creation needs the corresponding switching UI. See [Feature flags]({{< ref "/docs/hub/feature-flags" >}}#organisations-and-projects) for the complete hierarchy and environment-variable mappings.

These flags control the interface. They neither grant backend permissions nor select the database ownership contract.

## Migrating existing accounts

Keep identity materialization separate from resource normalization. Bootstrap or lazy creation can materialize the deterministic organisation/default-project records and preserve legacy owner/sub-user relationships. It must not combine unrelated owner accounts, overwrite valid selections, or invent new ownership for historical resources.

The shared tenancy helpers distinguish three storage contracts:

| Mode | Meaning |
| --- | --- |
| `compatibility` | Canonical-first organisation ownership with legacy fallback; missing project scope belongs only to the default project. This is the default when the mode is unset. |
| `canonical` | Exact canonical organisation and project fields. Use only after validating complete canonical coverage for the relevant data. |
| `legacy` | Legacy owner-field reads without the project boundary; not a multi-project isolation contract. |

These storage modes are separate from the RBAC rollout. Enabling a workspace control does not migrate data or activate canonical role assignments. Backfills can prepare for canonical-only storage later, but ordinary compatibility-mode operation must already work without them.

Existing login domains are preserved. They remain sign-in namespaces and are not copied into the organisation domain field.

## Troubleshooting

### The current organisation is visible but cannot be selected

Check the effective organisation/project flag hierarchy. A disabled umbrella overrides enabled child controls. See [Feature flags]({{< ref "/docs/hub/feature-flags" >}}#organisations-and-projects).

### The create action is missing

Enable creation and switching for the corresponding feature family. For projects, also confirm that the organisation being browsed is the active organisation and that the caller is permitted to create projects.

### The Members, Teams, or Identity provider tab is missing

These tabs exist only in organisations in `rbac` mode. A `legacy` organisation manages its users on the **Users** tab. Within an `rbac` organisation, each tab also needs the matching permission; **Identity provider** is for owners only.

### "Sign in again" when switching organisation

The session was started through an organisation's identity provider, so it stays in that organisation. Sign in to the other organisation with its own method: a password, a passkey, or its own identity provider.

### Hub shows "No organisation"

Check identity resolution and organisation/membership availability. An owner should resolve to an organisation they own; a member needs an active, unexpired relationship. Investigate errors in lazy identity materialization rather than assuming that every installation requires a manual resource migration.

### The organisation list is unavailable

The list request failed rather than returning an empty list. Check that the versioned Hub API organisation routes are deployed and reachable, and inspect the Hub API logs for the request error.

### Switching fails or returns to the previous organisation

Confirm organisation access, membership status/expiry where applicable, project activity, and project authorization. A workspace switch must return a refreshed token and the frontend must use it. Updating only the user's stored project preference is not equivalent to switching a session.

### Resources are missing after switching

First confirm both workspace IDs and the caller's permissions. Historical unstamped resources belong in the stable owner's default project, not a newly created project. Check canonical ownership precedence, legacy field spelling/BSON type, and the default-project compatibility filter. Membership and switching do not move resources. A missing historical backfill is not an acceptable prerequisite for reading a valid legacy resource.