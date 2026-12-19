---
title: 'Connect Google Workspace to Hub'
description: 'Let your people sign in to Hub with their Google Workspace account, and limit it to your own organisation.'
date: '2026-12-16'
author:
  name: 'Kilian Boute'
  url: 'https://github.com/kilianboute'
  avatar: 'https://github.com/kilianboute.png?size=72'
images: ['social.png']
weight: 12
toc: true
product: 'Hub'
level: 'Beginner'
duration: '20 min'
tags: ['SSO', 'Google Workspace']
header: 'images/tutorial-idp-google-workspace.svg'
---

{{< tutorial-byline >}}

{{< tutorial-header alt="The words Google Workspace and Hub side by side on a black background, with a key between them." >}}

Connect your organisation in Hub to **Google Workspace**. Your people then sign in to Hub with the Google account they use at work.

{{< tutorial-meta time="~20 min" level="Beginner" stack="Hub / Google Workspace / OpenID Connect" prerequisites="An owner account in Hub and access to your organisation's Google Cloud console" >}}

{{< tutorial-panel tone="brand" icon="check-circle" title="What you'll do" >}}
- Create a Google sign-in client that only your own organisation can use.
- Connect it in Hub and test it without changing anything.
- Give people access with teams you manage in Hub.
{{< /tutorial-panel >}}

## What Google can and cannot do here

Google Workspace is simpler than other providers, and does less:

- **Sign-in works fully**, including Google's own two-step verification.
- **Groups do not come along.** Google's sign-in token has no groups, so Hub cannot fill synced teams from Google. You manage teams in Hub instead.
- **No automatic offboarding in this setup.** A person you suspend in Google can no longer sign in to Hub through Google, but stays a member until you remove them in Hub. Google has a beta for sending people to custom applications with SCIM. It is tied to SAML applications, and we have not tested it with Hub.

If you need groups or automatic offboarding and also have Entra ID or Okta, connect that provider instead.

## Before you start

You need:

- To be an **owner** of the organisation in Hub, and to see **Organisation settings > Identity provider**. If the tab is missing, see [Before you start](/docs/hub/identity-providers#before-you-start) in the docs.
- Access to the [Google Cloud console](https://console.cloud.google.com), with a project that belongs to **your company's organisation**. You may create a new project for this. In a project outside an organisation, you cannot limit sign-in to your own people.
- One test person in your Google Workspace.

## Part 1: Create the client in Google

### 1. Copy the redirect URI from Hub

1. In Hub, open **Organisation settings > Identity provider**.
2. If there is no **Sign-in link** yet, enter a sign-in name, such as `contoso`, and press Enter.
3. Select **Connect a provider** and copy the **Redirect URI**. Keep this form open.

### 2. Limit sign-in to your organisation

1. In the Google Cloud console, choose your project and open **Google Auth Platform**. If it is not set up yet, Google first asks for an application name and contact addresses.
2. Under **Audience**, choose **Internal**.

{{< callout type="warning" >}}
**Choose Internal, not External.** With **External**, anyone with a Google account can sign in at Google. If **Let new people join on sign-in** is also on in Hub, they could join your organisation.
{{< /callout >}}

### 3. Create the client

1. Open **Clients** and select **Create client**.
2. Choose **Web application** as the application type, and enter a name, such as `Hub`.
3. Under **Authorized redirect URIs**, add the redirect URI from Hub.
4. Select **Create**.
5. Copy the **Client ID** and the **client secret** now. Google shows the full secret only once.

## Part 2: Connect it in Hub

### 4. Fill in the connection

Go back to the form in Hub and enter:

| Field | Value |
| --- | --- |
| **Name** | What your people see on the button, such as `Google`. You cannot change it later. |
| **Issuer URL** | `https://accounts.google.com`, without a slash at the end |
| **Client ID** | The **Client ID** |
| **Client secret** | The **client secret** |
| **Scopes** | Leave `openid email profile`. Do not add `groups`; Google does not know it. |
| **Claims** | Leave empty |
| **Let new people join on sign-in** | On, if everyone in your Google Workspace may join. Off, if you invite people yourself. |
| **Enabled** | Off for now |

Select **Check connection**. Every step should show ✓. Then select **Save**.

### 5. Test the sign-in

1. On the new connection, select **More > Test sign-in**.
2. Sign in as your test person in the window that opens.
3. Go back to Hub and read the result. Nobody has been signed in to Hub, and nothing has changed.

The **Email address** step should pass, with the address marked **verified**. The **Groups** step shows a warning that the token has no groups. That is expected with Google.

### 6. Turn it on

1. Select **More > Enable**.
2. Copy the **Sign-in link** and open it in a private window.
3. Select **Continue with &lt;name&gt;** and sign in as your test person.

The first time, Hub asks the person to confirm their email address, unless they came through an invitation.

## Part 3: Give people access

A person who joins has no access yet. Because Google sends no groups, use a team you manage in Hub:

1. Open **Organisation settings > Teams** and select **New team**.
2. Choose **Managed in Hub** and select **Create team**.
3. Give the team its roles, and add the people who have joined.

To give new people access from their first moment, send them an invitation from **Organisation settings > Members**. An invitation can carry teams and roles.

## When someone leaves

1. Suspend or delete the person in Google Workspace. They can no longer sign in to Hub through Google.
2. Remove them under **Organisation settings > Members** in Hub. This ends the access they still have, including in a session that is already open, and stops them from using a Hub password or passkey for your organisation.

Put step 2 on your offboarding checklist: nothing does it for you.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Google shows `redirect_uri_mismatch` | Add the redirect URI from Hub to the client, exactly as shown. |
| Google shows `org_internal` | The person is not in your Google Workspace organisation. That is what **Internal** is for. |
| **Client secret rejected** | The secret was copied incompletely or was replaced. Create a new one in Google and save it in Hub. |
| "No account uses this email. Ask the organisation for an invitation." | Turn on **Let new people join on sign-in**, or invite the person. |

More in [Troubleshooting](/docs/hub/identity-providers#troubleshooting) in the docs.
