---
title: 'Connect Microsoft Entra ID to Hub'
description: 'Let your people sign in to Hub with their Microsoft work account, fill Hub teams from Entra ID groups, and provision and offboard people with SCIM.'
date: '2026-12-16'
author:
  name: 'Kilian Boute'
  url: 'https://github.com/kilianboute'
  avatar: 'https://github.com/kilianboute.png?size=72'
images: ['social.png']
weight: 10
toc: true
product: 'Hub'
level: 'Intermediate'
duration: '40 min'
tags: ['SSO', 'SCIM', 'Entra ID']
header: 'images/tutorial-idp-entra-id.svg'
---

{{< tutorial-byline >}}

{{< tutorial-header alt="The words Microsoft Entra ID and Hub side by side on a black background, with a key between them." >}}

Connect your organisation in Hub to **Microsoft Entra ID** (formerly Azure Active Directory). Your people then sign in with their work account, and Entra ID decides who is in which Hub team.

{{< tutorial-meta time="~40 min" level="Intermediate" stack="Hub / Microsoft Entra ID / OpenID Connect / SCIM" prerequisites="An owner account in Hub and the Application Administrator role in Entra ID" >}}

{{< tutorial-panel tone="brand" icon="check-circle" title="What you'll do" >}}
- Register an application in Entra ID for sign-in.
- Connect it in Hub and test it without changing anything.
- Give an Entra ID group access through a synced team.
- Optionally, let Entra ID provision and offboard people with SCIM.
{{< /tutorial-panel >}}

Parts 1 to 3 set up sign-in and teams. Part 4, SCIM, is optional and can wait. [Identity providers and SCIM](/docs/hub/identity-providers) explains how everything works.

## Before you start

You need:

- To be an **owner** of the organisation in Hub, and to see **Organisation settings > Identity provider**. If the tab is missing, see [Before you start](/docs/hub/identity-providers#before-you-start) in the docs.
- An Entra ID account with at least the **Application Administrator** role.
- One test person in Entra ID who has an email address, and a security group with that person in it.
- For SCIM with groups: a **Microsoft Entra ID P1 or P2** licence. Without one you can assign people to the SCIM application, but not groups.

You will create **two applications** in Entra ID: one for sign-in, and one for SCIM. Microsoft does not offer automatic provisioning on an application made through **App registrations**, and advises a second one for it. The two still describe the same people, because Hub recognises a person by their object ID, which is the same in every application of your tenant.

## Part 1: Register the sign-in application

### 1. Copy the redirect URI from Hub

1. In Hub, open **Organisation settings > Identity provider**.
2. If there is no **Sign-in link** yet, enter a sign-in name, such as `contoso`, and press Enter.
3. Select **Connect a provider** and copy the **Redirect URI**. Keep this form open.

### 2. Register the application

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com) and go to **Entra ID > App registrations > New registration**.
2. Enter a name, such as `Hub`.
3. For the supported account types, choose the option for **your organisation's directory only** (single tenant).
4. Under **Redirect URI**, choose **Web** and paste the redirect URI from Hub.
5. Select **Register**.
6. On the **Overview** page, note the **Application (client) ID** and the **Directory (tenant) ID**.

### 3. Create a client secret

1. Open **Certificates & secrets** and select **New client secret**.
2. Enter a description, choose when it expires, and add it.
3. Copy the **Value** now. Entra ID does not show it again. Do not copy the **Secret ID**; it does not work.

Put the expiry date in your calendar. When the secret expires, nobody can sign in through this connection until you enter a new one in Hub.

### 4. Add groups to the token

1. Open **Token configuration** and select **Add groups claim**.
2. Choose **Security groups**.
3. Leave the format on the default, **Group ID**, and save.

If some people are in more than 200 groups, choose **Groups assigned to the application** instead, and assign the groups you use in Hub to this application. Above 200 groups Entra ID leaves the groups out of the token, and Hub then leaves the person's teams as they are.

## Part 2: Connect it in Hub

### 5. Fill in the connection

Go back to the form in Hub and enter:

| Field | Value |
| --- | --- |
| **Name** | What your people see on the button, such as `Contoso`. You cannot change it later. |
| **Issuer URL** | `https://login.microsoftonline.com/<Directory (tenant) ID>/v2.0` |
| **Client ID** | The **Application (client) ID** |
| **Client secret** | The secret's **Value** |
| **Scopes** | Leave `openid email profile` |
| **Claims** | Leave empty. For an Entra ID issuer, Hub uses `oid`, the person's object ID, as the subject claim. |
| **Let new people join on sign-in** | On, if anyone in your tenant may join. Off, if you invite people or will set up SCIM. |
| **Enabled** | Off for now |

Use your own tenant ID in the issuer, not `common` or `organizations`.

Select **Check connection**. Every step should show ✓. Then select **Save**.

### 6. Test the sign-in

1. On the new connection, select **More > Test sign-in**.
2. Sign in as your test person in the window that opens. The first time, Microsoft may ask you or an administrator to allow the application.
3. Go back to Hub and read the result. Nobody has been signed in to Hub, and nothing has changed.

Check these values under **What the provider sent**:

- **Subject (oid)** is the person's object ID in Entra ID.
- **Email** is their work address.
- **Groups** lists IDs such as `0d1f7c1e-…`, not names.

