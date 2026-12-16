---
title: 'Connect Okta to Hub'
description: 'Let your people sign in to Hub through Okta, fill Hub teams from Okta groups, and provision and offboard people with SCIM.'
date: '2026-12-16'
author:
  name: 'Kilian Boute'
  url: 'https://github.com/kilianboute'
  avatar: 'https://github.com/kilianboute.png?size=72'
images: ['social.png']
weight: 11
toc: true
product: 'Hub'
level: 'Intermediate'
duration: '40 min'
tags: ['SSO', 'SCIM', 'Okta']
header: 'images/tutorial-idp-okta.svg'
---

{{< tutorial-byline >}}

{{< tutorial-header alt="The words Okta and Hub side by side on a black background, with a key between them." >}}

Connect your organisation in Hub to **Okta**. Your people then sign in through Okta, and your Okta groups decide who is in which Hub team.

{{< tutorial-meta time="~40 min" level="Intermediate" stack="Hub / Okta / OpenID Connect / SCIM" prerequisites="An owner account in Hub and an Okta administrator account" >}}

{{< tutorial-panel tone="brand" icon="check-circle" title="What you'll do" >}}
- Create an Okta application for sign-in.
- Connect it in Hub and test it without changing anything.
- Give an Okta group access through a synced team.
- Optionally, let Okta provision and offboard people with SCIM.
{{< /tutorial-panel >}}

Parts 1 to 3 set up sign-in and teams. Part 4, SCIM, is optional and can wait. [Identity providers and SCIM](/docs/hub/identity-providers) explains how everything works.

## Before you start

You need:

