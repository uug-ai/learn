---
title: 'Connect Keycloak to Hub'
description: 'Let your people sign in to Hub through your own Keycloak, and fill Hub teams from Keycloak groups.'
date: '2026-12-16'
author:
  name: 'Kilian Boute'
  url: 'https://github.com/kilianboute'
  avatar: 'https://github.com/kilianboute.png?size=72'
images: ['social.png']
weight: 13
toc: true
product: 'Hub'
level: 'Intermediate'
duration: '25 min'
tags: ['SSO', 'Keycloak', 'Self-hosted']
header: 'images/tutorial-idp-keycloak.svg'
---

{{< tutorial-byline >}}

{{< tutorial-header alt="The words Keycloak and Hub side by side on a black background, with a key between them." >}}

Connect your organisation in Hub to **Keycloak**, the open-source identity provider you host yourself. Your people then sign in through Keycloak, and your Keycloak groups decide who is in which Hub team.

{{< tutorial-meta time="~25 min" level="Intermediate" stack="Hub / Keycloak / OpenID Connect" prerequisites="An owner account in Hub and administrator access to a Keycloak realm" >}}

{{< tutorial-panel tone="brand" icon="check-circle" title="What you'll do" >}}
- Create a Keycloak client for Hub.
- Add people's groups to the sign-in token.
- Connect it in Hub and test it without changing anything.
- Give a Keycloak group access through a synced team.
{{< /tutorial-panel >}}

This tutorial covers sign-in and teams. Keycloak does have a SCIM API, but it is for systems that push people **into** Keycloak. Keycloak does not push people to other applications, so there is no SCIM step here. See [When someone leaves](#when-someone-leaves) for what that means.

## Before you start

You need:

- To be an **owner** of the organisation in Hub, and to see **Organisation settings > Identity provider**. If the tab is missing, see [Before you start](/docs/hub/identity-providers#before-you-start) in the docs.
- Administrator access to a Keycloak realm. Use the realm your people are in, not `master`.
- Keycloak reachable over **HTTPS** from both your people's browsers and Hub's API. Hub refuses an `http` issuer. If you use Hub's cloud, Keycloak must be reachable from the internet.
- One test person in the realm, with a password and an email address, in a group you will use for access to Hub.

Menu names below are from Keycloak 26.

## Part 1: Create the client in Keycloak

### 1. Copy the redirect URI from Hub

1. In Hub, open **Organisation settings > Identity provider**.
2. If there is no **Sign-in link** yet, enter a sign-in name, such as `contoso`, and press Enter.
3. Select **Connect a provider** and copy the **Redirect URI**. Keep this form open.

### 2. Create the client

1. In the Keycloak admin console, choose your realm, open **Clients** and select **Create client**.
2. Leave **Client type** on **OpenID Connect** and enter a **Client ID**, such as `hub`.
3. Turn **Client authentication** on. This gives the client a secret, which Hub needs.
4. Keep **Standard flow** on, and turn the other flows off.
5. Set **PKCE method** to **S256**. Hub always uses it; this makes Keycloak require it.
6. In **Valid redirect URIs**, enter the redirect URI from Hub. Do not use a wildcard.
7. Save.
8. Open the **Credentials** tab and copy the **Client Secret**.

Depending on your Keycloak version, some of these settings are in the create steps and others on the client's **Settings** tab afterwards.

### 3. Add groups to the token

Keycloak sends no groups by default.

1. In the client, open **Client scopes** and select the dedicated scope, for example `hub-dedicated`.
2. Select **Configure a new mapper**, then **Group Membership**.
3. Fill in:

| Field | Value |
| --- | --- |
| **Name** | `groups` |
| **Token Claim Name** | `groups` |
| **Full group path** | Off |
| **Add to ID token** | On |

4. Save.

With **Full group path** off, Keycloak sends `operators`. With it on, it sends `/operators`, or `/site-a/operators` for a subgroup. Turn it on only if you have subgroups with the same name in different places, and then use the full path in Hub too.

### 4. Check the test person's email address

Open the person under **Users** and check that they have an **Email** and that **Email verified** is on. Hub refuses people whose address Keycloak marks as not verified.

## Part 2: Connect it in Hub

### 5. Fill in the connection

Go back to the form in Hub and enter:

| Field | Value |
| --- | --- |
| **Name** | What your people see on the button, such as `Keycloak`. You cannot change it later. |
| **Issuer URL** | `https://<your Keycloak>/realms/<realm>`, without a slash at the end |
| **Client ID** | The client ID, such as `hub` |
| **Client secret** | The **Client Secret** |
| **Scopes** | Leave `openid email profile` |
| **Claims** | Leave empty |
| **Let new people join on sign-in** | On, if everyone in the realm may join. Off, if you invite people yourself. |
| **Enabled** | Off for now |

Select **Check connection**. Every step should show ✓. Then select **Save**.

To see the exact issuer, open `https://<your Keycloak>/realms/<realm>/.well-known/openid-configuration` in a browser and copy the value of `issuer`.

### 6. Test the sign-in

1. On the new connection, select **More > Test sign-in**.
2. Sign in as your test person in the window that opens.
3. Go back to Hub and read the result. Nobody has been signed in to Hub, and nothing has changed.

Under **What the provider sent**, the email address should be marked **verified**, and **Groups** should list the person's groups.

### 7. Turn it on

1. Select **More > Enable**.
2. Copy the **Sign-in link** and open it in a private window.
3. Select **Continue with &lt;name&gt;** and sign in as your test person.

The first time, Hub asks the person to confirm their email address, unless they came through an invitation.

## Part 3: Give a group access

A person who joins has no access yet. Give it through a synced team:

1. In Hub, open **Organisation settings > Teams** and select **New team**.
2. Choose **Synced from an identity provider** and your connection.
3. In **Group id**, enter the group exactly as **Test sign-in** showed it, such as `operators`.
4. Select **Create team**, then give the team its roles.
5. Sign in again as the test person. They are now in the team.

{{< callout type="warning" >}}
**Do not rename these groups in Keycloak.** Hub knows them only by name. After a rename, people drop out of the team at their next sign-in. See [Which group ID to use](/docs/hub/identity-providers#which-group-id-to-use) for a safe way to rename.
{{< /callout >}}

## When someone leaves

Without SCIM, Hub hears about changes only when someone signs in:

- **A person changes group.** Their teams change at their next sign-in.
- **A person leaves.** Disable them in Keycloak, so they can no longer sign in through it. Then remove them under **Organisation settings > Members** in Hub, which ends the access they still have.

Put the second step on your offboarding checklist: nothing does it for you.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| **Check connection** says the issuer does not match | Enter the `issuer` value from the discovery document. If it shows an internal host name or `http`, set Keycloak's public hostname in its configuration first. |
| **Check connection** says the issuer is in a private network | The check does not reach private addresses by default. On a self-hosted Hub, see [Troubleshooting](/docs/hub/identity-providers#setup) in the docs. |
| Keycloak shows "Invalid parameter: redirect_uri" | **Valid redirect URIs** must hold the redirect URI from Hub, exactly as shown. |
| "Your identity provider has not verified your email address." | Turn on **Email verified** for the person in Keycloak. |
| Groups show "The token has no groups" | Add the mapper from step 3, with **Add to ID token** on. |
| The team stays empty | Compare the **Group id** with what **Test sign-in** shows. A leading `/` means **Full group path** is on. |

More in [Troubleshooting](/docs/hub/identity-providers#troubleshooting) in the docs.
