---
title: "Identity providers and SCIM"
description: "Connect your organisation's own identity provider: sign-in through it, teams synced from its groups, and SCIM provisioning."
lead: "Let your people sign in through your organisation's identity provider, keep teams in step with its groups, and provision and offboard people with SCIM."
date: 2026-12-08T09:00:00+00:00
lastmod: 2026-12-18T12:00:00+00:00
draft: false
images: []
menu:
  hub:
    parent: "hub"
weight: 305.5
toc: true
---

An organisation can connect its own identity provider, such as Microsoft Entra ID, Okta, Google Workspace or Keycloak, through OpenID Connect (OIDC). Once it is connected:

- **Sign-in.** People sign in through the provider at the organisation's sign-in link, and can become members on their first sign-in.
- **Synced teams.** The provider's groups decide who is in the organisation's synced teams. The teams hold the roles; Hub decides what each team can do.
- **SCIM provisioning.** With SCIM 2.0, the provider tells Hub about people and groups as they change. People can be brought in before they ever sign in, and lose their access when the provider deactivates or deletes them.

Connections belong to one organisation, and its owners manage them from **Organisation settings > Identity provider**. This is separate from the deployment-wide [SSO domains](/docs/hub/sso), which a deployer configures in the Helm chart and which only sign in existing accounts. For an overview of every sign-in method, see [Authentication](/docs/hub/authentication).

This page explains how it all works. For click-by-click setup, follow the tutorial for your provider:

| Provider | Sign-in | Groups fill teams at sign-in | SCIM provisioning |
| --- | --- | --- | --- |
| [Microsoft Entra ID](/tutorials/hub/connect-entra-id/) | Yes | Yes, by group ID | Yes |
| [Okta](/tutorials/hub/connect-okta/) | Yes | Yes, by group name | Yes, with a second Okta app |
| [Google Workspace](/tutorials/hub/connect-google-workspace/) | Yes | No, Google sends no groups | Not covered |
| [Keycloak](/tutorials/hub/connect-keycloak/) | Yes | Yes, by group name | No, Keycloak does not push people to other applications |

