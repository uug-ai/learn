---
title: "MoQ streaming"
description: "How the Hub streams live video over Media over QUIC, and how device-scoped viewer tokens keep private cameras private."
lead: "How the Hub streams live video over Media over QUIC, and how device-scoped viewer tokens keep private cameras private."
date: 2026-12-28T00:00:00+00:00
lastmod: 2026-12-28T00:00:00+00:00
draft: false
images: []
tags: [MoQ, Live view, Security]
menu:
  hub:
    parent: "hub"
weight: 305
toc: true
---

**MoQ** (Media over QUIC) is one of the live transports behind the Hub's
[Live view](/docs/hub/livestream/) page, alongside WebRTC and HLS. Where
WebRTC connects each browser directly to the Agent, MoQ puts a **relay**
in the middle: the Agent publishes each camera once, and the relay fans
that single broadcast out to every viewer. That makes MoQ a good fit for
low-latency playback at scale and on networks where it is easier to reach
one shared endpoint than to negotiate a peer connection per viewer.

MoQ is an optional transport. An administrator turns it on per deployment
with the `moqEnabled` feature flag; viewers then reach it through the same
**Preview / Live** toggle and transport selector as every other Live tile
on the `/livestream` route. This page explains how the media travels and,
more importantly, how the Hub keeps a **private** camera private on a relay
that any browser on the internet can open a connection to.