If the email address is missing, the person has no email address in Entra ID. Add one, or, if their user principal name is also their working email address, set the **Email claim** in Hub to `preferred_username`.

### 7. Turn it on

1. Select **More > Enable**.
2. Copy the **Sign-in link** and open it in a private window.
3. Select **Continue with &lt;name&gt;** and sign in as your test person.

The first time, Hub asks the person to confirm their email address, unless they came through an invitation. Someone without a Hub account gets one only if **Let new people join on sign-in** is on or SCIM has sent them.

By default, everyone in your tenant can reach this application. Hub still decides who joins. To limit it in Entra ID as well, open the application under **Enterprise apps**, set **Assignment required?** to **Yes** under **Properties**, and assign the people who may sign in.

## Part 3: Give a group access

A person who joins has no access yet. Give it through a synced team:

1. In Entra ID, open the group and copy its **Object ID**.
2. In Hub, open **Organisation settings > Teams** and select **New team**.
3. Choose **Synced from an identity provider** and your connection, and paste the object ID in **Group id**.
4. Select **Create team**, then give the team its roles.
5. Sign in again as the test person. They are now in the team.

Repeat this for each group that needs access. Renaming a group in Entra ID is safe, because its object ID stays the same.

## Part 4: Provision people with SCIM (optional)

With SCIM, Entra ID tells Hub when people are added, change group or leave, also when they do not sign in.

### 8. Get the endpoint and token from Hub

1. On the connection in Hub, select **Set up SCIM**.
2. Choose what happens **When SCIM adds someone**. Keep **On demand**. Leave **Email them an invitation** on to have Hub email each person, or turn it off and share the sign-in link yourself. See [When SCIM adds someone](/docs/hub/identity-providers#when-scim-adds-someone).
3. Select **Set up SCIM**, then copy the **SCIM endpoint** and the **SCIM token**. Hub shows the token only once.

### 9. Create the provisioning application

1. In the Entra admin center, go to **Entra ID > Enterprise apps > New application > Create your own application**.
2. Name it, for example `Hub provisioning`, and choose **Integrate any other application you don't find in the gallery**. Create it.
3. Open **Provisioning** and select **New configuration**.
4. Enter the **SCIM endpoint** as the **Tenant URL**, and the **SCIM token** as the **Secret token**.
5. Select **Test Connection**. When it succeeds, select **Create**.

### 10. Change the externalId mapping

{{< callout type="warning" >}}
**Do not skip this step.** By default Entra ID sends each person's `mailNickname` as `externalId`. Hub recognises people by their object ID, so with the default it cannot match anyone and refuses new people at sign-in.
{{< /callout >}}

1. In the provisioning application, open **Attribute mapping** and select the mapping for **users**.
2. Edit the row whose target is `externalId`.
3. Change its source attribute from `mailNickname` to **`objectId`** and save.
4. Open the mapping for **groups** and check that `externalId` comes from `objectId`. This is the default.

### 11. Try one person

1. Open **Users and groups** and assign your test person.
2. Open **Provision on demand**, choose the test person and provision them.
3. In Hub, open **Provisioning** on the connection. The person is listed under **People**.
4. Run **More > Test sign-in** again as that person. The step **SCIM recognises the person** should show ✓.

If that step fails, compare the `externalId` it shows with the person's object ID, and go back to step 10. Fix this before you assign anyone else: the `externalId` cannot change once a person has joined.

### 12. Turn provisioning on

1. Under **Users and groups**, assign the groups that should have access.
2. Open **Overview** and select **Start provisioning**.

Entra ID sends changes about every 40 minutes; the first run takes longer. It does not read **nested groups**: assign each group directly.

Once SCIM knows a person, the groups it sends decide their teams, and Hub ignores the groups in the sign-in token. Assign every group that has a synced team, or its members leave the team. Your test person may be out of their team between steps 11 and 12 for this reason.

In Hub, **Provisioning > Groups** lists the groups as they arrive. Select **Create a synced team** next to a group that has none.

## What happens when someone leaves

| In Entra ID | In Hub, after the next cycle |
| --- | --- |
| You disable or delete the person, or remove their assignment | Their membership is suspended and their access ends. |
| You enable or assign them again | The suspension is lifted. |
| Entra ID permanently deletes them, 30 days after deletion | They are removed from the organisation. |

To end someone's access immediately, do not wait for the next cycle: remove them under **Organisation settings > Members** in Hub as well. Entra ID cannot deactivate the organisation's primary owner or last owner; its log then shows a `409` error.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| **Check connection** says the issuer does not match | Use the v2.0 issuer with your tenant ID, as in step 5. |
| Microsoft shows an error that the redirect URI does not match | Under **Authentication** in the app registration, add the redirect URI from Hub as a **Web** platform, exactly as shown. |
| **Client secret rejected** | You pasted the Secret ID, or the secret expired. Create a new one and save its **Value** in Hub. |
| Groups show a warning about too many groups | Use **Groups assigned to the application** (step 4), or set up SCIM. |
| **SCIM does not recognise sign-ins** | The `externalId` mapping is not `objectId`. See step 10. |
| The **Provisioning** page offers no automatic provisioning | You opened the application from part 1. Use the one from step 9. |

More in [Troubleshooting](/docs/hub/identity-providers#troubleshooting) in the docs.