- To be an **owner** of the organisation in Hub, and to see **Organisation settings > Identity provider**. If the tab is missing, see [Before you start](/docs/hub/identity-providers#before-you-start) in the docs.
- An Okta administrator account that can create applications.
- Your Okta address **without** `-admin`, such as `https://contoso.okta.com`.
- One active test person in Okta, in a group you will use for access to Hub.
- For SCIM: an Okta subscription that includes provisioning.

You will create **two applications** in Okta: one for sign-in, and one for SCIM. Okta does not support SCIM on OpenID Connect applications made in its Classic experience, which this tutorial uses. Okta uses the same user ID in both, so Hub knows they describe the same person.

## Part 1: Create the sign-in application

### 1. Copy the redirect URI from Hub

1. In Hub, open **Organisation settings > Identity provider**.
2. If there is no **Sign-in link** yet, enter a sign-in name, such as `contoso`, and press Enter.
3. Select **Connect a provider** and copy the **Redirect URI**. Keep this form open.

### 2. Create the application

1. In the Okta Admin Console, go to **Applications and Resources > Applications** and select **Create App Integration**. If Okta asks, choose **Classic experience**.
2. Choose **OIDC - OpenID Connect**, then **Web Application**, then **Next**.
3. Enter a name, such as `Hub`.
4. Under **Grant type**, keep **Authorization Code** only.
5. Under **Sign-in redirect URIs**, replace what is there with the redirect URI from Hub.
6. Under **Assignments**, limit access to the groups that may use Hub, and save.
7. On the **General** tab, under **Client Credentials**, copy the **Client ID** and the **client secret**.

### 3. Add groups to the token

1. Open the application's **Sign On** tab and select **Edit** in the **OpenID Connect ID Token** section.
2. Leave the groups claim type on **Filter**.
3. Enter `groups` as the claim name, choose **Matches regex**, and enter a pattern that matches the groups you use in Hub. For example, `Hub.*` matches every group whose name starts with `Hub`. To send every group, enter `.*`.
4. Save.

Okta refuses a sign-in when more than 100 groups match, so use a narrow pattern if people are in many groups.

New Okta applications ask for two factors by default. To change that, edit **User authentication** on the same **Sign On** tab.

## Part 2: Connect it in Hub

### 4. Fill in the connection

Go back to the form in Hub and enter:

| Field | Value |
| --- | --- |
| **Name** | What your people see on the button, such as `Okta`. You cannot change it later. |
| **Issuer URL** | Your Okta address, such as `https://contoso.okta.com`, without `-admin` and without a slash at the end |
| **Client ID** | The **Client ID** |
| **Client secret** | The **client secret** |
| **Scopes** | `openid email profile groups` |
| **Claims** | Leave empty |
| **Let new people join on sign-in** | On, if everyone assigned to the application may join. Off, if you invite people or will set up SCIM. |
| **Enabled** | Off for now |

Do not forget **`groups`** in the scopes. It is not there by default, and without it Okta sends no groups.

Select **Check connection**. Every step should show ✓. Then select **Save**.

### 5. Test the sign-in

1. On the new connection, select **More > Test sign-in**.
2. Sign in as your test person in the window that opens. If you are signed in to Okta as an administrator, run the test from a private window so that Okta asks who you are.
3. Go back to Hub and read the result. Nobody has been signed in to Hub, and nothing has changed.

Check these values under **What the provider sent**:

- **Subject (sub)** is the Okta user ID. It starts with `00u`.
- **Email** is the person's address, marked **verified**.
- **Groups** lists the names of the person's groups.

### 6. Turn it on

1. Select **More > Enable**.
2. Copy the **Sign-in link** and open it in a private window.
3. Select **Continue with &lt;name&gt;** and sign in as your test person.

The first time, Hub asks the person to confirm their email address, unless they came through an invitation. Someone without a Hub account gets one only if **Let new people join on sign-in** is on or SCIM has sent them.

## Part 3: Give a group access

A person who joins has no access yet. Give it through a synced team:

1. In Hub, open **Organisation settings > Teams** and select **New team**.
2. Choose **Synced from an identity provider** and your connection.
3. In **Group id**, enter the group's **name**, exactly as Okta shows it, with the same capitals and spaces. Okta sends group names, not IDs.
4. Select **Create team**, then give the team its roles.
5. Sign in again as the test person. They are now in the team.

{{< callout type="warning" >}}
**Do not rename these groups in Okta.** Hub knows them only by name, so after a rename the team is empty and its members lose the access it gave them. Giving the group its old name back restores them. See [Which group ID to use](/docs/hub/identity-providers#which-group-id-to-use) for a safe way to rename.
{{< /callout >}}

## Part 4: Provision people with SCIM (optional)

With SCIM, Okta tells Hub when people are added, change group or leave, also when they do not sign in.

### 7. Get the endpoint and token from Hub

1. On the connection in Hub, select **Set up SCIM**.
2. Choose what happens **When SCIM adds someone**. Keep **On demand**. Leave **Email them an invitation** on to have Hub email each person, or turn it off and share the sign-in link yourself. See [When SCIM adds someone](/docs/hub/identity-providers#when-scim-adds-someone).
3. Select **Set up SCIM**, then copy the **SCIM endpoint** and the **SCIM token**. Hub shows the token only once.

### 8. Add the SCIM application

1. In Okta, go to **Applications and Resources > Applications > Browse App Catalog**.
2. Search for `SCIM 2.0 Test App` and choose **SCIM 2.0 Test App (OAuth Bearer Token)**. Despite its name, it is a general connector to any SCIM 2.0 service.
3. Select **Add Integration**, name it, for example `Hub provisioning`, and select **Next**.
4. Leave the sign-on settings as they are and select **Done**. People keep signing in through the first application.

You may want to hide this second application from your people's Okta dashboard, because they cannot sign in with it.

### 9. Connect it to Hub

1. Open the application's **Provisioning** tab and select **Configure API Integration**.
2. Tick **Enable API Integration**.
3. Enter the **SCIM endpoint** as the base URL, and the **SCIM token** as the token, without `Bearer` in front.
4. Select **Test API Credentials**. When it succeeds, save.
5. Under **To App**, select **Edit**, enable **Create Users**, **Update User Attributes** and **Deactivate Users**, and save.

You do not need to change any mapping. Okta sends its own user ID as `externalId`, which is also the subject at sign-in.

### 10. Try one person

1. On the **Assignments** tab, assign your test person to this application.
2. In Hub, open **Provisioning** on the connection. The person appears under **People**, usually within a minute.
3. Run **More > Test sign-in** again as that person. The step **SCIM recognises the person** should show ✓.

The person must be assigned to **both** applications: this one sends them to Hub, and the first one lets them sign in.

### 11. Send everyone, and their groups

Okta handles people and groups separately:

| In Okta | What it sends |
| --- | --- |
| **Assignments** | The people in the group, not the group itself |
| **Push Groups** | The group, with its name and who is in it |

1. On **Assignments**, assign the group that holds everyone who may use Hub.
2. On **Push Groups**, select **Push Groups > Find groups by name** and choose a group you use for a team.
3. Keep **Push group memberships immediately** ticked and save. Its **Push Status** becomes **Active**.
4. Repeat steps 2 and 3 for each group with a team.

Use **different groups** for the two: Okta does not support the same group for assignment and for Group Push. For example, assign `Hub users`, and push `Hub operators` and `Hub managers`. Everyone in a pushed group must also be assigned.

In Hub, **Provisioning > Groups** lists the groups as they arrive. Select **Create a synced team** next to a group that has none, and enter the group's name as the **Group id**.

Once SCIM knows a person, the pushed groups decide their teams, and Hub ignores the groups in the sign-in token. Push every group that has a synced team, or its members leave the team. Your test person may be out of their team until their group is pushed.

## What happens when someone leaves

| In Okta | In Hub |
| --- | --- |
| You deactivate the person, or remove them from the SCIM application | Their membership is suspended and their access ends. |
| You assign or activate them again | The suspension is lifted. |
| You remove them from a pushed group | They leave that team, and stay a member. |

Okta never deletes people through SCIM, so a person who left stays listed as suspended. To remove them completely, remove them under **Organisation settings > Members** in Hub. Okta cannot deactivate the organisation's primary owner or last owner; it then shows a `409` error.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| **Check connection** says the issuer does not match | Use the address without `-admin`, and without a slash at the end. |
| Okta shows a `400` error page | You may still be signed in to Okta as someone else. Try a private window. Then check that the redirect URI in Okta matches Hub exactly. |
| The test says the provider refused the sign-in | Assign the person to the sign-in application. |
| Groups show "The token has no groups" | Add `groups` to the scopes in Hub, and check the groups filter from step 3. |
| A group is missing from **Push Groups**, or was not sent | You may have assigned it under **Assignments** instead. Use a separate group for Group Push. |
| A change in group membership does not arrive | Under **Push Groups**, open the group's status and choose **Push now**. |
| A team is suddenly empty | Its Okta group was renamed. Give it its old name back. |

More in [Troubleshooting](/docs/hub/identity-providers#troubleshooting) in the docs.
