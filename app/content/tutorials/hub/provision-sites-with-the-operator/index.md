---
title: 'Manage Hub sites and groups from Kubernetes'
description: 'Install the operator, give it a scoped Hub access token, and create, change and delete Hub sites and groups from Kubernetes manifests, for example from gitops with Argo CD.'
date: '2026-12-17'
author:
  name: 'Cedric Verstraeten'
  url: 'https://github.com/cedricve'
  avatar: 'https://github.com/cedricve.png?size=72'
images: ['social.png']
weight: 10
toc: true
product: 'Hub'
level: 'Intermediate'
duration: '20 min'
tags: ['Kubernetes', 'Operator', 'GitOps', 'Sites', 'Groups']
illustration: 'tutorial-hub-operator'
---

{{< tutorial-byline >}}

{{< tutorial-header alt="A SITE.YAML manifest is wired to an operator node on a Kubernetes cluster, which is wired to the Hub building, which lights a new pin on a map of sites." >}}

When you manage many Hub accounts or many locations, clicking sites and groups together in the UI does not scale and leaves no record of who changed what. The open-source [operator](https://github.com/uug-ai/operator) lets you describe Hub **sites** and **groups** as Kubernetes resources instead. You write a manifest, commit it to your gitops repository, and the operator makes sure the site or group exists in Hub through the hub-api, keeps it as the manifest says, and deletes it when you remove the file.

{{< tutorial-meta time="~20 min" level="Intermediate" stack="Kubernetes · kubectl · Hub" prerequisites="A Kubernetes cluster, kubectl, and an owner account in Hub" >}}

{{< tutorial-panel tone="brand" icon="check-circle" title="What you'll do" >}}
By the end of this tutorial you will have:

- The operator running in your cluster
- A Hub access token that can only manage sites and groups, stored in a Kubernetes Secret
- A site in Hub, created from a manifest
- Changed that site by changing the manifest, and seen a change made in the Hub UI put back
- Deleted the site by deleting the manifest
- The same flow driven from a gitops repository with Argo CD
{{< /tutorial-panel >}}

## Before you start

You need:

- A Kubernetes cluster (1.30 or later) and `kubectl` with rights to install CRDs and cluster roles.
- An **owner** account in Hub. Only owners can create access tokens.
- A Hub that offers the **Sites** and **Groups** scopes when you create an access token (`sites.*` and `groups.*`). Hubs updated before December 2026 do not offer them yet.
- Outbound HTTPS from the cluster to your hub-api, for example `https://api.cloud.kerberos.io`.

## How it works

```
gitops repo ──Argo CD──▶ Site / Group resource ──operator──▶ hub-api ──▶ Hub
                              │                                   ▲
                              └── hubRef ──▶ Secret (url, token) ─┘
```

- Every `Site` or `Group` names a Secret in its namespace that holds the hub-api `url` and an access `token`. **The token decides the organisation and project** the object is created in, so one operator can serve any number of Hub accounts.
- The operator looks for its object in Hub by the id it recorded, or else by name. A Hub object that already has the manifest's name is **taken over**, not duplicated.
- It owns the name, description, initials, color and address. It never touches the devices, floor plans, or the links between sites and groups.
- Every 10 minutes it compares again. A change to an owned field made in the Hub UI is put back, and an object deleted in Hub is created again.
- Deleting the resource deletes the Hub object, unless you set `deletionPolicy: Retain`.

## Step 1: Install the operator

Install the CRDs, the operator and its permissions from the release:

```sh
kubectl apply -k "https://github.com/uug-ai/operator/config/default?ref=v0.1.1"
kubectl -n operator-system rollout status deploy/operator
```

This creates the `sites.hub.uug.ai` and `groups.hub.uug.ai` resource types, and runs the operator in the `operator-system` namespace. Its cluster role can read and update sites and groups. It **cannot read any Secret**: in the next step you allow it to read exactly one.

{{< callout type="info" >}}
The image `ghcr.io/uug-ai/operator` is hardened (a static binary on an empty base, non-root, read-only), signed with cosign, and built for amd64 and arm64.
{{< /callout >}}

## Step 2: Create an access token

Create a token the operator acts with. Give it the smallest set of scopes it needs.

1. Sign in to Hub as an **owner**, and switch to the workspace (project) the sites should belong to.
2. Open **Profile > Access tokens** and create a token (see [Create an access token](/docs/hub/mcp/#create-an-access-token) and [access token scopes](/docs/hub/roles/#scopes-you-can-grant)).
3. Name it after where it is used, for example `operator (production gitops)`.
4. Select these scopes, and nothing else:
   - `sites.read`, `sites.create`, `sites.update`, `sites.delete`
   - `groups.read`, `groups.create`, `groups.update`, `groups.delete`
5. Choose an expiry date that matches how you rotate secrets, and copy the token. Hub shows it only once.

## Step 3: Store the token in a Secret

Create a namespace for your Hub objects, and put the hub-api URL and the token in a Secret there. Keep the token out of Git: create the Secret with `kubectl`, Sealed Secrets or External Secrets.

```bash
kubectl create namespace hub-objects

read -r -s -p "Hub access token: " HUB_ACCESS_TOKEN; echo
kubectl -n hub-objects create secret generic hub \
  --from-literal=url=https://api.cloud.kerberos.io \
  --from-literal=token="$HUB_ACCESS_TOKEN"
unset HUB_ACCESS_TOKEN
```

The `url` must use `https`. Plain `http` is accepted only for a service inside the cluster (`*.svc`) or for localhost.

Now let the operator read that one Secret, and nothing else:

```yaml
# hub-credentials-access.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: operator-hub-credentials
  namespace: hub-objects
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["hub"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: operator-hub-credentials
  namespace: hub-objects
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: operator-hub-credentials
subjects:
  - kind: ServiceAccount
    name: operator
    namespace: operator-system
```

```sh
kubectl apply -f hub-credentials-access.yaml
```

## Step 4: Create a site

Describe the site:

```yaml
# site-gent.yaml
apiVersion: hub.uug.ai/v1alpha1
kind: Site
metadata:
  name: gent
  namespace: hub-objects
spec:
  hubRef:
    secretName: hub        # the Secret from step 3
  name: Gent               # the name in Hub, unique within the project
  description: Head office
  initials: GE
  color: "#1f6feb"
  address:
    formattedAddress: Bijlokehof 11, 9000 Gent, Belgium
    street: Bijlokehof
    streetNumber: "11"
    postalCode: "9000"
    city: Gent
    country: Belgium
    countryShort: BE
    latitude: "51.0479"
    longitude: "3.7176"
```

Apply it and watch the status:

```console
$ kubectl apply -f site-gent.yaml
site.hub.uug.ai/gent created

$ kubectl -n hub-objects get sites
NAME   HUB NAME   HUB ID                     READY   AGE
gent   Gent       6b2387dd1d75fda2495fe5e3   True    5s
```

`READY` is `True` and `HUB ID` holds the site's id in Hub. Open **Sites** in Hub: the site is there, with its badge and a pin on the map.

## Step 5: Change the site

Change the manifest, for example the description and the color. In `site-gent.yaml`:

```yaml
  description: Head office and warehouse
  color: "#d29922"
```

Apply it again:

```sh
kubectl apply -f site-gent.yaml
```

Within a second or two the site in Hub shows the new description and color. It is the same site, with the same id: the operator updates it in place. Always change the file, not the live resource: a `kubectl edit` or `kubectl patch` is undone the next time the file is applied or Argo CD syncs.

Now try to change the description **in the Hub UI**. Within 10 minutes the operator puts back the description from the manifest. The manifest is the source of truth for the fields the operator owns. Devices you add to the site in Hub stay.

{{< callout type="info" >}}
To make the operator compare more often, start it with `--resync-period=2m`. Every compare lists the project's sites through the hub-api once.
{{< /callout >}}

## Step 6: Delete the site

```sh
kubectl delete -f site-gent.yaml
```

The resource stays until the operator has deleted the site in Hub (a *finalizer* holds it), then it disappears. To remove a resource **without** deleting the Hub object, set `deletionPolicy: Retain` first.

## Groups

A `Group` has the same fields:

```yaml
apiVersion: hub.uug.ai/v1alpha1
kind: Group
metadata:
  name: entrances
  namespace: hub-objects
spec:
  hubRef:
    secretName: hub
  name: Entrances
  description: Every camera that watches a door
  initials: EN
  color: "#d29922"
```

The devices and sites you assign to the group in Hub are kept when the operator updates it.

## Manage it from gitops with Argo CD

The real benefit comes when the manifests live in Git. Point an Argo CD Application at the folder with your Site and Group files:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: hub-objects
  namespace: argocd
spec:
  project: default
  destination:
    name: in-cluster
    namespace: hub-objects
  source:
    repoURL: https://github.com/your-org/gitops
    targetRevision: main
    path: hub-objects
  syncPolicy:
    automated:
      prune: true      # removing a file deletes the Hub object
      selfHeal: true
    syncOptions:
      - SkipDryRunOnMissingResource=true
```

From then on, everything goes through a pull request:

| You want to | In Git |
| --- | --- |
| Create a site | Add `site-<name>.yaml` |
| Change a site | Edit its file |
| Delete a site | Delete its file (with `prune: true`) |

The pull request is your review and your audit log. In our test on staging, each merged pull request reached Hub within seconds of Argo CD syncing it.

## Troubleshooting

`kubectl describe site <name>` shows the `Ready` condition with a reason and a message:

| Reason | What it means | What to do |
| --- | --- | --- |
| `Provisioned` | The Hub object matches the manifest. | Nothing. |
| `CredentialsUnavailable` | The Secret is missing, lacks `url` or `token`, or the operator may not read it. | Create the Secret, or apply the Role and RoleBinding from step 3. |
| `HubRefused` | The hub-api refused the call, for example a missing scope or an expired token. | Read the message; check the token's scopes and expiry. |
| `HubUnavailable` | The hub-api could not be reached. | Check the `url` and the cluster's outbound network. The operator retries. |
| `NameTaken` | You renamed the object to a name another object in the project already has. | Pick another name, or rename or remove the other object. |
| `AlreadyManaged` | Another resource already manages this Hub object. | Keep one resource per Hub object. Deleting the refused one leaves the object alone. |

Some fields cannot be changed after creation. `hubRef.secretName` is fixed, because the object belongs to the Hub and project that Secret points to. To rotate the token, change it **inside** the Secret.

## Limits

- **Groups are replaced as a whole.** The hub-api has no partial update for groups. A device added to a group in the Hub UI in the very same instant as an operator update can be lost.
- **Deleting a whole namespace.** Kubernetes may delete the Secret before the operator has deleted the Hub objects, which then cannot finish deleting. Delete the Site and Group resources first, or set `deletionPolicy: Retain`.
- **Access tokens** cannot be managed yet. The hub-api only lets a signed-in person create them.

## Next steps

- Read the [operator README](https://github.com/uug-ai/operator) for every field.
- See how [floor plans](/docs/hub/floor-plans/) and [maps](/docs/hub/maps/) build on the sites you create.