> [!NOTE] Feature flags
> MoQ is enabled with `kerberoshub.frontend.features.liveview.moqEnabled`.
> Its relay, Agent and backend prerequisites must also be configured — see
> [Feature flags](/docs/hub/feature-flags#live-view) and
> [Configuration](#configuration) below.

## How the stream reaches your browser

The relay sits on the **media** path; the Hub API does not. The Hub only
tells the browser *which* relay to use and *which* broadcast to subscribe
to. The Agent and the browser then each open their own
[WebTransport](https://developer.mozilla.org/docs/Web/API/WebTransport)
connection to the relay over HTTP/3 and QUIC (UDP), and the media flows
Agent → relay → browser without any peer-to-peer link between them.

{{< rete caption="MoQ media path: the Agent publishes one broadcast to the relay over WebTransport/HTTP/3, and the relay fans it out to every subscribed browser. The Hub only hands the browser the relay URL and the broadcast name; it never carries the media itself." alt="A camera and Agent publish one broadcast to a MoQ relay, which fans it out to a Hub browser; the Hub frontend supplies the relay URL and broadcast name" height="520" >}}
{
  "groups": [
    { "id": "edge",    "label": "Camera site", "x":   0, "y": 20, "w": 320, "h": 470 },
    { "id": "cloud",   "label": "Hub",         "x": 400, "y": 20, "w": 320, "h": 470 },
    { "id": "browser", "label": "Browser",     "x": 800, "y": 20, "w": 320, "h": 470 }
  ],
  "nodes": [
    { "id": "cam",   "kind": "camera",   "x":  40, "y": 215, "w": 170, "h": 120,
      "header": "CAMERA", "title": "IP camera", "subtitle": "RTSP://", "groupId": "edge" },
    { "id": "agent", "kind": "agent",    "x": 220, "y": 215, "w": 180, "h": 120,
      "header": "AGENT", "title": "Agent", "subtitle": "Publish devices/…", "groupId": "edge" },
    { "id": "relay", "kind": "moq",      "x": 480, "y":  90, "w": 160, "h": 120,
      "header": "MOQ", "title": "MoQ relay", "subtitle": "Fan-out over QUIC", "groupId": "cloud" },
    { "id": "hub",   "kind": "hub",      "x": 460, "y": 320, "w": 200, "h": 110,
      "header": "HUB API", "title": "Hub frontend/API", "subtitle": "Relay URL + name", "groupId": "cloud" },
    { "id": "live",  "kind": "frontend", "x": 840, "y": 215, "w": 230, "h": 120,
      "header": "LIVE TILE", "title": "MoQ <video>", "subtitle": "Subscribe devices/…", "groupId": "browser" }
  ],
  "connections": [
    { "from": "cam",   "to": "agent", "fromSide": "right",  "toSide": "left",   "label": "RTSP" },
    { "from": "agent", "to": "relay", "fromSide": "right",  "toSide": "left",   "label": "Publish · QUIC/UDP", "animated": true },
    { "from": "relay", "to": "live",  "fromSide": "right",  "toSide": "left",   "label": "Subscribe · QUIC/UDP", "animated": true },
    { "from": "hub",   "to": "live",  "fromSide": "right",  "toSide": "bottom", "label": "Relay URL + broadcast name", "kind": "dashed" }
  ]
}
{{< /rete >}}

A few consequences follow from this shape:

- **No inbound ports at the edge.** The Agent only makes an *outbound*
  connection to the relay, so MoQ works behind NAT and firewalls just like
  the other Live transports.
- **The media path is UDP, not TCP.** The `https://` relay URL names a
  secure origin, but WebTransport runs over HTTP/3 and QUIC. A browser
  that can load the Hub over TCP 443 has not proven it can reach the relay
  over UDP 443 — that is a separate firewall rule.
- **The Agent publishes on demand.** It only produces a broadcast while a
  viewer is watching, so idle cameras cost nothing. Each camera is
  published as two video-only H.264 broadcasts — a **high** and a **low**
  quality tier — under a per-device name:

  | Quality | Broadcast name |
  |---|---|
  | High | `devices/<device-key>/live.hang` |
  | Low  | `devices/<device-key>/live-low.hang` |

  The `<device-key>` is the Agent's own key — the same identifier the Hub
  uses everywhere else for that camera.

For a side-by-side comparison with WebRTC and HLS, see
[Choose a live-stream transport](/tutorials/hub/moq-vs-hls-vs-webrtc/). To
stand up your own relay, see
[Deploy a MoQ relay on Kubernetes](/tutorials/hub/deploy-moq-relay-kubernetes/).

## The security concept

The relay is a public QUIC endpoint: any browser on the internet can open
a connection to it. That raises an obvious question — if the media path
bypasses the Hub API, what stops a stranger from subscribing to *your*
cameras? The answer is that the relay authorises **every** subscription,
and the Hub decides who is allowed to watch what.

The Hub splits cameras into two classes, each with its own rule.

### Public cameras: an anonymous allow-list

A small set of **demo** cameras is meant to be watched by anyone — they
are the live tiles on the public marketing site. The relay is configured
to grant *anonymous* subscribe access to **exactly those broadcast names
and no others**. An anonymous session can watch a camera on the allow-list
and cannot even *discover* — let alone subscribe to — any camera that is
not on it. Enumerating the relay as an anonymous viewer returns the demo
cameras only.

This is the whole of the anonymous surface: a curated, public allow-list.
Every other camera is private and invisible to an anonymous session.

### Private cameras: short-lived, device-scoped viewer tokens

To watch a **private** camera, the browser must present a signed token
that proves the Hub authorised *this user* to watch *this one device*.
The flow is:

1. **The browser asks the Hub API for a viewer token** for a specific
   device, using its normal Hub session. The Hub API runs the **same
   authorisation check** it uses for every other way of viewing that
   camera — the user must have access to the device and hold the Live view
   permission. An unauthorised request is refused; no token is minted.
2. **The Hub API mints a short-lived, device-scoped JWT.** It is signed
   with **ES384** (ECDSA P-384), lives for only a few minutes, and grants
   subscribe access to **one** broadcast path: that device's
   `devices/<device-key>`. It grants nothing else.
3. **The browser opens the relay with the token** (`?jwt=<token>` on the
   relay URL) and subscribes to the camera.
4. **The relay verifies and scopes the session.** It checks the token's
   signature against its configured public key, then admits a subscribe
   session limited to exactly the device the token names. The token
   *replaces* anonymous access for that session, so it can reach that one
   private camera and nothing else — not the other private cameras, and
   not even the public demo list.

{{< rete caption="Token-gated private viewing: the browser asks the Hub API for a viewer token (authorised by the user's Hub session), receives a short-lived JWT scoped to one device, then opens the relay with ?jwt= and subscribes. The relay verifies the signature against its public key and admits only that device. The Agent publishes to the relay the same way regardless." alt="The browser requests a device-scoped token from the Hub API, then subscribes to the MoQ relay with the token; the relay verifies it and admits only that device, while the Agent publishes to the relay" height="560" >}}
{
  "groups": [
    { "id": "edge",    "label": "Camera site", "x":   0, "y": 20, "w": 300, "h": 520 },
    { "id": "cloud",   "label": "Hub",         "x": 380, "y": 20, "w": 360, "h": 520 },
    { "id": "browser", "label": "Browser",     "x": 820, "y": 20, "w": 320, "h": 520 }
  ],
  "nodes": [
    { "id": "agent", "kind": "agent",    "x":  40, "y": 240, "w": 200, "h": 120,
      "header": "AGENT", "title": "Agent", "subtitle": "Publish devices/<key>", "groupId": "edge" },
    { "id": "api",   "kind": "hub",      "x": 420, "y":  70, "w": 260, "h": 130,
      "header": "HUB API", "title": "Token mint", "subtitle": "Authorise + sign (ES384)", "groupId": "cloud" },
    { "id": "relay", "kind": "moq",      "x": 470, "y": 350, "w": 160, "h": 130,
      "header": "MOQ", "title": "MoQ relay", "subtitle": "Verify + scope", "groupId": "cloud" },
    { "id": "live",  "kind": "frontend", "x": 860, "y": 240, "w": 240, "h": 130,
      "header": "LIVE TILE", "title": "MoQ <video>", "subtitle": "Subscribe one device", "groupId": "browser" }
  ],
  "connections": [
    { "from": "live",  "to": "api",   "fromSide": "top",    "toSide": "right",  "label": "1 · Request token (Hub session)" },
    { "from": "api",   "to": "live",  "fromSide": "right",  "toSide": "top",    "label": "2 · Short-lived device-scoped JWT" },
    { "from": "live",  "to": "relay", "fromSide": "left",   "toSide": "right",  "label": "3 · Subscribe ?jwt=…", "animated": true },
    { "from": "agent", "to": "relay", "fromSide": "right",  "toSide": "left",   "label": "Publish · QUIC/UDP", "animated": true },
    { "from": "relay", "to": "live",  "fromSide": "top",    "toSide": "bottom", "label": "4 · Media (one device)", "animated": true }
  ]
}
{{< /rete >}}

### Why a separate token

The relay is a standalone QUIC service that is *not* reached through the
Hub API, so it cannot see the user's Hub session. The signed token is how
the Hub's authorisation decision travels to the relay in a form the relay
can verify on its own: a self-contained, tamper-evident statement of
"this holder may subscribe to this one device, until this time."

Three properties keep the blast radius small:

- **Asymmetric keys.** The Hub API holds the **private** signing key; the
  relay holds only the matching **public** key. A relay that is
  compromised or misconfigured can *verify* tokens but can never *mint*
  them.
- **Device scope.** A token names exactly one device, so it can never be
  replayed against a different camera.
- **Short lifetime.** Tokens expire after a few minutes, so a leaked token
  stops working almost immediately and the browser simply requests a fresh
  one while a tile stays open.

> [!NOTE] Agents publish, viewers subscribe
> This page describes the **subscriber** (viewer) side, which is what the
> Hub mints today. Publisher authorisation — giving each Agent a
> device-scoped *publish* credential instead of anonymous publish — is a
> separate concern tracked against the relay's hardening guidance.

## Configuration

MoQ touches three components: the **relay** (verifies tokens, serves
media), the **Hub** (mints tokens, points the browser at the relay) and
each **Agent** (publishes). None of the key material below is ever
committed to Git.

### Hub frontend

Enable MoQ and point the browser at the relay through the Hub Helm values:

```yaml {filename="values.yaml"}
kerberoshub:
  frontend:
    features:
      liveview:
        moqEnabled: "true"           # offer MoQ in the transport selector
        liveStreamMode: "moq"        # optional: make MoQ the default Live transport
        hlsEnabled: "true"           # keep an HTTPS/TCP fallback for UDP-blocked networks
        moqRelayUrl: "https://<relay-host>/anon"
        moqBroadcastPrefix: "devices"
```

### Hub API — the signing key

The Hub API signs viewer tokens with a **private** JWK (EC P-384 / ES384),
supplied out-of-band as a Kubernetes Secret and read from the
`MOQ_SIGNING_JWK` environment variable. The Secret is referenced with
`optional: true`, so the Hub API boots normally and simply returns `501`
from the token endpoint until the key is present — token minting is dormant,
not broken, when the key is absent.

```yaml
env:
  - name: MOQ_SIGNING_JWK
    valueFrom:
      secretKeyRef:
        name: kerberoshub-moq-signing
        key: MOQ_SIGNING_JWK
        optional: true
```

### Relay — the verification key

The relay is configured with the **public** half of that same keypair as
its JWT verification key (`[auth] key`). Publishers and public viewers keep
using the anonymous route; private viewers present a token the relay checks
against this key. Keep the two halves in step: the relay's public key must
match whatever private key the Hub API signs with, or every token is
rejected.

### Agent

Each Agent publishes to the relay. These variables belong on the durable
Agent Deployment (Factory does not emit them automatically):

```yaml
env:
  - name: AGENT_LIVE_MOQ_ENABLED
    value: "true"
  - name: AGENT_LIVE_MOQ_URL
    value: "https://<relay-host>/anon"
  - name: AGENT_LIVE_MOQ_BROADCAST_PREFIX
    value: "devices"
```

The MoQ publisher needs an **H.264** camera stream; an H.265-only source
connects but publishes no playable media. MoQ live view is video-only, so
use WebRTC when two-way talk is required.

## Permissions & roles

Watching a camera over MoQ requires the same access as watching it over any
other transport: the user needs the **Live view** permission and access to
the device. That check is enforced where the token is minted — the Hub API
will not issue a viewer token for a device the user may not see — so the
per-role rules on the [roles](/docs/hub/roles) page apply unchanged. The
relay never widens access beyond what the token already grants.

## Troubleshooting

| Symptom | Check |
|---|---|
| A private camera tile stays black | Confirm the camera is actually publishing MoQ (H.264 input, Agent online). A valid token for a camera that is not publishing has nothing to play. |
| Every private camera fails, demo cameras still play | The Hub API token endpoint is returning `501` (signing key not configured) or `403` (not authorised). Confirm the `kerberoshub-moq-signing` Secret exists and the Hub API rolled after it was created. |
| Tokens are rejected right after a key change | The relay's public key and the Hub API's private key are out of step. Install the matching halves of a single keypair and restart the relay. |
| MoQ never appears in the selector | `moqEnabled` is not set, or the relay URL/prefix is missing from the frontend values. |
| Tile connects over the Hub but never plays | The browser cannot reach the relay over **UDP 443** (HTTP/3). A working Hub UI over TCP does not prove the UDP path; keep HLS enabled as a fallback. |

For the Live view page and its WebRTC and HLS transports, see
[Live view](/docs/hub/livestream/). For the transport trade-offs, read
[Choose a live-stream transport](/tutorials/hub/moq-vs-hls-vs-webrtc/); to
run your own relay, see
[Deploy a MoQ relay on Kubernetes](/tutorials/hub/deploy-moq-relay-kubernetes/).
