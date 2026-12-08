---
title: "Identity providers and SCIM"
description: "Connect your organisation's own identity provider: sign-in through it, teams synced from its groups, and SCIM provisioning."
lead: "Let your people sign in through your organisation's identity provider, keep teams in step with its groups, and provision and offboard people with SCIM."
date: 2026-12-08T09:00:00+00:00
lastmod: 2026-12-08T09:00:00+00:00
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
- **SCIM provisioning.** With SCIM 2.0, the provider tells Hub about people and groups as they change. People can be brought in before they ever sign in, and are offboarded at once when the provider deactivates or deletes them.

Connections belong to one organisation, and its owners manage them from **Organisation settings > Identity provider**. This is separate from the deployment-wide [SSO domains](/docs/hub/sso), which a deployer configures in the Helm chart and which only sign in existing accounts. For an overview of every sign-in method, see [Authentication](/docs/hub/authentication).

## Before you start

- You are an **owner** of the organisation. Managing identity providers is owner-only.
- The organisation is in `rbac` mode, where role assignments decide access. Identity providers create memberships and fill teams, so they are not available to `legacy` organisations. See [Authorization and rollout](/docs/hub/organisations#authorization-and-rollout).
- The organisation has a **sign-in name**. Owners set it on **Organisation settings > General**. It uses lowercase letters, digits and single hyphens, and can be changed but not removed. Your people reach your identity provider through it, so a connection cannot be enabled without it.
- You can register an application at your identity provider. The provider must support OIDC with the authorization code flow and PKCE. For provisioning, it must also support SCIM 2.0.

## Connect an identity provider

1. Open **Organisation settings > Identity provider**. The top of the tab shows three values to copy: the **Sign-in link**, the **SCIM endpoint** and the **Redirect URI**.
2. At your provider, register a web application and add the **Redirect URI** as an allowed redirect (callback) URI. It is the same for every organisation of the deployment.
3. In Hub, select **Connect a provider** and fill in the form.

| Field | What to enter |
| --- | --- |
| **Name** | A short name your people recognise, such as `Contoso` or `Partners`. It appears on the **Continue with &lt;name&gt;** button, and synced teams refer to the connection by it. It must be unique in the organisation and cannot be changed later. |
| **Issuer URL** | The provider's issuer, without `/.well-known/openid-configuration`. Entra ID: `https://login.microsoftonline.com/<Directory (tenant) ID>/v2.0`. Select **Check issuer** to test it before saving. |
| **Client ID** | The application (client) ID the provider gave you. |
| **Client secret** | The client secret **value**. It is stored securely and never shown again; when editing, leave it empty to keep the stored one. |
| **Scopes** | Extra scopes, separated by spaces. `openid` is always included. |
| **Claims** | Which token claims Hub reads. Leave these empty for the defaults: subject `sub`, email `email` and groups `groups`. The groups claim must list group **IDs**, not display names. New connections with an Entra ID issuer use `oid` as the subject claim (see [Microsoft Entra ID](#microsoft-entra-id)). |
| **Let new people join on sign-in** | Off (the default): only people who already have a Hub account can sign in and join. On: a first sign-in creates the account once the person has confirmed their email. This applies to people SCIM does not list; people SCIM provisions follow [How SCIM brings people in](#how-scim-brings-people-in). |
| **How SCIM brings people in** | Only relevant once SCIM is set up. See [How SCIM brings people in](#how-scim-brings-people-in). |
| **Enabled** | People can sign in through this connection. Requires the sign-in name. |

4. Select **Save**, then **Check** on the connection. The check confirms that Hub finds the discovery document, that the issuer matches exactly, that the endpoints and signing keys are listed, and that the provider supports the code flow with PKCE. The client ID, client secret and redirect URI are only tested by a real sign-in, so sign in once through the connection to finish testing.

An organisation can have several connections side by side, for example after a merger, for a contractor directory, or while moving from one provider to another. Each connection has its own settings, SCIM token and synced teams. See [Several connections](#several-connections).

## How people sign in

Share the organisation's **Sign-in link** (`https://<your Hub>/sso/<sign-in name>`). The page shows a **Continue with &lt;name&gt;** button for each enabled connection. On multi-tenant deployments, the subdomain `<sign-in name>.<base domain>` and the login page's **Domain** field lead to the same choice.

### First sign-in: confirm your email

The first time someone signs in through a connection, Hub has to know which Hub account belongs to them. The provider must send a verified email address (`email_verified` true). An organisation's provider can name any address, so the person proves once that the address is theirs, by one of these:

- arriving through an invitation sent to that address;
- signing in to their existing Hub account that has that address;
- opening a single-use link Hub emails to the address. The link is valid for 30 minutes.

After that, the account is linked to the connection, and later sign-ins go straight in. Deployments that send no email offer only the existing account's sign-in.

The email proof is skipped when the address is on a [verified domain](#verified-domains), or when the person arrives through an invitation the connection's SCIM sent. Application users and owners of another organisation always prove their email, so a provider's administrator cannot take over a privileged account through a sign-in.

If several Hub accounts share the address, Hub does not choose: the person signs in to the account they mean, and that account is linked. If none has it, Hub creates an account (with no password) when the connection lets new people join on sign-in, or when SCIM lists the person. Otherwise the sign-in is refused and the person is asked to request an invitation.

### Membership, teams and the session

- **Membership.** Someone who is not yet a member becomes one on sign-in, active and with **no role of their own**. Their access comes from the synced teams they are in, and from what members and owners assign them in Hub. A suspended or removed membership stays as it is, and sign-in is refused: the organisation's decision stands.
- **Teams.** The groups claim sets the person's membership of this connection's synced teams: they are added to each team whose group ID is in the claim and removed from the others. Teams managed in Hub, and other connections' teams, are never touched. When SCIM knows the person, their SCIM groups decide instead (see [Groups and synced teams](#groups-and-synced-teams)).
- **Two-factor authentication.** Hub does not ask for its own authenticator code: the provider authenticated the person. Set MFA and conditional access at the provider.
- **The session stays in the organisation.** A session started through a connection is bound to the connection's organisation. Switching to another organisation shows **Sign in again**, and the person signs in with that organisation's own method. Password and passkey sessions are not bound. This way, an organisation's provider can reach only what its people hold in that organisation.

## Synced teams

A synced team takes its members from a group at the identity provider. You decide in Hub what the team can do.

1. Open **Organisation settings > Teams** and select **New team**.
2. Choose **Synced from an identity provider**, pick the connection, and enter the **Group id**: the group's ID at the provider (Entra ID: its object ID), not its display name.
3. Select **Create team**, then give the team its organisation and project roles on its **Access** tab.

Members of a synced team only change through the provider: at sign-in or through SCIM. Hub refuses manual member changes on it. A synced team grants its roles to whoever the provider puts in the group, so only owners can give it a role that holds an owner-only permission, and the dialog warns about this.

Without SCIM, team membership is updated only when a person signs in. If the provider sends no groups, or signals that the person has too many groups for the token (Entra ID's group overage, above roughly 200 groups), the person's teams are left as they are. Use SCIM to keep teams current between sign-ins and for large directories.

## SCIM provisioning

SCIM lets the provider push changes to Hub as they happen. Without SCIM, Hub learns about a person only when they sign in, so a person who leaves keeps their access until an owner removes them. With SCIM, deactivating someone at the provider suspends their membership in Hub at once.

SCIM is set up per connection, at the connection's own SCIM endpoint with its own token.

### Set up SCIM

1. On the connection, select **Set up SCIM**. Hub shows the **SCIM endpoint** (`https://<your API>/scim/v2`) and a **SCIM token**.
2. Copy the token now: it is shown only once and stored hashed. **New SCIM token** replaces it and **Remove SCIM** removes it.
3. In your provider's provisioning settings for the Hub application, enter the endpoint as the tenant or base URL and the token as the bearer token or secret token.
4. Map the SCIM `externalId` to the value the connection's **subject claim** carries. Hub finds a provisioned person at sign-in by that value, so the two must match. See [Provider notes](#provider-notes).
5. Assign the people and groups that should have access to the application, turn on group provisioning, and start provisioning.
6. Choose **How SCIM brings people in** on the connection (below).

The connection shows **SCIM since &lt;date&gt;** and its mode. Select **Provisioning** to see what the provider has sent, and when its last request came. Some providers sync only every 40 minutes or so.

Hub implements the SCIM 2.0 `Users` and `Groups` resources (list, read, create, replace, patch and delete), as well as `ServiceProviderConfig`, `ResourceTypes` and `Schemas`.

### How SCIM brings people in

A person SCIM provisions who is active, has an email address and has not yet joined is brought in according to the connection's mode. Everything SCIM does to people who have already joined is the same in every mode (see [Deactivating and removing people](#deactivating-and-removing-people)).

| Mode | When SCIM provisions them | At their first sign-in | Access before they sign in |
| --- | --- | --- | --- |
| **Invitation** (default) | Hub emails them an invitation from the connection. | They select **Continue with &lt;name&gt;** in the invitation and sign in through the provider. | None |
| **First sign-in** | Nobody is emailed; the record waits. | They sign in at the sign-in link, and their account is created or linked. | None |
| **Account** | Hub creates their account and membership and puts them in their synced teams. | One click: the account is already linked. | Their synced teams' access |

**Invitation.** The invitation email and the invitation page offer **Continue with &lt;name&gt;**: signing in through the provider accepts the invitation and proves the email address. Someone with an existing Hub account can choose **I already have an account** instead, sign in, and accept. The invitation never asks for a new password.

**First sign-in.** Use this when you tell your people where to sign in rather than emailing them. Share the sign-in link: a person SCIM lists counts as invited, even when **Let new people join on sign-in** is off. They confirm their email once, unless their address is on a verified domain.

**Account.** Use this when people should have access before they first sign in, or will never act on an email. Hub creates the account (no password, user name the email address, names from SCIM), links it to the connection and makes the person a member with their teams' access. It is available only while the deployment verifies a domain for its identity providers (see [Verified domains](#verified-domains)), and only addresses on a verified domain get an account this way. Hub invites the others instead, and audits each fallback with its reason:

- addresses that are not on a verified domain;
- addresses that several Hub accounts share;
- addresses of an application user or of an owner of another organisation.

When exactly one ordinary account already has the address, it is linked instead of creating a new one.

**Names.** An account Hub created for a person SCIM lists takes the given and family name from SCIM, and follows changes to them. An account that existed before keeps its own name.

**Changing the mode** applies to the people who have not joined yet, and the form says how many people that is before you save. Switching to **Account** creates the accounts of those on a verified domain and withdraws their invitations; the others are invited. Switching to **First sign-in** withdraws the open invitations. Switching to **Invitation** sends them.

### Deactivating and removing people

Once a person has joined through the connection, SCIM acts on them immediately:

- **Deactivate** (`active: false`) suspends their membership, so all their access to the organisation ends at once. **Reactivating** lifts the suspension SCIM made. A suspension someone made in Hub stays: the provider does not lift it.
- **Delete** removes them as removing a member in Hub does: their role assignments, their memberships of teams managed in Hub and of this connection's synced teams, and their link to the connection go. Their account stays, with no link; if Hub created it, it has no password either. Their membership is marked as closed by this connection, so another connection cannot bring them back.
- **Provisioned again** by the same connection, a removed person becomes a member again, active and with no role of their own, as on a first sign-in.
- For someone who has not joined yet, deactivating or deleting withdraws the invitation the connection sent them.

SCIM never deactivates or deletes the organisation's **primary owner** or its **last active owner**. The provider receives `409 Conflict` and nothing changes. SCIM never takes over an existing account, and never creates teams or role assignments.

### Groups and synced teams

The provider's groups are stored per connection, keyed by their external ID. Group display names may repeat, as they do at the providers. A group whose ID is the **Group id** of a synced team sets that team's members, among the people who have joined. Groups without a synced team are kept but change nothing, and a synced team created later is filled from its group at once.

For people SCIM knows, their SCIM groups decide their synced teams, also when they sign in. The token's groups claim is used only for people SCIM does not list.

### The Provisioning panel

Select **Provisioning** on a connection to see the people and groups its SCIM sent. **People** can be filtered by **Needs attention**, **Not joined yet**, **Joined** and **Inactive**:

| State | Meaning |
| --- | --- |
| **Joined** | Member of the organisation. |
| **Invited** | The invitation is open until the date shown. |
| **Joins on sign-in** | Joins the first time they sign in through this connection (mode **First sign-in**). |
| **Invitation expired** | Can still join by signing in. |
| **No email address** | The provider sent no address to invite. They can join by signing in. |
| **Member limit reached** | Your plan takes no more members. They join when the provider next updates them, once there is room. |
| **Deactivated** | Deactivated at the provider: their membership is suspended. |
| **Suspended in Hub** | Suspended by someone in Hub; the provider does not lift it. |
| **Removed in Hub** | Removed by someone in Hub. Invite them again to bring them back. |
| **Inactive** | Deactivated at the provider before they joined. |

**Groups** lists each group with its member count, how many of those members have joined, its group ID (with a copy button) and its synced team. For a group without a team, **Create a synced team** opens the **Teams** tab.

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
- the **Account** provisioning mode is available, and creates accounts for addresses on the domain.

Domains are verified in one of two ways:

- **By the deployment.** A self-hosted deployment whose deployer creates every organisation can list its domains. The **Identity provider** tab then shows **Verified by this deployment** with the domains. This is the only source that enables the **Account** mode.
- **By Microsoft Entra ID, per sign-in.** A token from an Entra ID issuer with the optional claim `xms_edov` set to true says the email's domain is DNS-verified in that tenant. This skips the email proof for that sign-in only. SCIM requests carry no such proof, so it does not enable the **Account** mode.

Hub's cloud verifies no domains, so connections there offer **Invitation** and **First sign-in**.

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

A typical single-tenant setup on Entra ID: `create: deployment`, the organisation's domains in `trustedDomains`, and a connection with subject claim `oid` and SCIM mode **Account**. Everyone Entra ID provisions is a member with their teams' access straight away, and signs in with one click.

## Provider notes

SCIM's `externalId` must be the value of the connection's subject claim. If it is not, sign-in cannot find the people SCIM provisioned. Hub refuses (`400`) a SCIM person whose address the connection already linked under another subject, so a wrong mapping shows up in the provider's provisioning log.

### Microsoft Entra ID

- **Issuer:** `https://login.microsoftonline.com/<Directory (tenant) ID>/v2.0`.
- **Subject claim:** `oid`. Entra ID's SCIM sends each person's object ID as `externalId`, and the `sub` claim is a different, per-application value. New connections with an Entra ID issuer get `oid` by default. If a connection keeps `sub` while SCIM is set up, the connection shows **Subject claim: use oid**.
- **Groups claim:** configure the token to emit group IDs (`groups`). A group's **Group id** in Hub is its object ID. For users in many groups, rely on SCIM for team membership, since the token omits groups beyond the overage limit.
- **Verified domain claim:** to skip the email proof for addresses on domains verified in your tenant, add the optional claim `xms_edov` to the ID token.
- **Provisioning:** in the enterprise application's **Provisioning** settings, enter the **SCIM endpoint** as the tenant URL and the **SCIM token** as the secret token, then assign users and groups. Entra ID provisions on a cycle of about 40 minutes.

### Okta

Use the Okta user ID both as the subject claim (`sub`, the default) and as the SCIM `externalId`. Send group IDs in the groups claim, and use the group's ID as the **Group id** of a synced team.

### Other providers

Any provider with OIDC (code flow with PKCE) works for sign-in, and any SCIM 2.0 client for provisioning, as long as the SCIM `externalId` equals the subject claim and the groups claim carries group IDs.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| **Enabled** cannot be switched on | Set the organisation's sign-in name on the **General** tab first. |
| **Check** fails on the issuer | Enter the issuer exactly as the provider's discovery document states it, without `/.well-known/openid-configuration`. The check lists which step failed. |
| The provider rejects the sign-in redirect | Register the **Redirect URI** from the **Identity provider** tab at the provider, exactly as shown. |
| "Your identity provider has not verified your email address" | The provider sent `email_verified` false or no email. Verify the address at the provider, or map the email claim to one that is verified. |
| A person signs in but is told to ask for an invitation | The connection does not let new people join on sign-in, and SCIM does not list them. Invite them, assign them to the application at the provider, or turn on **Let new people join on sign-in**. |
| A provisioned person is asked to confirm their email, or SCIM changes do not reach them | The SCIM `externalId` is not the subject claim's value. On Entra ID, set the subject claim to `oid`. |
| The provider logs `400` for a SCIM user | The address is already linked under another subject: the same mapping problem as above. |
| The provider logs `409` when deactivating or deleting someone | That person is the organisation's primary owner or its last active owner, whom SCIM never removes. Change the organisation's owners in Hub first if they should leave. |
| A synced team stays empty | The team's **Group id** must be the group's ID at the provider, not its name. Check the **Groups** view of **Provisioning**: its members join the team once they have joined the organisation. |
| **Account** mode is greyed out | The deployment verifies no email domain. See [Configure verified domains](#configure-verified-domains-self-hosted). |
| "Sign in again" when switching organisation | The session was started through an identity provider and stays in its organisation. Sign in to the other organisation with its own method. |
