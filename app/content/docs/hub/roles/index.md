---
title: "Roles and permissions"
description: "What each Hub role can and cannot do, and the permission model behind organisation and project roles."
lead: "What each Hub role can and cannot do, and the permission model behind organisation and project roles."
date: 2020-10-06T08:49:31+00:00
lastmod: 2026-12-14T00:00:00+00:00
draft: false
images: []
menu:
  hub:
    parent: "hub"
weight: 304
toc: true
podcast: hub-roles
---

Every Hub user has a role. The role decides **what** a user can do: watch live video, edit sites, manage members, and so on. Which cameras the user sees is decided separately, by the sites, groups and cameras assigned to them. A user with a broad role still only sees the cameras they are given.

This page has three parts:

1. [The roles you use today](#roles-today): Owner, Admin, Editor, Guest and custom roles.
2. [The new permission model](#the-new-permission-model): named permissions such as `members.read` or `live.stream`, bundled into organisation and project roles.
3. [Access tokens](#access-tokens): what a token can do, and why it never does more than the person who created it.

Existing users keep exactly the access they have today when Hub moves to the new model. See [Moving to the new model](#moving-to-the-new-model).

## Roles today

The user who creates a Hub account is its **Owner**. An owner can create additional users, give each of them a role (`admin`, `editor` or `guest`), and decide which sites, groups and cameras each of them can access.

![Add a user](add-user.png)

### What each role can do

✓ means the role can do it. Everything happens within the cameras assigned to the user.

#### Cameras and live video

| Action | Guest | Editor | Admin | Owner |
| --- | :-: | :-: | :-: | :-: |
| See cameras and watch live video | ✓ | ✓ | ✓ | ✓ |
| Trigger camera inputs and outputs (IO) | ✓ | ✓ | ✓ | ✓ |
| Control PTZ cameras and use presets | | ✓ | ✓ | ✓ |
| Change the camera's configuration | | ✓ | ✓ | ✓ |
| Edit a camera's settings in Hub | | | ✓ | ✓ |
| Delete cameras, set per-camera limits, change the recording mode, read camera logs | | | | ✓ |
| See [Factories](/docs/factory/) and the Agents they run *(planned)* | | | ✓ | ✓ |
| Manage Factories from Hub: rename, remove, global settings, add and remove Agents *(planned)* | | | | ✓ |

A camera that runs in a Factory is configured through that Factory. Changing its configuration needs the same right as for any other camera.

#### Sites, groups, floor plans and videowalls

| Action | Guest | Editor | Admin | Owner |
| --- | :-: | :-: | :-: | :-: |
| See sites, groups, floor plans and IO | ✓ | ✓ | ✓ | ✓ |
| Create, edit and delete floor plans | | ✓ | ✓ | ✓ |
| Create sites and groups | | | ✓ | ✓ |
| Edit sites | | | ✓ | ✓ |
| Edit and delete groups, delete sites | | | own | ✓ |
| Delete IO | | | ✓ | ✓ |
| See videowalls assigned to them | ✓ | ✓ | ✓ | ✓ |
| Create videowalls, edit and delete their own | | ✓ | ✓ | ✓ |
| See, edit and delete every videowall, assign users to walls | | | ✓ | ✓ |

*own*: only the ones the admin created.

#### Recordings, cases and alerts

| Action | Guest | Editor | Admin | Owner |
| --- | :-: | :-: | :-: | :-: |
| Watch, download, redact and share recordings | ✓ | ✓ | ✓ | ✓ |
| Use analytics and markers | ✓ | ✓ | ✓ | ✓ |
| Use the Watchlist (notifications) | ✓ | ✓ | ✓ | ✓ |
| Create, update, share and export cases, run workflows on them | ✓ | ✓ | ✓ | ✓ |
| Change who is on a case, delete cases | | | ✓ | ✓ |
| See every private case, hand a case over to another reporter | | | | ✓ |
| Create and edit alerts | | | ✓ | ✓ |
| Delete alerts | | | own | ✓ |
| Manage labels | | | ✓ | ✓ |
| Create and edit workflows | | | | ✓ |
| Manage channels and notification settings | | | | ✓ |

A few rules apply to every role:

- **Private cases** are visible only to their reporter and assignees, and to owners. New cases are private by default. The reporter can always change the case's members. See [Who can see and change a case](/docs/hub/cases#who-can-see-and-change-a-case).
- **Private alerts** are visible only to the user who created them.
- **What you create is yours.** Creators keep editing and deleting their own videowalls and alerts.

#### Organisation and settings

| Action | Guest | Editor | Admin | Owner |
| --- | :-: | :-: | :-: | :-: |
| Edit organisation and project settings, project credentials | | | ✓ | ✓ |
| Invite, edit and remove users, decide which cameras they access | | | ✓ | ✓ |
| Create and edit custom roles | | | ✓ | ✓ |
| Delete custom roles | | | | ✓ |
| Create and delete projects | | | ✓ | ✓ |
| Manage users who are owners, grant the Owner role | | | | ✓ |
| Billing, subscription and storage (Vault) | | | | ✓ |
| See the member list, with each user's role and camera access | | | ✓ | ✓ |
| Pick people by name, for example when sharing a case or a videowall | ✓ | ✓ | ✓ | ✓ |
| Audit log | | | ✓ | ✓ |
| [Access tokens](#access-tokens), device system tags | | | | ✓ |

### Custom roles

The built-in roles cannot be changed. For finer control, create a **custom role**. A custom role starts from one of the built-in tiers (guest, editor or admin) and then:

- **hides pages**: a page that is not in the role's page list is not shown, and the actions that only that page offers are not available either;
- **limits features**: for PTZ, live view, remote configuration and downloading recordings, you choose a level such as *no live view*, *preview only* or *zoom only*.

![Add a custom role](add-custom-role.png)

![Modify page access](page-access.png)

Owners can also set **per-camera limits**. A camera's limits apply on top of the user's role: a user who may control PTZ cannot move a camera that only allows presets.

## The new permission model

Hub is moving from the fixed tiers above to **permissions** that are bundled into **roles** and granted with **role assignments**. This is part of the move to [organisations and projects](/docs/hub/organisations).

- A **permission** is one thing a user can do, named `<area>.<action>`: `members.read`, `live.stream`, `cases.delete`.
- A **role** is a named set of permissions. Hub ships ready-made roles; organisations can define their own.
- A **role assignment** gives a role to a member **somewhere**: the whole organisation, or one project, optionally limited to selected sites, groups and cameras, and optionally to a time window such as a night shift.

The role says *what*, the assignment says *where*. A member can hold several assignments, for example Editor on one site and Viewer on another; they add up.

### Organisation and project permissions

Every permission belongs to one of two levels, and a role only holds permissions of its own level:

| Level | Covers | Examples |
| --- | --- | --- |
| Organisation | Running the organisation: members, roles, projects, billing | `members.invite`, `roles.update`, `billing.manage` |
| Project | Working with cameras and footage inside a project | `devices.read`, `live.stream`, `media.export`, `cases.create` |

Organisation roles grant nothing inside a project. An Organisation manager can add people to a project without seeing that project's cameras.

### Built-in roles

| Role | Level | Can | Cannot |
| --- | --- | --- | --- |
| **Owner** | Organisation, all projects | Everything, in every project, including permissions added later. | — |
| **Organisation manager** | Organisation | Manage members, roles and organisation settings; give people access in every project. | See project cameras or recordings; billing, storage, audit log. |
| **Billing admin** | Organisation | View and manage the subscription and invoices. | Anything else. |
| **Project admin** | Project | Everything in the project: device configuration, recording mode, Factories, workflows, channels, project settings and who has access. | Organisation settings, billing, other members' private cases. |
| **Editor** | Project | Watch and control cameras (PTZ, IO), work with recordings and cases, export and share, create and update sites, groups, floor plans, videowalls, labels and alerts. | Delete (except what they created), configure devices, change project settings or access. |
| **Viewer** | Project | Watch live and recorded video and see everything in scope. | Change anything, move PTZ cameras, export or share. |

Viewer ⊂ Editor ⊂ Project admin: each project role includes everything of the one before it.

Several members can be Owner, and an organisation always keeps at least one. Only owners grant or revoke Owner, and never to themselves.

#### Owner-only permissions

Some permissions are so sensitive that **only owners can grant them**: billing, storage, deleting cameras, per-camera limits, recording mode, camera logs, device system tags, managing Factories, workflow authoring, channels, and seeing other members' private cases (`cases.oversee`). A role that contains one of them, such as Project admin or Billing admin, can only be created, changed or assigned by an owner. This way an Organisation manager can hand out at most what an Admin can do today.

### Permission catalog

Organisation permissions:

| Area | Permissions |
| --- | --- |
| Organisation | `organisation.read`, `organisation.update` |
| Members | `members.read`, `members.invite`, `members.update` (also suspend and resume members), `members.remove` |
| Roles | `roles.read`, `roles.create`, `roles.update`, `roles.delete` |
| Teams *(planned)* | `teams.read`, `teams.create`, `teams.update`, `teams.delete` |
| Projects | `projects.create`, `projects.delete`, `projects.manageAccess` |
| Billing † | `billing.read`, `billing.manage` |
| Storage † | `storage.read`, `storage.update` |
| Audit | `audit.read` |
| Devices † | `devices.manageSystemTags` |

Project permissions:

| Area | Permissions |
| --- | --- |
| Devices | `devices.read`, `devices.update`, `devices.configure`, `devices.delete` †, `devices.managePermissions` †, `devices.manageRecording` †, `devices.readLogs` † |
| Factories *(planned)* | `factories.read`, `factories.manage` † |
| Live video | `live.preview`, `live.stream` |
| PTZ | `ptz.zoom`, `ptz.panTilt`, `ptz.control`, `ptz.presets` |
| IO | `io.read`, `io.create`, `io.delete`, `io.trigger` |
| Sites, groups, floor plans | `sites.*`, `groups.*`, `floor-plans.*`: `read`, `create`, `update`, `delete` |
| Videowalls | `videowalls.read`, `videowalls.create`, `videowalls.update`, `videowalls.delete`, `videowalls.assign` |
| Recordings | `media.read`, `media.update`, `media.export`, `media.share`, `media.redact`, `media.delete`, `media.forward`, `days.read` |
| Markers and analytics | `markers.read`, `markers.write`, `analytics.read`, `detections.read`, `detections.create`, `detections.delete` |
| Cases | `cases.read`, `cases.create`, `cases.update`, `cases.share`, `cases.export`, `cases.runWorkflow`, `cases.delete`, `cases.manageMembership`, `cases.moderateComments`, `cases.oversee` † |
| Workflows | `workflows.read`, `workflows.create` †, `workflows.update` †, `workflows.delete` †, `workflow-runs.read`, `workflow-runs.create` |
| Alerts and notifications | `alerts.read`, `alerts.create`, `alerts.update`, `alerts.delete`, `alerts.managePrivacy`, `notifications.read`, `notifications.update` |
| Channels † | `channels.read`, `channels.create`, `channels.update`, `channels.delete` |
| Labels | `labels.read`, `labels.create`, `labels.update`, `labels.delete` |
| Project | `project.update`, `project.manageCredentials`, `project.manageAccess` |

† owner-only: only owners can grant a role that contains it.

Two more details:

- **Graded permissions.** Higher grades include lower ones: `live.stream` includes `live.preview`; `ptz.presets` includes `ptz.control`, which includes `ptz.zoom` and `ptz.panTilt`. These replace the numeric feature levels of custom roles.
- **Page permissions.** Permissions ending in `.page`, such as `cases.page` or `members.page`, decide which pages appear in the navigation. They replace the page list of custom roles. The Factories page is `factories.page`; Admin (legacy) gets it, with `factories.read`, wherever it sees the Cameras page.

## Moving to the new model

When your organisation moves to the new model, nobody gains or loses access:

- Owners get the **Owner** role.
- Admins, editors and guests get a **legacy role** (*Admin (legacy)*, *Editor (legacy)*, *Guest (legacy)*) that reproduces exactly what they can do today, as described in [What each role can do](#what-each-role-can-do).
- Custom roles become legacy roles with the same pages and feature levels, expressed as permissions.
- The sites, groups and cameras each user can access move to their role assignment.

You can then replace legacy roles with the built-in roles, or with your own, at your own pace. For the data model behind roles and assignments, see [Organisations and projects](/docs/hub/organisations#role-levels-and-permissions).

## Access tokens

People sign in; scripts and integrations, such as an [MCP client](/docs/hub/mcp), use an **access token**. A token carries a fixed list of **scopes**. Each scope is a project permission from the [permission catalog](#permission-catalog), such as `media.read` or `cases.create`.

### Creating and managing tokens

Only **owners** create, edit, rotate and revoke access tokens, in **Profile > Access tokens**. When you create a token you choose:

- **Permissions**: the scopes the token holds.
- **Expiry**: a quick choice or an exact date. After that date the token stops working.

A token is bound to the organisation and project it was created in. A token cannot be used to create, change or rotate tokens, even its own.

### What a token can do

A request made with a token passes two checks:

1. **The scope check.** Every API route names the permissions it needs. The token must hold at least one of them as a scope, or the request is refused. No route skips this check.
2. **The creator check.** A token **never does more than the person who created it**. Its scopes count only while its creator still has that permission, now, in the token's organisation and project. If the creator's role changes or they leave the organisation, their tokens lose that access at the same moment, without being reissued. Sites, groups and cameras work the same way: a token sees the cameras its creator can see.

A few routes only make sense for a person and refuse tokens altogether, such as your own profile and settings, switching or creating organisations, and managing tokens.

### Scopes you can grant

Hub offers these scopes for access tokens:

| Area | Scopes |
| --- | --- |
| Recordings | `media.read`, `media.update`, `media.export`, `media.share`, `media.redact`, `media.delete`, `days.read` |
| Markers | `markers.read`, `markers.write` |
| Cases | `cases.read`, `cases.create`, `cases.update`, `cases.share`, `cases.export`, `cases.runWorkflow`, `cases.delete` |
| Workflows | `workflows.read`, `workflows.create`, `workflows.update`, `workflows.delete`, `workflow-runs.read`, `workflow-runs.create`, `workflow-runs.update` |
| Channels | `channels.read`, `channels.create`, `channels.update`, `channels.delete` |
| Sites | `sites.read`, `sites.create`, `sites.update`, `sites.delete` |
| Groups | `groups.read`, `groups.create`, `groups.update`, `groups.delete` |

Other areas, such as cameras, members and settings, cannot be reached with an access token today. Give a token only the scopes the integration needs: a token that reads recordings needs `media.read` and nothing else.

### Sessions and service tokens

- **Signed-in sessions** are not limited by scopes. A person's role and assignments decide, as described above.
- **Service tokens** belong to an application account and are used by the admin API (the `application` scope). Like access tokens, they never do more than the account they belong to.

