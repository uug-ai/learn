---
title: "Cases"
description: "Archiving media through the creation of a case."
lead: "Archiving media through the creation of a case."
date: 2020-10-06T08:49:31+00:00
lastmod: 2026-12-14T00:00:00+00:00
draft: false
images: []
tags: [Cases]
menu:
  hub:
    parent: "hub"
weight: 305
toc: true
podcast: hub-cases
connects:
  - page: /docs/vault/providers
    why: Create the archive provider cases copy recordings to.
  - page: /docs/vault/accounts
    why: Set the archive retention on a dedicated Vault account.
---

By default, recordings are kept for a limited time. Within Hub you define a retention period per subscription and assign it to a user. The retention period can be 30, 60 or 90 days, or any custom value. It decides how many days of footage the user sees after signing in, and when the recording metadata is removed from the database.

Cases are how Hub keeps important recordings beyond that window. Every recording that enters a case is copied into the case's own folder on a dedicated archive provider in Vault. That provider has its own retention period, typically longer or with no expiry, for example 3 years or more. The copy happens in the background as soon as the recording enters the case, and the case shows how far it has got (see [Saving recordings to the case](#saving-recordings-to-the-case)).

> [!NOTE] Feature flags
> Case navigation requires `kerberoshub.frontend.features.case.enabled`. Creating a case from recordings also requires `FEATURE_MEDIA_CREATE_CASE_ENABLED` (on by default). Redacting from a case requires `videoEdits.enabled` and a configured redaction workflow. See [Feature flags](/docs/hub/feature-flags#video-editing-and-face-redaction).

## Introduction

The cases page is reachable from the main sidebar, under **Cases** (`/cases`). It lists the cases you can see, 10 at a time. More load when you scroll down or press **Load more**.

{{< figure src="hub-cases-list.png" alt="The cases overview lists the cases you can see." caption="The cases overview lists the cases you can see." class="stretch">}}

Each row shows:

- the **status** icon,
- the creation **date**,
- the **title**, with the notes below it,
- a **preview** thumbnail,
- a **warning** icon next to the title when something on the case needs attention. Its tooltip says what: *Some recordings couldn't be saved to the case*, *Export failed*, *Saving is taking longer than expected* or *Export not responding*.

Clicking a row (or pressing Enter) expands the case in place, so you can play its recordings, read and edit its details and add comments without leaving the page. Only one case is expanded at a time. Double-clicking a row opens the [case detail page](#case-detail-page).

{{< figure src="hub-cases-opened.png" alt="An expanded case shows the recording, details, and comments." caption="Open a case from the list to inspect the recording and follow up on it." class="stretch">}}

### Case statuses

Every case has one of three statuses, shown as an icon at the start of the
row in the overview:

- **Open**: the status of a new case. Use it for cases that still need
  follow-up.
- **Approved**: the case was checked and needs a follow-up (for example a
  real incident).
- **Rejected**: the case was checked and no follow-up is needed (for
  example a false alarm). The recordings stay in the case.

An open case shows **Approve case** and **Reject case**; an approved or
rejected case shows **Reopen case**. These buttons sit at the bottom right
of the expanded case and in the **Actions** menu of the case detail page.

### Filtering and searching the overview

A filter bar sits above the list and lets you narrow the cases down:

{{< figure src="hub-cases-filter.png" alt="The cases overview filter bar with search and the Sites, Devices, Assignees, Labels and Status filters." caption="The filter bar above the cases overview lets you search and narrow down by site, device, assignee, label or status." class="stretch">}}

- **Search**: filters on the case title as you type.
- **Sites / Devices**: only cases whose recordings come from the selected
  sites or devices.
- **Assignees**: only cases assigned to the selected users. The first
  entry, **My cases**, is you. When the deployment sets
  `caseFilterAssigneesDefault`, **My cases** is selected when the page opens.
- **Labels**: only cases with at least one of the selected labels.
  Clicking a label on an expanded case applies the same filter.
- **Status**: *All*, *Open*, *Approved* or *Rejected*. The default is *All*.

**Show filters** / **Hide filters** folds the filter bar away; on narrow
screens it starts folded. The **Refresh** button in the page header reloads
the list with the current filters.

Which cases appear in the list depends on your role and on the case's
visibility. See [Who can see and change a case](#who-can-see-and-change-a-case).

## Creating a case

Cases are always created from recordings. The fastest way is to start from
the **Recordings** page (`/media`) and create the case from the recording
you want to keep.

1. Open **Recordings** in the sidebar.
2. Click a recording to open its **side panel** on the right.
3. In the panel header, open the **Actions** menu (top right).
4. Choose **New case** to open the *New case* window.

{{< figure src="hub-media-new-case.png" alt="The New case window opened from the Actions menu of a recording's side panel." caption="The New case window, opened from the Actions menu of a recording." class="stretch">}}

The window has two tabs, **Details** and **Media** (with the number of
recordings), and the following fields:

**Details**

- **Case name** *(required)*: a short, descriptive title. It is shown in
  the cases overview and in any notification sent to assignees.
- **Notes** *(required)*: why the recordings are being kept (incident
  reference, observations, follow-up actions, …).

**Settings**

- **Retention date** *(optional)*: the date the case expires. When the
  deployment sets a default retention, the field starts filled with today
  plus that many days. When it sets a maximum retention, you cannot pick a
  later date. See [Retention](#retention) for what the date does today.
- **Notify assignees**: when enabled, the assignees you select below are
  notified when the case is created. Off by default.
- **Keep this case private**: **on by default**. A private case is only
  visible to its reporter (you) and its assignees, and to owners (see
  [Who can see and change a case](#who-can-see-and-change-a-case)). Turn it
  off to make the case visible to everyone in the project who can see
  cases.

**Labels**

- **Labels**: one or more labels to categorise the case (for example
  *intrusion*, *false alarm*, *insurance*). You can filter on them in the
  cases overview.

**Assignees**

- **Assignees** *(required)*: the users responsible for following up on the
  case. You are selected automatically; add or remove members as needed.

**Media**

The **Media** tab previews the recordings that will be attached to the case.
When the window is opened from a recording, that recording is selected. Use
**Remove from case** to drop individual recordings before creating the case.
On-demand recordings that the camera has not uploaded yet cannot be added;
the window says how many were left out.

Click **New case** in the bottom right to create it. If a required field is
missing, the window returns to **Details** and says so. **Cancel & Close**
asks for confirmation when you have changed something.

Once created, every recording of the case is queued to be saved to the
case (see [Saving recordings to the case](#saving-recordings-to-the-case))
and a first export is queued (see [Exporting a case](#exporting-a-case)).

The same window opens from several other places. There, its title and its
button read **Create case**:

- the **Recordings** page header, for a case from the active filters;
- the **View Context** overlay;
- the **Watchlist**.

The recording detail page (`/media/<id>`) and a camera's live view, while
playing a past recording, also offer **New case** and **Add to case** (or
**Assign to case**). Each of these is described below.

### Creating a case in bulk from the Recordings page

When the event covers a longer time window, or you want to keep every
recording from a camera on a given day, create the case from the
**Recordings** page filters.

1. Open **Recordings** in the sidebar.
2. Pick a **date** in the date picker.
3. Optionally narrow down by **device** or **site** in the filter bar.
4. Drag the **timeline** at the bottom to the time window you want to keep.
   The *from* and *to* selection is kept in the URL, for example
   `/media?date=2026-05-07&from=1262&to=2574&devices=camera2`. To keep
   several separate windows, hold **Shift** and drag on the timeline: each
   case range can be moved or resized, and they are kept in the URL too.
5. Open the **Actions** menu in the page header and choose **Create case**.

The window opens with every recording matching the active filters (or the
case ranges) attached on the **Media** tab.

{{< figure src="hub-media-create-case-bulk.png" alt="The Create case window opened from the Recordings page with a date, device and time range applied through the page filters." caption="The Create case window opened from the Recordings page. Every recording matching the active filters (date, device, time range) is attached to the new case in one go." class="stretch">}}

> **Note:** A case can be created with at most 999 recordings. Above that,
> the window shows *Cannot create a case with 1000 recordings or more.
> Refine your filters first.* and **Create case** stays disabled. Above 200
> recordings it warns that creating the case may take longer than usual.
> The limit is set by the hub-api `CASES_MAX_MEDIA_ON_CREATE` variable.

After creating the case, a banner on the Recordings page points to the
cases page to follow the export progress.

### Creating a case from the context overlay

Sometimes a single recording is not enough and you want the moments before
and after an event too. **View Context**, in the **Actions** menu of a
recording's side panel, opens the recordings around the selected one.

{{< figure src="hub-media-context.png" alt="The Context overlay shows recordings around the selected one on a timeline." caption="The Context overlay loads recordings before and after the selected one on a shared timeline." class="stretch">}}

In the overlay you can:

- Pan and zoom the **timeline** at the bottom to move through the
  surrounding recordings.
- Use the **filters** (sites, groups, devices, markers) to widen or narrow
  the set of recordings shown.
- Click **Create case** in the toolbar at the top right of the overlay to
  open the case window with the recordings currently in scope. It is
  disabled when no recordings are in scope.

This is the recommended way to create a case when the event spans several
recordings or you need context before and after it.

### Adding a recording to an existing case

Instead of creating a new case, you can add a recording to a case that
already exists. In the same **Actions** menu of a recording's side panel,
choose **Add to case**.

{{< figure src="hub-media-add-to-case.png" alt="The Add to case window lists the cases you can see so you can add a recording to one." caption="The Add to case window lists the cases you can see and lets you filter by site, device, assignee, label or status." class="stretch">}}

To find the right case, you can:

- **Search** by case title.
- Filter with the same filters as the cases overview (sites, devices,
  assignees, labels, status).

Click a case to select it, then press **Add to case**. The recording is
added to the case and saved to it like the case's other recordings. The
case's export is marked *out of date*; generate it again to include the new
recording.

### Creating a case from the Watchlist

The **Watchlist** is the inbox of notifications from your pipeline (motion,
intrusion, ANPR, …). Expanding a notification shows an **Add case** button
that opens the case window with the notification's recording. Once a case
was created for a notification, the button is no longer shown.

{{< figure src="hub-cases-create.png" alt="The Create case window opened from a Watchlist notification." caption="The Create case window opened from a Watchlist notification, with the recording the notification refers to." class="stretch">}}

## Working with an open case

Expanding a case in the overview splits it in two columns: the **media
column** on the left plays the case's recordings and shows its status, and
the **details column** on the right has four tabs: **Media**,
**Attachments**, **Details** and **Comments**.

### The player and the status box

The player has **Previous**, **Next** and **Autoplay next**. If a recording
cannot be played, the player says why: it was deleted before it could be
saved to the case, or it is still on the camera's storage and plays once the
camera has uploaded it.

Below the player, the status box shows:

- **Export status**: the export's progress, or whether the latest export is
  ready, out of date or failed, and why it failed. See
  [Exporting a case](#exporting-a-case).
- **Saved to case**: how many of the case's recordings are saved to it, and
  what is still saving or failed. See
  [Saving recordings to the case](#saving-recordings-to-the-case).
- **Workflow failures**, for example *Redaction failed on 2 recordings*,
  with a hint to run the workflow or the edit again, and a **Dismiss**
  button. Dismissing hides the line in your browser; a new failure shows
  again. See [Running a workflow on a case](#running-a-workflow-on-a-case).

### Media and attachments

- **Media** lists the case's recordings, 10 at a time; more load when you
  scroll to the bottom or press **Load more**. Selecting a row plays it.
  Each row shows the camera, date and time range, and badges when they
  apply: *Processing*, *Failed*, *Redacted*, a version badge (see
  [Versions and redaction](#versions-and-redaction)), a workflow failure
  such as *Redaction failed*, and a saving state such as *Saving to case*
  or *Couldn't be saved to the case*. The **…** menu of a row offers:
  - **Open media detail**: opens the recording's detail page.
  - **Retry saving this recording**: only for a recording that could not
    be saved.
  - **Download media**: for users allowed to download recordings.
  - **Redact**: opens the redaction editor on that recording.
  - **Select version**: picks the version used for playback, exports and
    shares.
- **Attachments** lists additional files (PDF reports, photos, witness
  statements, exported clips, …). Add files with **Upload files** or by
  dragging them onto the panel. Clicking an attachment previews it in the
  player. The **…** menu of a file offers **Download**, **Redact** (video
  files only), **Version** and **Delete**.

{{< figure src="hub-cases-attachments.png" alt="The Attachments tab of an open case with the drag-and-drop upload area and a list of attached files." caption="The Attachments tab lets you add supporting files to a case by dragging them in or with the upload button." class="stretch">}}

#### Selecting what goes into an export, a share or a workflow

Above the Media and Attachments lists, a toolbar has three modes, each with
a count of the selected items:

- **Export selection**: what goes into the next export.
- **Share case**: what new shares of this case include.
- **Run workflow**: what the next workflow run processes.

The checkbox on each row follows the active mode. **Select all** and
**Clear** select or clear every item of the case, not only the rows loaded
so far. Changing the export selection marks the export *out of date*.

> **Note:** Cases created before per-item selection existed ("legacy
> cases") show every checkbox checked and disabled: *Legacy case: this
> clip is always included*. Their exports and shares include everything,
> as before. No migration is needed.

### Details, labels, assignees and retention

The **Details** tab gathers the case metadata:

- **Reporter**: the user who created the case, or to whom it was handed
  over. The reporter can edit the **description** with the pencil next to
  their name.
- **Labels**: add or remove labels with the pencil next to the labels row.
  Clicking a label filters the cases overview on it.
- **Assignees**: the users responsible for following up. The pencil opens
  the picker, with **Notify new assignees** and **Save**. Only shown to users
  allowed to manage the case's members.
- **Visibility**: *Private* or *Public*. Click it to switch. Same
  permission as the assignees.
- **Retention**: *Expires &lt;date&gt;*, or *No expiry set* when the case has
  no expiry date.

### Comments

The **Comments** tab keeps a chronological log of the discussion around the
case. Users who may change the case can post a comment from the input at
the bottom of the tab.

### Actions

The bottom of the expanded case has:

- on the left, an **Actions** menu with the same case-wide entries as the
  [case detail page](#case-detail-page), except the status changes, and an
  **Open detail** button that opens the case detail page;
- on the right, the status buttons: **Approve case** and **Reject case**,
  or **Reopen case**.

Changing the status updates the icon in the cases overview.

## Who can see and change a case

A case is **public** or **private**. New cases are private unless you turn
off *Keep this case private* when creating them.

The **participants** of a case are its reporter and its assignees. A
private case is visible to its participants and to owners. A public case is
visible to everyone in the project who can see cases.

Owners see private cases in the normal case list, without a filter. Hub
records in the [audit log](/docs/hub/audit-events) each private case an
owner opens without taking part in it (`case.private_read`), and each list
page that shows an owner such cases (`case.private_listed`).

What else a user can do depends on their role. Hub has two role models;
see [Roles and permissions](/docs/hub/roles).

### Roles today (Owner, Admin, Editor, Guest)

| Action | Guest | Editor | Admin | Owner |
| --- | :-: | :-: | :-: | :-: |
| See public cases, and private cases they take part in | ✓ | ✓ | ✓ | ✓ |
| See every private case | | | | ✓ |
| Create, update, share and export cases, run workflows, comment | ✓ | ✓ | ✓ | ✓ |
| Change a case's visibility, assignees and *notify assignees* | reporter | reporter | ✓ | ✓ |
| Edit or delete other users' comments | | | ✓ | ✓ |
| Delete a case | | | ✓ | ✓ |
| Hand a case over to another reporter | | | | ✓ |

Admins delete only cases they can see. Private cases of others are not
among them.

### The new permission model (Owner, Project admin, Editor, Viewer)

| Action | Permission | Viewer | Editor | Project admin | Owner |
| --- | --- | :-: | :-: | :-: | :-: |
| See public cases | `cases.read` | ✓ | ✓ | ✓ | ✓ |
| Create cases | `cases.create` | | ✓ | ✓ | ✓ |
| Update a case, comment, add media and attachments, change status | `cases.update` | | ✓ | ✓ | ✓ |
| Share, export, run workflows | `cases.share`, `cases.export`, `cases.runWorkflow` | | ✓ | ✓ | ✓ |
| Change visibility and assignees | `cases.manageMembership` | reporter | reporter | ✓ | ✓ |
| Edit or delete other users' comments | `cases.moderateComments` | | | ✓ | ✓ |
| Delete a case | `cases.delete` | | | ✓ | ✓ |
| See every private case, hand a case over | `cases.oversee` | | | | ✓ |

Everyone sees the private cases they take part in. `cases.oversee` is an
owner-only permission: no other built-in role holds it, and only an owner
can grant it through a custom role.

### Handing a case over

When a reporter leaves or can no longer look after a case, an owner hands it
to someone else:

1. Open the case on its [case detail page](#case-detail-page).
2. In **Details**, click the **Hand over** icon (people) next to the
   reporter's name.
3. Pick the new reporter and confirm *Hand this case over to &lt;name&gt;?*
   with **Hand over**.

The new reporter takes over the case, private or not. The previous reporter
keeps access to a private case only if they are an assignee. Each hand-over
is recorded in the audit log as `case.handed_over`.

In organisations on the new permission model, cases also move when a member
goes:

- **Removing a member** (Organisation settings → **Members** → **Remove**):
  the dialog shows how many cases the member reports (and how many are
  private). **Hand their cases to** picks who takes them over; you, by
  default. Private cases go too, and the member is taken off every case they
  were assigned to.
- **Leaving the organisation**: the cases you report go to the
  organisation's primary owner, private ones included.

Each moved case is recorded in the audit log as `case.handed_over`. In
organisations on today's roles, deleting a user does not move their cases:
an owner hands them over one by one.

## Case detail page

Every case also has its own page at `/cases/<id>`. Open it with **Open
detail** on an expanded case, or by double-clicking a case in the overview.
It shows the same media, status box, details and comments in a full-page
layout that suits long investigations and sharing the URL with co-workers.

{{< figure src="hub-cases-detail.png" alt="The case detail page with the Actions menu open in the top right." caption="The case detail page. The Actions menu in the top right gathers every case-wide operation." class="stretch">}}

The page has:

- a **Media** block with the player and status box, and **Media** and
  **Attachments** tabs. A recording that could not be saved has a
  **Retry** button on its row;
- a **Details** block, with the [hand-over](#handing-a-case-over) control
  for owners;
- an **Activity** block with the comments.

The **Actions** menu in the top right of the page header holds:

- **Reopen case**, or **Approve case** and **Reject case**.
- **Open sequence**: only when the case was created from a sequence.
- **Redact video**: redacts what the player shows (see
  [Versions and redaction](#versions-and-redaction)).
- **Generate export**: opens the export selection (see
  [Exporting a case](#exporting-a-case)). It reads *Generating export… N%*
  while an export runs and *Export stuck — Retry* when the export stopped
  responding.
- **Download export**, or one entry per file and **Download all** when the
  export is split. Only for users allowed to download recordings.
- **Share case**: see [Sharing a case](#sharing-a-case).
- **Run workflow**: see [Running a workflow on a case](#running-a-workflow-on-a-case).
- **Delete case**: for users allowed to delete cases (see
  [Who can see and change a case](#who-can-see-and-change-a-case)). Asks for
  confirmation.

## Saving recordings to the case

Every recording that enters a case (when the case is created, when you add
a recording, and when a redacted version finishes) is copied into the case's
folder on the archive provider. Attachments are uploaded there directly.
From then on, the case no longer depends on the recordings' own retention.

The copy runs in the background, in the export worker:

- A copy that fails is retried automatically, with growing pauses, up to
  10 times.
- A recording still on the camera's storage is requested from the camera,
  and saved once the camera has uploaded it. After 24 hours without it, it
  is reported as not saved.
- A recording that was deleted before it could be copied cannot be
  recovered.

The status box shows the result as **Saved to case** with a *saved / total*
badge, followed by what is left:

| Message | Meaning | Action |
| --- | --- | --- |
| *Saving N recordings…* | Copies are in progress. | Wait. |
| *Saving is taking longer than expected* | Copies have been pending for more than 15 minutes, for example because recordings are still on the camera's storage. | Wait, or check the archive storage. |
| *N recordings couldn't be saved* | Copies failed after all retries. | **Retry** |
| *N recordings aren't saved to this case* | Recordings were added before saving to the case existed. | **Save to case** |
| *N recordings were deleted before they could be saved* | The recordings are gone. | None. |

Each recording in the Media list shows its own state, such as *Saving to
case*, *Waiting for the camera to upload*, *Not saved yet, retrying* or
*Couldn't be saved to the case*. Saved recordings have no badge. Admins
also see *Archive storage refused the upload* when the archive credentials
or provider are wrong. **Retry** and **Save to case** need permission to
update the case.

## Versions and redaction

A recording or video attachment can have several versions: the original and
one per edit, such as *Redaction v1* or *Trim v1*. When a recording has more
than one, its row shows a version badge and the **…** menu offers **Select
version**.

The selected version is what plays, what is downloaded, and what exports
and shares include. Without a selection, the newest finished edit is used.
Choosing the original keeps it selected.

To redact from a case, use **Redact** in the **…** menu of a recording or a
video attachment, or **Redact video** in the **Actions** menu. Every video
attachment can be redacted, even if nothing was detected in it: draw the
regions to redact and generate the video. Generating needs a redaction
workflow. Without one, Hub says *No redaction workflow is configured*.

## Running a workflow on a case

**Run workflow** in the **Actions** menu opens a window to run a workflow
over the case's media:

1. Pick a **Workflow**. Only enabled workflows that run on cases are listed.
2. Select the recordings and video attachments to process. The window starts
   from the *Run workflow* selection in the toolbar. Edited versions cannot
   be selected.
3. Click **Run workflow**.

Hub shows the progress in a notification and tells you when the results are
ready. If a run takes long, refresh the case later. When a redaction or edit
fails, the case keeps showing it in the status box and on the recording
until you dismiss it or run it again.

## Exporting a case

An **export** is a downloadable bundle of a case's recordings and
attachments. Large exports are split into several `.zip` files, 2 GiB each
by default. Every file opens on its own, with a playlist and a player. Exports
are built by the **hub-pipeline-export** worker and stored in the case's
folder on the archive provider.

### How an export is built

Generating an export does not build the bundle right away. Hub queues a job
on the message broker. The export worker picks it up, saves any recordings
not yet saved to the case, collects the selected recordings and attachments,
packages them into one or more `.zip` files, and uploads them to Vault. Hub
shows each step and the progress on the case.

{{< rete caption="How a case export is generated and delivered." alt="Architecture of the case export flow: Hub Frontend to Hub API to RabbitMQ to hub-pipeline-export, with MongoDB for task state and Vault for source media, the case folder and the resulting .zip files." height="560" >}}
{
  "groups": [],
  "nodes": [
    { "id": "browser",  "kind": "default",         "x":   0, "y":  60, "w": 220, "h": 130,
      "header": "USER",     "title": "Hub Frontend",  "subtitle": "Operator browser" },
    { "id": "hubapi",   "kind": "hub",             "x": 320, "y":  60, "w": 240, "h": 130,
      "header": "API",      "title": "Hub API",       "subtitle": "REST + job dispatch" },
    { "id": "rabbit",   "kind": "amqp",            "x": 660, "y":  60, "w": 240, "h": 130,
      "header": "AMQP",     "title": "RabbitMQ",      "subtitle": "Export and archive queues" },
    { "id": "exporter", "kind": "pipeline-export", "x": 1000, "y":  60, "w": 260, "h": 130,
      "header": "PIPELINE", "title": "Export worker", "subtitle": "hub-pipeline-export" },

    { "id": "mongo",    "kind": "storage",         "x": 460, "y": 380, "w": 240, "h": 130,
      "header": "DB",       "title": "MongoDB",       "subtitle": "task + case rows" },
    { "id": "vault",    "kind": "vault",           "x": 1000, "y": 380, "w": 260, "h": 130,
      "header": "STORE",    "title": "Vault",         "subtitle": "Recordings, case folder, .zip files" }
  ],
  "connections": [
    { "from": "browser",  "to": "hubapi",   "fromSide": "right",  "toSide": "left", "label": "1. Generate" },
    { "from": "hubapi",   "to": "rabbit",   "fromSide": "right",  "toSide": "left", "label": "2. Enqueue" },
    { "from": "rabbit",   "to": "exporter", "fromSide": "right",  "toSide": "left", "label": "3. Consume" },

    { "from": "hubapi",   "to": "mongo",    "fromSide": "bottom", "toSide": "top",  "label": "Update status",   "kind": "dashed" },
    { "from": "exporter", "to": "mongo",    "fromSide": "bottom", "toSide": "top",  "label": "Read / write task", "kind": "dashed" },
    { "from": "exporter", "to": "vault",    "fromSide": "bottom", "toSide": "top",  "label": "Copy to case + upload .zip" }
  ]
}
{{< /rete >}}

The top row is the request path: the browser asks `hub-api` for an export,
and `hub-api` queues it on RabbitMQ for the export worker. The same worker
also takes the archive queue, which saves recordings to the case as they
enter it. The bottom row is the data plane. `hub-api` keeps the case and its
status in MongoDB. The worker reads the export selection that was frozen
when the export was requested, copies the media into the case folder in
Vault, and uploads the `.zip` files. Then it records them on the case, and
the UI offers the download.

### Choosing what goes into the export

**Generate export** opens the **Export selection** window. It has
**Media** and **Attachments** tabs with *n / m* counts, and **Select all ·
Clear**. It starts from the *Export selection* in the toolbar. The window
loads every recording of the case before you can confirm. Click **Generate
export** to queue the export.

Exports follow the selected [version](#versions-and-redaction) of each
recording, so you can export a redacted version instead of the original.

A new case is exported automatically when it is created. Adding recordings
later does not start a new export: the export is then marked *out of date*.

### Export status

While an export runs, the status box shows a step counter and the current
step (*Waiting to start*, *Collecting recordings*, *Saving recordings to the
case*, *Preparing the download*). It also shows *Generating export…* with the
percentage, and a progress bar.

| Status | Meaning |
| --- | --- |
| *Generating export…* | The export is running. |
| *Export not responding* | The worker has not reported progress for 2 minutes. The **Actions** menu offers *Export stuck — Retry*, which asks for confirmation and restarts it. |
| *Export failed* | The last export failed. The reason and what to do are shown below it. |
| *Export out of date* | The case or its selection changed since the last export. The cases overview shows this too. |
| *Export ready* | The export matches the current selection. *Export ready, N missing* means some recordings were unavailable and left out. |

**Generate export** is disabled while an export runs and while it is ready.
Recordings still on the camera's storage are added by a later export once
they arrive; the status box counts them as *waiting for the camera's
storage*.

When an export fails, Hub says why and what to do:

| Message | What to do |
| --- | --- |
| *The recordings couldn't be fetched from storage. Contact your administrator.* | Fix the storage first; generating again only helps then. |
| *The export couldn't be stored. Contact your administrator.* | Same. |
| *The recordings couldn't be downloaded.* / *The attachments couldn't be downloaded.* / *The export couldn't be uploaded.* | Generate the export again. |
| *There was nothing to export.* | **Check the selection**. |
| *Something went wrong while building the export.* | Generate the export again; if it fails again, report it. |

Admins also see the technical error code.

### Downloading the export

Once an export is ready, the **Actions** menu offers **Download export**.
For an export split into several files, the menu lists each file (*Part 1 of
3 · size · number of files*) and **Download all**. **Download all** opens a
window that downloads the files one after another and shows how many are
done. Downloading needs permission to download recordings.

Each new export writes new files. The previous export stays downloadable
while the new one is generated, and its files are removed 24 hours after
they are replaced.

## Sharing a case

**Share case**, in the **Actions** menu of an expanded case and of the case
detail page, lets you invite people outside Hub to review the case through a
time-limited link. This is typically for people without a Hub account, such
as law-enforcement officers or insurance agents.

{{< figure src="hub-cases-share.png" alt="The Share case window with an email input, expiry selector and the list of active shares." caption="The Share case window lets you invite external reviewers to a case through a time-limited link, and remove active shares." class="stretch">}}

The window has three tabs: **Details**, **Media** and **Attachments**. To
create a share:

1. On **Details**, enter the **email address** of the person you want to
   invite.
2. Pick an **expiry**: *1 hour*, *1 day* (the default) or *1 week*.
3. On **Media** and **Attachments**, choose exactly which recordings and
   files the recipient sees. The selection starts from the *Share case*
   selection in the toolbar. For each recording you can also pick the
   **version**, for example a redacted one instead of the original.
4. Click **Send invite**. It is enabled once the email is valid and every
   recording of the case has loaded. Hub emails a link (`/share/<token>`) to
   the recipient.

Each share keeps its own copy of the selection, so later changes to the
case do not change links already sent.

The recipient opens the link and clicks **Send verification code**. Hub
emails a 6-character code, valid for 5 minutes, and entering it opens the
case for 24 hours. The recipient can request a new code; after 5 wrong codes
they must.

**Active shares** on the **Details** tab lists every share: the recipient,
the expiry date and what it includes (for example *3 clips · all
attachments*). The trash icon removes a share after you confirm. The link
and code then no longer open the case.

The recipient sees the case title, the selected recordings in a player with
a playlist, the notes, labels and visibility, the selected attachments with
a download link each, and the comments (read only). The names of the case's
reporter and assignees are not shown.

> **Note:** A shared link only opens the case itself. It gives no access to
> the rest of your Hub account, and it needs both the link and a
> verification code sent in a separate email.

Sharing needs permission to share cases. A share can be removed by the user
who created it, the case's reporter, and users allowed to manage the case's
members.

## Retention

A case can carry an expiry date, shown in **Details** as *Expires &lt;date&gt;*.
It is set when the case is created: the date picked in the case window, or
otherwise today plus `kerberoshub.api.defaultTaskRetentionDays`. With the
default of `0`, cases get no expiry date (*No expiry set*).
`kerberoshub.api.casesMaxRetentionDays` caps the date; `0` means no cap.

> **Note:** The expiry date shown on a case does not remove it yet. Cases
> are removed by hub-cleanup, `kerberoshub.cleanup.defaultTaskRetentionDays`
> days after they were created (never, with the default `0`). Keep this
> value equal to `kerberoshub.api.defaultTaskRetentionDays`. Removing a case
> removes it from Hub. The files in the case folder on the archive provider
> follow the retention of the Vault archive account.

## Configuration

To use cases, configure an archive storage provider in Vault and point Hub
and the export worker to it.

### Create archive storage provider in Vault

Cases need an additional [storage provider](/docs/vault/providers) in Vault
for the case folders.

{{< figure src="add-storage-provider.png" alt="Create a new storage provider for archiving in Vault." caption="Create a new storage provider for archiving in Vault." class="stretch">}}

The retention period is set per Vault account, so create a dedicated
[Vault account](/docs/vault/accounts) for the archive and assign the
archive provider to it. Everything saved to a case inherits the retention of
this account.

{{< figure src="add-account.png" alt="Define a retention period in a new Vault account." caption="Define a retention period in a new Vault account." class="stretch">}}

### Define archive provider and account in Hub

Tell Hub which provider and account to use for archiving. In the Hub chart's
[`values.yaml`](https://github.com/kerberos-io/helm-charts/blob/main/charts/hub/values.yaml),
set the `archive` block under `kerberosvault`. Hub and the export worker
both use it.

```yaml
kerberosvault:
  uri: "https://api.vault.yourdomain.com"
  provider: "a-provider"
  accesskey: "xxx"
  secretkey: "xxx"
  # Everything saved to a case is copied to this provider, with the
  # credentials of the archive Vault account and therefore its retention.
  archive:
    provider: "an-archive-provider"
    accesskey: "xxx"
    secretkey: "xxx"
```

When the archive settings are empty, nothing is saved to cases and the case
shows no *Saved to case* line.

### Export worker and saving to the case

Saving recordings to the case needs export worker `v1.2.36` or later. Its
settings are under `kerberospipeline.export.archive`:

```yaml
kerberospipeline:
  export:
    tag: "v1.2.36" # or later
    archive:
      # enabled: true      # unset means on; set to false only in an emergency
      queue: "hub-archive-queue"
      concurrency: 4       # recordings each worker copies at once
      sweepInterval: "2m"  # how often pending recordings are sent again
      sweepBatch: 100
      resendAfter: "10m"
      forwardWait: "24h"   # how long to wait for a camera to upload a recording
      verifyOnStart: true  # test the archive at start-up; pause saving if it fails
```

At start-up the worker writes a small test file to the archive. If that
fails, or Vault stores it on another provider, the worker pauses saving to
cases until a later test passes. Exports keep running.

hub-api also stops queueing recordings when `ARCHIVE_ENABLED` is `false`.
The chart does not set it for hub-api yet; add it to `kerberoshub.extraEnv`
if you switch saving off. With saving off, an export still saves the
recordings it exports to the case.

Large exports are split into files of at most `EXPORT_MAX_ZIP_BYTES`
(2 GiB by default; `0` means a single file). Set it in
`kerberospipeline.export.extraEnv`.