Another provider works the same way if it meets the requirements below. See [Other providers](#other-providers).

## Which parts do you need?

Sign-in and SCIM do different jobs. Sign-in answers "who is this?" at the moment someone signs in. SCIM tells Hub about people and groups as they change, also when nobody signs in.

| | Sign-in only | Sign-in with SCIM |
| --- | --- | --- |
| **Someone joins** | On their first sign-in, if you allow it, or through an invitation | The provider announces them; Hub invites them or lets them in at sign-in |
| **Someone changes group** | Teams change at their next sign-in | Teams change when the provider sends the update |
| **Someone leaves** | They can no longer sign in through the provider, but stay a member until an owner removes them | Their membership is suspended when the provider deactivates them |
| **Setup** | One application at the provider | Often a second application, and a token |

Start with sign-in, and test it. Add SCIM when you have more people than you want to manage by hand, or when leavers must lose access without anyone acting in Hub.

## Before you start

- You are an **owner** of the organisation. Managing identity providers is owner-only.
- The organisation is in `rbac` mode, where role assignments decide access. Identity providers create memberships and fill teams, so they are not available to `legacy` organisations. See [Authorization and rollout](/docs/hub/organisations#authorization-and-rollout).
- You can register an application at your identity provider. The provider must support OIDC with the authorization code flow, and issue a client secret. Hub also uses PKCE (S256). For provisioning, the provider must support SCIM 2.0 with a bearer token.
- The provider's issuer uses `https` and Hub's API can reach it.
- A self-hosted deployment runs Hub API v1.11.128 and Hub frontend v1.19.163, or later.

## Connect an identity provider

1. Open **Organisation settings > Identity provider**.
2. Set the organisation's **sign-in name**, if it has none, and press Enter. It uses lowercase letters, digits and single hyphens, and becomes part of the **Sign-in link** your people use. A connection cannot be enabled without it. Changing it later breaks links people saved.
3. Select **Connect a provider**. Copy the **Redirect URI** at the top of the form. It is the same for every organisation of the deployment.
4. At your provider, register a web application and add the **Redirect URI** as an allowed redirect (callback) URI.
5. Fill in the form in Hub:

| Field | What to enter |
| --- | --- |
| **Name** | A short name your people recognise, such as `Contoso` or `Partners`. It appears on the **Continue with &lt;name&gt;** button, and synced teams refer to the connection by it. It must be unique in the organisation and cannot be changed later. |
| **Issuer URL** | The provider's issuer, without `/.well-known/openid-configuration`. It must match what the provider states exactly, including a trailing slash. |
| **Client ID** | The application (client) ID the provider gave you. |
| **Client secret** | The client secret **value**. It is never shown again; when editing, leave it empty to keep the stored one. |
| **Scopes** | What Hub asks the provider for, separated by spaces. The default is `openid email profile`. Okta also needs `groups`. |
| **Claims** | Which token claims Hub reads. Leave these empty for the defaults: subject `sub`, email `email` and groups `groups`. New connections with an Entra ID issuer use `oid` as the subject claim. |
| **Let new people join on sign-in** | Off (the default): only people who already have a Hub account can sign in and join. On: a first sign-in creates the account once the person has confirmed their email. This applies to people SCIM does not list; an active person SCIM lists may always join. |
| **Enabled** | People can sign in through this connection. Leave it off until the test below passes. |

6. Select **Check connection**, correct what it reports, then select **Save**.
7. On the saved connection, select **More > Test sign-in**.
8. When the test passes, select **More > Enable** and share the **Sign-in link**.

An organisation can have up to 10 connections side by side, for example after a merger, for a contractor directory, or while moving from one provider to another. Each connection has its own settings, SCIM token and synced teams. See [Several connections](#several-connections).

## Test a connection

Hub has two checks. Both work while the connection is disabled, and Hub runs them only when an owner asks.

### Check connection

**Check connection** talks to the provider without anyone signing in. It is in the connection form and in the connection's **More** menu. It confirms that:

- Hub finds the provider's discovery document;
- the issuer matches exactly;
- the endpoints and signing keys are listed;
- the provider supports the authorization code flow with PKCE;
- the provider accepts the client ID and secret.

It cannot check the redirect URI or the claims. Only a sign-in shows those.

### Test sign-in

**Test sign-in** runs the real sign-in in a new window, with an account you choose, and reports each step to you. Nobody is signed in to Hub: no one joins, and no account is linked or created. If the window does not open, allow pop-ups for Hub or select **Open the sign-in window**.

| Step | What it proves |
| --- | --- |
| **Sign-in at the provider** | The account may use the application. |
| **Client ID, secret and redirect URI** | The provider accepts all three. |
| **ID token** | Hub can verify what the provider sent. |
| **Subject** | The token has a value for the subject claim. |
| **Email address** | The token has an email address that is not marked as unverified. |
| **Groups** | The token lists groups. A warning here does not stop sign-in; it means synced teams are left alone. |
| **SCIM recognises the person** | With SCIM set up: SCIM sent this person under the same ID as the sign-in. |

Below the steps, **What the provider sent** shows the subject, email address and groups as Hub received them. This is the quickest way to find the exact **Group id** for a synced team. A test must be started within 10 minutes, and its result can be read for 30.

### When a connection stops working

Client secrets expire. When the provider refuses the client ID or secret, during a check or when someone signs in, the connection shows **Client secret rejected** with the date and the provider's answer. Create a new secret at the provider, paste it into the connection and save. Note the secret's expiry date when you create it, because Hub cannot see it.

## How people sign in

Share the organisation's **Sign-in link** (`https://<your Hub>/sso/<sign-in name>`). The page shows a **Continue with &lt;name&gt;** button for each enabled connection. On multi-tenant deployments, the subdomain `<sign-in name>.<base domain>` and the login page's **Domain** field lead to the same choice.

### First sign-in: confirm your email

The first time someone signs in through a connection, Hub has to know which Hub account belongs to them. The provider must send an email address, and Hub refuses one the provider marks as unverified (`email_verified` is false). Some providers, such as Entra ID, do not send that mark; Hub then accepts the address, because it checks it itself: an organisation's provider could name any address, so the person proves once that the address is theirs, by one of these:

- arriving through an invitation sent to that address;
- signing in to their existing Hub account that has that address;
- opening a single-use link Hub emails to the address. The link is valid for 30 minutes.

After that, the account is linked to the connection, and later sign-ins go straight in. Deployments that send no email offer only the existing account's sign-in.

The email proof is skipped when the address is on a [verified domain](#verified-domains), or when the person arrives through an invitation the connection's SCIM sent. Application users and owners of another organisation always prove their email, so a provider's administrator cannot take over a privileged account through a sign-in.

If several Hub accounts share the address, Hub does not choose: the person signs in to the account they mean, and that account is linked. If none has it, Hub creates an account (with no password) when the connection lets new people join on sign-in, or when SCIM lists the person. Otherwise the sign-in is refused and the person is asked to request an invitation.

### Membership, teams and the session

- **Membership.** Someone who is not yet a member becomes one on sign-in, active and with **no role of their own**. Their access comes from the synced teams they are in, and from what members and owners assign them in Hub. A suspended or removed membership stays as it is, and sign-in is refused: the organisation's decision stands.
- **Teams.** The groups claim sets the person's membership of this connection's synced teams: they are added to each team whose group ID is in the claim and removed from the others. Without a groups claim, teams are left as they are. Teams managed in Hub, and other connections' teams, are never touched. When SCIM knows the person, their SCIM groups decide instead (see [Groups and synced teams](#groups-and-synced-teams)).
- **Two-factor authentication.** Hub does not ask for its own authenticator code: the provider authenticated the person. Set MFA and conditional access at the provider.
- **The session stays in the organisation.** A session started through a connection is bound to the connection's organisation. Switching to another organisation shows **Sign in again**, and the person signs in with that organisation's own method. Password and passkey sessions are not bound. This way, an organisation's provider can reach only what its people hold in that organisation.

### Require sign-in through the identity provider

A member who joined through a connection can still have a Hub password or passkey, for example after using **Forgot password**. A session started that way skips the provider's MFA and conditional access, and still works when the provider has blocked the person but SCIM has not deactivated them yet. To close that path, an owner turns on **Require sign-in through the identity provider** in **Organisation settings > Identity provider**. It needs at least one enabled connection.

With it on:

- **Linked members sign in through the provider.** A member linked to one of the organisation's enabled connections works in the organisation only in a session started through one of them. In a password or passkey session, Hub shows that the organisation requires its identity provider, with a button to its sign-in page, and refuses everything else in the organisation. Their [access tokens](/docs/hub/roles/#access-tokens) stop working there too.
- **Owners are exempt.** An owner can always get in, also when the provider fails. Keep at least one owner who can sign in with a password or passkey.
- **Only linked members.** Members who never signed in through a connection, such as people invited by email, are not affected.
- **Only this organisation.** The person's account, profile and other organisations work as before. Password sign-in and **Forgot password** keep working for the account; the policy applies when the session reaches this organisation.
- **Disabled connections do not count.** A member linked only to disabled connections is not held to the policy, so disabling a connection does not lock its people out of the organisation.

Turning the setting off lets linked members use their password or passkey sessions again.

## Synced teams

A synced team takes its members from a group at the identity provider. You decide in Hub what the team can do.

1. Open **Organisation settings > Teams** and select **New team**.
2. Choose **Synced from an identity provider**, pick the connection, and enter the **Group id** (see below).
3. Select **Create team**, then give the team its organisation and project roles.

A group at the provider never creates a team by itself. Create one synced team for each group that needs access.

### Which group ID to use

The **Group id** must be exactly the value the provider sends for the group. That differs per provider:

| Provider sends | Use as Group id | When the group is renamed |
| --- | --- | --- |
| A fixed ID (Entra ID) | The group's object ID | Nothing changes. |
| Only a name (Okta, Keycloak) | The group's name, with the same capitals and spaces | The team no longer matches, and its members lose the access it gave them. |

Find the value with [Test sign-in](#test-sign-in), or under **Provisioning > Groups** once SCIM has sent the group.

{{< callout type="warning" >}}
**Do not rename a group that is linked by its name.** Hub treats the new name as another group and empties the team. Giving the group its old name back restores the members. To change the name for good, first create a second synced team for the new name with the same roles, then rename the group and delete the old team.
{{< /callout >}}

### Who can change a synced team

Members of a synced team only change through the provider: at sign-in or through SCIM. Hub refuses manual member changes on it. A synced team grants its roles to whoever the provider puts in the group, so only owners can give it a role that holds an owner-only permission, and the dialog warns about this.

Without SCIM, team membership is updated only when a person signs in. If the provider sends no groups, or signals that the person is in too many groups for the token (Entra ID does this above 200 groups), the person's teams are left as they are. Use SCIM to keep teams current between sign-ins and for large directories.

## SCIM provisioning

SCIM lets the provider push changes to Hub as they happen. Without SCIM, Hub learns about a person only when they sign in, so a person who leaves keeps their access until an owner removes them. With SCIM, deactivating someone at the provider suspends their membership as soon as the provider sends the change. How soon that is depends on the provider: Okta sends changes within seconds to minutes, and Entra ID about every 40 minutes.

SCIM is set up per connection, at the connection's own SCIM endpoint with its own token.

### Set up SCIM

Test sign-in first: it shows the subject, which SCIM must match.

1. On the connection, select **Set up SCIM**. The **Provisioning** panel opens.
2. Choose what happens [when SCIM adds someone](#when-scim-adds-someone). Do this first, because the provider's first sync follows it.
3. Select **Set up SCIM** in the panel. Hub shows the **SCIM endpoint** (`https://<your API>/scim/v2`) and a **SCIM token**.
4. Copy the token now: it is shown only once, and Hub stores only a hash of it.
5. In your provider's provisioning settings, enter the endpoint as the tenant URL or base URL, and the token as the bearer or secret token.
6. Make the provider send the right [`externalId`](#externalid-must-match-the-subject).
7. Assign one test person, let the provider send them, and check them in the Provisioning panel.
8. Assign everyone else, and turn on group provisioning.

{{< callout type="warning" >}}
**Send the groups too, if you already use synced teams.** Once SCIM sends a person, only their SCIM groups decide their synced teams, and the groups in the sign-in token no longer count. Someone who was in a team through sign-in leaves it when SCIM sends them without that group, and returns when the group arrives. Do this at a quiet moment.
{{< /callout >}}

The connection shows its mode, how many people have not joined yet, and when the provider's last request came. **New SCIM token** replaces the token; the old one stops working at once.

Hub implements the SCIM 2.0 `Users` and `Groups` resources (list, read, create, replace, patch and delete), as well as `ServiceProviderConfig`, `ResourceTypes` and `Schemas`. Filters support `eq` only. Bulk requests and passwords are not supported, and a group holds at most 10,000 members.

### externalId must match the subject

Each person has two identifiers that must be the same value:

- **At sign-in**, the connection's **subject claim**.
- **In SCIM**, the person's **`externalId`**.

Hub recognises a provisioned person at sign-in by this value. If the two differ, SCIM cannot deactivate the person or fill their teams, and Hub refuses people who have not joined yet.

| Provider | Subject claim | What to do for `externalId` |
| --- | --- | --- |
| Entra ID | `oid` | **Change the mapping.** Map `objectId` to `externalId`; by default Entra ID maps `mailNickname`. |
| Okta | `sub` | Nothing. Okta sends its user ID for both. |
| Others | `sub`, unless you changed it | Check the provider's attribute mapping. Many send another value by default. |

Hub points out a mismatch in three places:

- **Test sign-in** fails on **SCIM recognises the person**, and shows the `externalId` SCIM sent.
- After a real sign-in that does not match, the connection shows **SCIM does not recognise sign-ins**. It clears at the next sign-in that matches.
- The provider's provisioning log shows error `400` for a person who already signed in under another subject.

The `externalId` cannot change once the person has joined. Get it right with one test person before you assign everyone.

### When SCIM adds someone

This setting decides how people come in whom SCIM sends and who have not joined yet. People who have joined follow the provider in every mode (see [Deactivating and removing people](#deactivating-and-removing-people)).

| Setting | When SCIM adds them | At their first sign-in | Access before they sign in |
| --- | --- | --- | --- |
| **On demand**, with **Email them an invitation** on (default) | Hub emails them an invitation. | They select **Continue with &lt;name&gt;** in the invitation and sign in through the provider. | None |
| **On demand**, with **Email them an invitation** off | Nobody is emailed. | They sign in at the sign-in link, and their account is created or linked. | None |
| **Automatic** | Hub creates their account and membership and puts them in their synced teams. | The account is already linked, so they go straight in. | Their synced teams' access |

**On demand, invited.** The invitation is valid for 30 days and offers **Continue with &lt;name&gt;**: signing in through the provider accepts it and proves the email address. Someone with an existing Hub account can choose **I already have an account** instead, sign in, and accept. The invitation never asks for a new password.

**On demand, no email.** Use this when you tell your people yourself where to sign in. Share the sign-in link: a person SCIM lists may join even when **Let new people join on sign-in** is off. They confirm their email once, unless their address is on a verified domain.

**Automatic.** Use this when people should have access before they first sign in, or will never act on an email. Hub creates the account (no password, user name the email address, names from SCIM), links it to the connection and makes the person a member with their teams' access. It is available only while the deployment verifies a domain for its identity providers (see [Verified domains](#verified-domains)), and only for addresses on such a domain. Hub invites the others instead, and records the reason in the [audit events](/docs/hub/audit-events):

- addresses that are not on a verified domain;
- people SCIM sends without an `externalId`;
- addresses that several Hub accounts share, or that another account uses as its user name;
- addresses of an application user or of an owner of another organisation.

When exactly one ordinary account already has the address, it is linked instead of creating a new one.

**Names.** An account Hub created for a person SCIM lists takes the given and family name from SCIM, and follows changes to them. An account that existed before keeps its own name.

**Changing the setting** applies to the people who have not joined yet, and the panel says how many people that is before you save. Switching to **Automatic** creates the accounts of those on a verified domain and withdraws their invitations; the others are invited. Turning the invitation off withdraws the open invitations. Turning it on sends them.

### Deactivating and removing people

Once a person has joined through the connection, SCIM acts on them immediately:

- **Deactivate** (`active: false`) suspends their membership, so all their access to the organisation ends at once. **Reactivating** lifts the suspension SCIM made. A suspension someone made in Hub stays: the provider does not lift it.
- **Delete** (not every provider sends this: Okta only deactivates) removes them as removing a member in Hub does: their role assignments, their memberships of teams managed in Hub and of this connection's synced teams, and their link to the connection go. Their account stays, with no link; if Hub created it, it has no password either. Their membership is marked as closed by this connection, so another connection cannot bring them back. The cases they report go to the organisation's primary owner, and they are taken off every case they are assigned to. A deactivation moves no cases, because it can be undone.
- **Provisioned again** by the same connection, a removed person becomes a member again, active and with no role of their own, as on a first sign-in.
- For someone who has not joined yet, deactivating or deleting withdraws the invitation the connection sent them.

SCIM never deactivates or deletes the organisation's **primary owner** or its **last active owner**. The provider receives `409 Conflict` and nothing changes. SCIM never takes over an existing account, and never creates teams or role assignments.

### Suspending and removing people in Hub

In **Organisation settings > Members**, a member with the `members.update` permission can **Suspend** another member and **Resume** them later:

- **Suspend** keeps the membership but ends the person's access to the organisation at their next request, in every session and access token. Sign-in through the organisation's connections is refused. The provider's SCIM does not lift a suspension made in Hub, also when it reactivates the person.
- **Resume** lifts a suspension made in Hub. When the provider has deactivated the person, **Resume** is refused: reactivate them at the provider instead, which lifts the suspension SCIM made.
- The rules of removing apply: nobody suspends themselves, only owners suspend an owner or a member holding an owner-only permission, and the primary owner and the last active owner cannot be suspended.

**Removing** a member whom an identity provider manages, because they joined or were provisioned through one of the organisation's connections, keeps their membership as removed instead of deleting it. The provider's next SCIM update or sign-in does not bring them back; only a new invitation from Hub does. To stop the provider from listing the person at all, also unassign them at the provider. Removing anyone else deletes their membership as before.

### Groups and synced teams

The provider's groups are stored per connection. Hub identifies a group by its `externalId` or, when the provider sends none, by its name (see [Which group ID to use](#which-group-id-to-use)). A group that matches the **Group id** of a synced team sets that team's members, among the people who have joined. Groups without a synced team are kept but change nothing, and a synced team created later is filled from its group at once.

For people SCIM knows, their SCIM groups decide their synced teams, also when they sign in. The token's groups claim is used only for people SCIM does not list.

### The Provisioning panel

Select **Provisioning** on a connection to see the people and groups its SCIM sent. **People** can be filtered by **Needs attention**, **Not joined yet**, **Joined** and **Inactive**:

| State | Meaning |
| --- | --- |
| **Joined** | Member of the organisation. |
| **Invited** | The invitation is open until the date shown. |
| **Joins on sign-in** | Joins the first time they sign in through this connection (**On demand**, no email). |
| **Invitation expired** | Can still join by signing in. |
| **No email address** | The provider sent no address to invite. They can join by signing in. |
| **Member limit reached** | Your plan takes no more members. They join when the provider next updates them, once there is room. |
| **Deactivated** | Deactivated at the provider: their membership is suspended. |
| **Suspended in Hub** | Suspended by someone in Hub; the provider does not lift it. |
| **Removed in Hub** | Removed by someone in Hub. Invite them again to bring them back. |
| **Inactive** | Deactivated at the provider before they joined. |

**Groups** lists each group with its member count, how many of those members have joined, its group ID (with a copy button) and its synced team. For a group without a team, **Create a synced team** opens the team form with the team name and the group ID filled in. If the provider sends no group ID, as with Okta, enter the group's name as the **Group id** yourself.

### Several connections

Each connection is independent: a sign-in or SCIM change through one connection changes only that connection's synced teams. One person can be linked through several connections, but they have a single membership of the organisation:

- A suspension that one connection's SCIM made is lifted only by that connection.
- A person removed by one connection's SCIM is not brought back by another connection's sign-in, SCIM or invitation. Only the connection that removed them, or an invitation sent by someone in Hub, brings them back.

### Removing SCIM or a connection

- **Remove SCIM** removes the token: the provider can no longer provision. What it provisioned stays.
- **Remove** (the connection) is refused while synced teams still use it: unlink or delete those teams first. Removing it then deletes its SCIM people and groups and withdraws the invitations it sent that are still open. People linked to it sign in another way; their memberships stay. A membership the connection closed stays closed until someone in Hub invites the person again.

## Verified domains

A domain is **verified** for a connection when Hub may take the provider's word that an address on that domain belongs to the person. On a verified domain:

- the first sign-in skips the email proof (application users and owners of another organisation still prove it);
- the **Automatic** provisioning setting is available, and creates accounts for addresses on the domain.

Domains are verified in one of two ways:

- **By the deployment.** A self-hosted deployment whose deployer creates every organisation can list its domains. The **Automatic** option in the Provisioning panel then lists the domains. This is the only source that enables **Automatic**.
- **By Microsoft Entra ID, per sign-in.** A token from an Entra ID issuer with the optional claim `xms_edov` set to true says the email's domain is DNS-verified in that tenant. Hub uses it only when the connection reads the address from the standard `email` claim (the default): `xms_edov` says nothing about other claims, such as `upn`. This skips the email proof for that sign-in only. SCIM requests carry no such proof, so it does not enable **Automatic**.

Hub's cloud verifies no domains, so connections there offer **On demand** only.

### Configure verified domains (self-hosted)

Deployment-verified domains take effect only when only the deployment creates organisations. Otherwise, any account could create an organisation and claim people on those domains. Set both values in the Hub Helm chart:

```yaml
organisations:
  mode: custom
  create: deployment          # ORGANISATION_CREATE on hub-api
  identityProviders:
    trustedDomains:           # IDENTITY_PROVIDER_TRUSTED_DOMAINS on hub-api
      - example.com
      - "*.example.com"       # its subdomains, not example.com itself
```

- `create: deployment` means organisations are created only through the admin API, by the application user. Registration and **New organisation** are hidden in Hub, and `/register` and `POST /organisations` answer `403 organisation_create_disabled`. Invitations and sign-in through an identity provider still create accounts. The default, `everyone`, keeps today's behaviour.
- `trustedDomains` lists domains as `example.com` or `*.example.com`. `"*"` verifies every address, including public mailboxes and contractors' domains, so use it only when the deployment's provider is the sole source of identities. Without `create: deployment`, hub-api ignores the list and logs why at start.

A typical single-tenant setup on Entra ID: `create: deployment`, the organisation's domains in `trustedDomains`, and a connection with subject claim `oid` and SCIM set to **Automatic**. Everyone Entra ID provisions is a member with their teams' access straight away, and signs in with one click.

## Other providers

Any provider that offers OIDC with the authorization code flow and a client secret works for sign-in, for example Auth0, OneLogin, JumpCloud or Ping. We have not written step-by-step instructions for these. In the provider's console, look for:

1. **The issuer.** Open `<issuer>/.well-known/openid-configuration` in a browser. It should show a JSON document, and its `issuer` value is what you enter in Hub.
2. **A web application** (confidential client) with the authorization code flow and Hub's **Redirect URI**.
3. **The claims.** `sub` and `email` must be in the **ID token**. Hub does not call the provider's user info endpoint. For synced teams, add a `groups` claim to the ID token too.
4. **For SCIM**, an application that accepts your own SCIM 2.0 endpoint and a bearer token, and lets you set `externalId` to the value of the subject claim.

Run [Test sign-in](#test-sign-in) and compare **What the provider sent** with what you expect.

## Troubleshooting

Start with **More > Test sign-in** on the connection: it names the step that fails and what to change.

### Setup

| Symptom | What to check |
| --- | --- |
| There is no **Identity provider** tab | You are not an owner, or the organisation is not in `rbac` mode. See [Before you start](#before-you-start). |
| **Enabled** cannot be switched on | Set the organisation's sign-in name first. |
| **Check connection** fails on the issuer | Enter the issuer exactly as the provider's discovery document states it, without `/.well-known/openid-configuration`. |
| **Check connection** says the issuer is in a private or local network | By default the check does not reach private addresses, while sign-in may still work. On a self-hosted deployment, set `IDENTITY_PROVIDER_CHECK_PRIVATE=true` on the Hub API to allow it. |
| **Client secret rejected** | The secret expired, or you pasted its ID instead of its value. Create a new secret at the provider and save it in the connection. |
| The provider shows an error about the redirect URI | Register the **Redirect URI** from the connection form at the provider, exactly as shown. |
| **Remove** is refused | Synced teams still use the connection. Delete them first. |

### Sign-in

| Message or symptom | What to check |
| --- | --- |
| "The identity provider did not sign you in." | The provider refused the person. Assign them to the application at the provider. |
| "Your identity provider has not verified your email address." | The provider sent `email_verified` false. Verify the address at the provider. |
| "Your identity provider did not send an email address." | Request the `email` scope, and check that the person has an email address at the provider. |
| "No account uses this email. Ask the organisation for an invitation." | **Let new people join on sign-in** is off, and SCIM does not list the person. Invite them, assign them in the provider's SCIM application, or turn the setting on. |
| "Your identity provider identified you differently from how it provisioned you" | The SCIM `externalId` is not the subject claim's value. See [externalId must match the subject](#externalid-must-match-the-subject). |
| "Your membership of this organisation is suspended or was removed." | The provider deactivated the person, or someone suspended or removed them in Hub. The Provisioning panel shows which. |
| After signing in with a password, Hub says the organisation requires its identity provider | **Require sign-in through the identity provider** is on and the person is linked to one of its connections. Sign in through the organisation's sign-in link. See [Require sign-in through the identity provider](#require-sign-in-through-the-identity-provider). |
| **Resume** is refused: "The identity provider deactivated this person; reactivate them there" | The provider has the person deactivated. Reactivate them at the provider. |
| "This organisation has reached its member limit." | Your plan takes no more members. |
| "Sign in again" when switching organisation | The session was started through an identity provider and stays in its organisation. Sign in to the other organisation with its own method. |
| Someone signed in but sees nothing | Joining gives no access by itself. Put the person in a group with a synced team, or assign a role in Hub. |

### SCIM and teams

| Symptom | What to check |
| --- | --- |
| The provider's connection test fails with `401` | The token is wrong or was replaced. Select **New SCIM token** and enter the new one, without `Bearer` in front unless the provider asks for it. |
| The provider's connection test fails with `403` | The organisation does not take provisioning: it is not in `rbac` mode, or it is deactivated. |
| The provider logs `400` for a person | The address is already linked under another subject, or the `externalId` changed after the person joined. |
| The provider logs `409` when deactivating or deleting someone | That person is the organisation's primary owner or its last active owner, whom SCIM never removes. Change the organisation's owners in Hub first if they should leave. |
| **SCIM does not recognise sign-ins** on the connection | See [externalId must match the subject](#externalid-must-match-the-subject). |
| A synced team stays empty | Compare the team's **Group id** with the group under **Provisioning > Groups**: its ID or, if it shows none, its exact name. People appear in the team once they have joined the organisation. |
| A synced team suddenly lost its members | The group was renamed at a provider that sends no group ID. Give it its old name back. See [Which group ID to use](#which-group-id-to-use). |
| **Automatic** is not available | The deployment verifies no email domain. See [Configure verified domains](#configure-verified-domains-self-hosted). |
