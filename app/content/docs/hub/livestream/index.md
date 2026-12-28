---
title: "Live view"
description: "Watch your devices in real time from the Hub."
lead: "Watch your devices in real time from the Hub."
date: 2020-10-06T08:49:31+00:00
lastmod: 2026-12-28T00:00:00+00:00
draft: false
images: []
tags: [Live view, MoQ]
menu:
  hub:
    parent: "hub"
weight: 304
toc: true
podcast: hub-livestream
connects:
  - page: /docs/agent/connect-to-hub
    why: The Hub, MQTT and STUN/TURN settings live view depends on.
---

The **Live view** page in the Hub streams the cameras connected to
your account directly in the browser. It is the page you land on most
often during day-to-day monitoring: every [connected Agent](/docs/agent/connect-to-hub) shows up as a
tile, every tile streams its camera at the resolution your subscription
allows, and a handful of controls let you talk back, switch quality,
filter by site and pop a stream out to fullscreen.

The page is reachable from the main sidebar under **Live view** and
serves the route `/livestream`.

> [!NOTE] Feature flags
> HLS and MoQ are optional Live transports. Use `kerberoshub.frontend.features.liveview.hlsEnabled` and `.moqEnabled` to offer them in the frontend; their relay, Agent, and backend prerequisites must also be configured. See [Feature flags](/docs/hub/feature-flags#live-view).

{{< figure src="hub-livestream-overview.png" alt="The Live view page showing every connected device in a grid." caption="The Live view page lists every connected device in a grid. Each tile streams its camera live in either SD (MQTT/JPEG) or HD quality, where HD is delivered over WebRTC or HLS depending on how your Hub is configured." class="stretch">}}

## How the streams reach your browser

The Hub never asks you to open ports on the network where your
cameras live. Every tile exposes the same Preview/Live toggle, and the
mode you pick selects how the video reaches the browser:

- **Preview — MQTT snapshots.** The Agent encodes a low-resolution JPEG
  and publishes it over MQTT (TCP). The browser subscribes over secure
  WebSockets (WSS), so no port forwarding is required.
- **Live — WebRTC** *(default).* The full-resolution video is sent over
  WebRTC. NAT traversal is handled by the STUN/TURN infrastructure
  shipped with the Hub, so again no inbound ports need to be opened.
  This is the lowest-latency option and the only one that supports
  two-way talk.
- **Live — HLS** *(firewall-friendly alternative).* The full-resolution
  video is packaged as a rolling HLS playlist (fMP4/CMAF segments) that
  the Agent pushes to the Hub; the browser plays it back over plain
  HTTPS. There is no peer-to-peer connection, no UDP and no STUN/TURN,
  so it works through even the strictest proxies — at the cost of a few
  seconds of extra latency compared with WebRTC.
- **Live — MoQ** *(low-latency and scalable).* The full-resolution video
  is published once to a Media-over-QUIC relay, which fans it out to every
  viewer over QUIC (HTTP/3). It approaches WebRTC's latency while scaling
  like HLS, and — unlike WebRTC — needs no STUN/TURN. Access to private
  cameras is gated by short-lived viewer tokens; see
  [Live over MoQ](#live-over-moq) and
  [Securing live view over MoQ](#securing-live-view-over-moq).

Which transport backs the **Live** mode by default is a deployment-wide
choice: an administrator sets it once on the hub-frontend (see
[Live over HLS](#live-over-hls) below). When HLS is also offered, viewers
can switch an individual stream between the transports. The Preview/Live
toggle itself behaves identically either way — when you flip a tile from
Preview to Live, only the underlying stream component changes; the rest
of the UI (camera name, controls, badges) stays in place.

{{< rete caption="The building blocks behind Live view. The Agent publishes to the MQTT broker, streams live media over WebRTC (with TURN as a relay fallback) or HLS, or publishes to a MoQ relay that fans it out over QUIC, and the browser frontend plays back whichever transport the deployment is configured for." alt="Building-block overview of Live view: the Agent feeds the MQTT broker, WebRTC, TURN, HLS and a MoQ relay, all consumed by the browser frontend" height="760" >}}
{
  "groups": [],
  "nodes": [
    { "id": "agent",    "kind": "agent",    "x":  40, "y": 320, "w": 200, "h": 120,
      "header": "AGENT", "title": "Agent", "subtitle": "Capture & publish" },
    { "id": "mqtt",     "kind": "mqtt",     "x": 460, "y":  40, "w": 200, "h": 100,
      "header": "MQTT", "title": "MQTT broker", "subtitle": "Signalling" },
    { "id": "webrtc",   "kind": "webrtc",   "x": 460, "y": 190, "w": 200, "h": 100,
      "header": "WEBRTC", "title": "WebRTC", "subtitle": "P2P media" },
    { "id": "turn",     "kind": "turn",     "x": 460, "y": 340, "w": 200, "h": 100,
      "header": "TURN", "title": "STUN / TURN", "subtitle": "Relay fallback" },
    { "id": "hls",      "kind": "hls",      "x": 460, "y": 490, "w": 200, "h": 100,
      "header": "HLS", "title": "HLS", "subtitle": "HTTPS segments" },
    { "id": "moq",      "kind": "moq",      "x": 460, "y": 640, "w": 200, "h": 100,
      "header": "MOQ", "title": "MoQ relay", "subtitle": "QUIC fan-out" },
    { "id": "frontend", "kind": "frontend", "x": 880, "y": 320, "w": 200, "h": 120,
      "header": "FRONTEND", "title": "Browser app", "subtitle": "Live view UI" }
  ],
  "connections": [
    { "from": "agent",  "to": "mqtt",     "fromSide": "top",    "toSide": "left" },
    { "from": "agent",  "to": "webrtc",   "fromSide": "right",  "toSide": "left" },
    { "from": "agent",  "to": "hls",      "fromSide": "bottom", "toSide": "left" },
    { "from": "agent",  "to": "moq",      "fromSide": "bottom", "toSide": "left" },
    { "from": "webrtc", "to": "turn",     "fromSide": "bottom", "toSide": "top" },
    { "from": "mqtt",   "to": "frontend", "fromSide": "right",  "toSide": "top" },
    { "from": "webrtc", "to": "frontend", "fromSide": "right",  "toSide": "left" },
    { "from": "hls",    "to": "frontend", "fromSide": "right",  "toSide": "bottom" },
    { "from": "moq",    "to": "frontend", "fromSide": "right",  "toSide": "bottom" }
  ]
}
{{< /rete >}}

All three paths share one rule: the camera network never needs an
inbound port. The Agent only ever makes outbound connections — to the
MQTT broker, to its WebRTC peer (or the TURN relay) and to the Hub API —
so Live view works behind NAT and restrictive firewalls. Each mechanism
is broken down below.

### Preview — MQTT snapshots

Preview is the default, always-available mode and the lightest on
bandwidth. The Agent encodes a low-resolution JPEG of each camera and
publishes it to the MQTT broker over an outbound TCP connection; the
browser subscribes to the same topic over secure WebSockets (WSS) and
swaps the image as new snapshots arrive. There is no media session to
negotiate, no UDP and no peer connection — just a periodic still image —
so Preview works on every plan and through virtually any firewall. It is
also the mode the grid falls back to whenever Live is unavailable or your
subscription does not include the HD transports.

{{< rete caption="Preview: the Agent encodes low-resolution JPEG snapshots and publishes them to the MQTT broker over TCP; the browser subscribes over secure WebSockets (WSS) and swaps the image as new frames arrive. No media session, no UDP and no peer connection." alt="Preview transport: the Agent publishes JPEG snapshots to the MQTT broker over TCP and the browser subscribes over secure WebSockets" height="500" >}}
{
  "groups": [
    { "id": "edge",    "label": "On-premise site", "x":    0, "y":  20, "w": 460, "h": 420 },
    { "id": "cloud",   "label": "Hub",             "x":  560, "y":  20, "w": 320, "h": 420 },
    { "id": "browser", "label": "Browser",         "x":  980, "y":  20, "w": 320, "h": 420 }
  ],
  "nodes": [
    { "id": "cam",     "kind": "camera",   "x":  40, "y": 175, "w": 180, "h": 130,
      "header": "CAMERA", "title": "IP camera", "subtitle": "RTSP://" },
    { "id": "agent",   "kind": "agent",    "x": 240, "y": 180, "w": 200, "h": 130,
      "header": "AGENT", "title": "Agent", "subtitle": "Encode JPEG snapshots" },
    { "id": "mqtt",    "kind": "mqtt",     "x": 600, "y": 180, "w": 240, "h": 130,
      "header": "MQTT",  "title": "MQTT broker", "subtitle": "Snapshot topic" },
    { "id": "preview", "kind": "pipeline", "x": 1020, "y": 180, "w": 240, "h": 130,
      "header": "PREVIEW TILE", "title": "JPEG <img>", "subtitle": "Low-res snapshots" }
  ],
  "connections": [
    { "from": "cam",   "to": "agent",   "fromSide": "right", "toSide": "left", "label": "RTSP" },
    { "from": "agent", "to": "mqtt",    "fromSide": "right", "toSide": "left", "label": "Publish JPEG (TCP)" },
    { "from": "mqtt",  "to": "preview", "fromSide": "right", "toSide": "left", "label": "Subscribe (WSS)" }
  ]
}
{{< /rete >}}

### Live over WebRTC

WebRTC is the default Live transport and the lowest-latency option. The
Agent and the browser use the MQTT broker as a signalling channel to
exchange SDP offers and ICE candidates, after which the full-resolution
media flows **peer-to-peer** between them. When a direct peer connection
cannot be established (symmetric NAT, restrictive firewalls), the media
is automatically relayed through the Kerberos-hosted TURN servers. WebRTC
is also the only mode that carries a back-channel for two-way **talk**.
To run your own TURN server instead, follow
[Set up WebRTC live view with TURN](/tutorials/hub/setup-webrtc-turn/).

{{< rete caption="Live over WebRTC: the Agent and browser exchange SDP/ICE through the MQTT broker, then stream media peer-to-peer. A Kerberos-hosted TURN server relays the media only when a direct connection cannot be established." alt="WebRTC live transport: SDP/ICE signalling over MQTT, peer-to-peer media, and a TURN relay used only as a fallback" height="600" >}}
{
  "groups": [
    { "id": "edge",    "label": "On-premise site", "x":    0, "y":  20, "w": 460, "h": 560 },
    { "id": "cloud",   "label": "Hub",             "x":  560, "y":  20, "w": 320, "h": 560 },
    { "id": "browser", "label": "Browser",         "x":  980, "y":  20, "w": 320, "h": 560 }
  ],
  "nodes": [
    { "id": "cam",   "kind": "camera",   "x":  40, "y": 240, "w": 180, "h": 130,
      "header": "CAMERA", "title": "IP camera", "subtitle": "RTSP://" },
    { "id": "agent", "kind": "agent",    "x": 240, "y": 245, "w": 200, "h": 130,
      "header": "AGENT", "title": "Agent", "subtitle": "Capture and publish" },
    { "id": "mqtt",  "kind": "mqtt",     "x": 600, "y":  70, "w": 240, "h": 130,
      "header": "MQTT",  "title": "MQTT broker", "subtitle": "SDP/ICE signalling" },
    { "id": "turn",  "kind": "turn",     "x": 600, "y": 410, "w": 240, "h": 130,
      "header": "STUN / TURN", "title": "WebRTC relay", "subtitle": "Used only when direct fails" },
    { "id": "live",  "kind": "pipeline", "x": 1020, "y": 245, "w": 240, "h": 130,
      "header": "LIVE TILE", "title": "WebRTC <video>", "subtitle": "Full-resolution media" }
  ],
  "connections": [
    { "from": "cam",   "to": "agent", "fromSide": "right",  "toSide": "left",   "label": "RTSP" },

    { "from": "agent", "to": "mqtt",  "fromSide": "top",    "toSide": "left",   "label": "SDP/ICE signalling" },
    { "from": "mqtt",  "to": "live",  "fromSide": "bottom", "toSide": "top",    "label": "Signalling" },

    { "from": "agent", "to": "live",  "fromSide": "right",  "toSide": "left",   "label": "Direct media (WebRTC P2P)" },

    { "from": "agent", "to": "turn",  "fromSide": "bottom", "toSide": "left",   "label": "Relay", "kind": "dashed" },
    { "from": "turn",  "to": "live",  "fromSide": "right",  "toSide": "bottom", "label": "Relay", "kind": "dashed" }
  ]
}
{{< /rete >}}

### Live over HLS

For deployments where WebRTC is impractical — locked-down corporate
proxies that block UDP, environments without reachable STUN/TURN, or
simply a preference for a single HTTPS delivery path — the **Live** mode
can be served over **HLS** instead of WebRTC. Playback is then plain
HTTPS through the Hub: no peer-to-peer connection, no UDP and no TURN
relay.

HLS is enabled per deployment by setting the `featureLiveStreamMode`
environment variable on the hub-frontend to `hls` (the default is
`webrtc`). The change is transparent to the operator: the Preview/Live
toggle, the badges and the grid all look and behave exactly the same —
only the transport behind the **Live** tile differs.

By default both transports are offered: a per-stream dropdown lets a
viewer switch between WebRTC and HLS at runtime. To remove HLS entirely —
hiding the option from the UI and forcing every Live tile onto WebRTC —
set `featureHlsEnabled` to `false` (the default is `true`). This overrides
`featureLiveStreamMode`, so a stale `hls` default can never bring HLS back.

Under the hood the HLS path is still driven over MQTT, exactly like the
Preview and WebRTC modes:

1. While a Live tile is on screen it periodically publishes a
   `request-hls-stream` keepalive to the Agent. The Agent only produces
   and ships the live stream while at least one viewer is asking, so idle
   cameras cost nothing.
2. Once the Agent's first segment has landed at the Hub it announces
   `receive-hls-ready` over MQTT with a session id.
3. The browser then loads the rolling playlist
   (`/storage/live/{device}/{session}/index.m3u8`) into the player and
   keeps pulling new fMP4/CMAF segments over HTTPS. Every playlist and
   segment request carries the viewer's bearer token and is only served
   to users who own the device.

{{< rete caption="Live over HLS: the browser heartbeats a keepalive to the Agent through the MQTT broker (request-hls-stream) and the Agent announces readiness back the same way (receive-hls-ready). Only then does the Agent push fMP4/CMAF segments to the Hub API, which serves the authenticated rolling playlist to the browser over HTTPS — MQTT never carries the media itself." alt="HLS live transport: the browser keepalives the Agent through the MQTT broker and the Agent announces readiness back through it, while media segments flow from the Agent to the Hub API and on to the browser over HTTPS" height="600" >}}
{
  "groups": [
    { "id": "edge",    "label": "On-premise site", "x":    0, "y":  20, "w": 460, "h": 560 },
    { "id": "cloud",   "label": "Hub",             "x":  560, "y":  20, "w": 320, "h": 560 },
    { "id": "browser", "label": "Browser",         "x":  980, "y":  20, "w": 320, "h": 560 }
  ],
  "nodes": [
    { "id": "cam",   "kind": "camera",   "x":  40, "y": 240, "w": 180, "h": 130,
      "header": "CAMERA", "title": "IP camera", "subtitle": "RTSP://" },
    { "id": "agent", "kind": "agent",    "x": 240, "y": 245, "w": 200, "h": 130,
      "header": "AGENT", "title": "Agent", "subtitle": "Capture and package HLS" },
    { "id": "mqtt",  "kind": "mqtt",     "x": 600, "y":  70, "w": 240, "h": 130,
      "header": "MQTT",  "title": "MQTT broker", "subtitle": "Heartbeat relay" },
    { "id": "api",   "kind": "hub",      "x": 600, "y": 410, "w": 240, "h": 130,
      "header": "HUB API", "title": "Segment store", "subtitle": "Serves the playlist" },
    { "id": "live",  "kind": "pipeline", "x": 1020, "y": 245, "w": 240, "h": 130,
      "header": "LIVE TILE", "title": "HLS <video>", "subtitle": "HTTPS playback" }
  ],
  "connections": [
    { "from": "cam",   "to": "agent", "fromSide": "right",  "toSide": "left",   "label": "RTSP" },

    { "from": "live",  "to": "mqtt",  "fromSide": "left",   "toSide": "right",  "label": "Keepalive" },
    { "from": "mqtt",  "to": "agent", "fromSide": "bottom", "toSide": "right",  "label": "request-hls-stream" },
    { "from": "agent", "to": "mqtt",  "fromSide": "top",    "toSide": "left",   "label": "receive-hls-ready" },
    { "from": "mqtt",  "to": "live",  "fromSide": "top",    "toSide": "top",    "label": "Ready" },

    { "from": "agent", "to": "api",   "fromSide": "bottom", "toSide": "left",   "label": "Push segments (HTTPS)" },
    { "from": "api",   "to": "live",  "fromSide": "right",  "toSide": "bottom", "label": "Playlist + segments (HTTPS)" }
  ]
}
{{< /rete >}}

Because the media is segmented rather than streamed peer-to-peer, HLS
adds a few seconds of latency compared with WebRTC. Two-way **talk** is
not available in HLS mode (it relies on the WebRTC back-channel), and the
live statistics shown when you hover the blinking dot are reduced to
resolution, bitrate and codec. Everything else — mute, fullscreen, PTZ
and the status badges — works identically.
[Set up HLS live view](/tutorials/hub/setup-hls-live-view/) walks through the
Hub, Agent and network configuration, and
[Choose a live-stream transport](/tutorials/hub/moq-vs-hls-vs-webrtc/)
compares HLS with WebRTC and MoQ.

### Live over MoQ

**Media over QUIC (MoQ)** is a newer Live transport that aims for
WebRTC-class latency with HLS-class scalability. Instead of negotiating a
peer-to-peer session or pulling rolling HTTPS segments, the Agent
publishes its live video once as a **broadcast** to a **MoQ relay**, and
every browser that wants to watch **subscribes** to that broadcast from
the relay. The relay fans a single published stream out to all viewers,
so a camera is encoded and uploaded once no matter how many people are
watching it.

Like the other transports, MoQ needs no inbound port on the camera
network. The Agent opens a single **outbound** QUIC/WebTransport
connection to the relay and pushes media over it; the browser likewise
connects outbound to the relay over QUIC (HTTP/3). MoQ therefore works
through any firewall that allows outbound HTTPS/QUIC, and — unlike
WebRTC — it needs no STUN/TURN infrastructure.

Each camera is published under a stable broadcast name derived from its
device key (`devices/<device-key>/live.hang`). The Agent publishes two
quality tiers — a full-resolution and a low-resolution broadcast — so a
viewer can fall back to the lighter tier when bandwidth is tight.

{{< rete caption="Live over MoQ: the Agent publishes its camera once to the MoQ relay over an outbound QUIC/WebTransport connection, and the browser subscribes to that broadcast from the relay over QUIC. The relay fans one published stream out to every viewer — no inbound ports, no STUN/TURN." alt="MoQ live transport: the Agent publishes a broadcast to the MoQ relay over QUIC and the browser subscribes to it from the relay over QUIC" height="500" >}}
{
  "groups": [
    { "id": "edge",    "label": "On-premise site", "x":    0, "y":  20, "w": 460, "h": 420 },
    { "id": "relay",   "label": "MoQ relay",        "x":  560, "y":  20, "w": 320, "h": 420 },
    { "id": "browser", "label": "Browser",          "x":  980, "y":  20, "w": 320, "h": 420 }
  ],
  "nodes": [
    { "id": "cam",   "kind": "camera",   "x":  40, "y": 175, "w": 180, "h": 130,
      "header": "CAMERA", "title": "IP camera", "subtitle": "RTSP://" },
    { "id": "agent", "kind": "agent",    "x": 240, "y": 180, "w": 200, "h": 130,
      "header": "AGENT", "title": "Agent", "subtitle": "Publish broadcast" },
    { "id": "relay", "kind": "moq",      "x": 600, "y": 180, "w": 240, "h": 130,
      "header": "MOQ RELAY", "title": "Broadcast fan-out", "subtitle": "Publish / subscribe over QUIC" },
    { "id": "live",  "kind": "pipeline", "x": 1020, "y": 180, "w": 240, "h": 130,
      "header": "LIVE TILE", "title": "MoQ <video>", "subtitle": "QUIC subscribe" }
  ],
  "connections": [
    { "from": "cam",   "to": "agent", "fromSide": "right", "toSide": "left", "label": "RTSP" },
    { "from": "agent", "to": "relay", "fromSide": "right", "toSide": "left", "label": "Publish (QUIC)" },
    { "from": "relay", "to": "live",  "fromSide": "right", "toSide": "left", "label": "Subscribe (QUIC)" }
  ]
}
{{< /rete >}}

MoQ is enabled per deployment with
`kerberoshub.frontend.features.liveview.moqEnabled` plus the relay URL the
Agent publishes to (see [Feature flags](/docs/hub/feature-flags#live-view)).
To stand up your own relay, follow
[Deploy a MoQ relay on Kubernetes](/tutorials/hub/deploy-moq-relay-kubernetes/).

## Securing live view over MoQ

Because the MoQ relay is a shared service that browsers connect to
**directly**, access has to be enforced at the relay itself: a viewer must
only ever be able to watch the cameras they are allowed to see. MoQ live
view does this by authorising every relay session **per broadcast**, and
by handing browsers **short-lived, single-camera viewer tokens** minted by
the Hub.

### What the relay exposes

The relay authorises each session by the broadcast path it asks for, and
it only *announces* (makes discoverable) and serves the broadcasts a
session is entitled to. There are two levels of access:

- **Public broadcasts.** A deployment can choose to expose a small,
  explicit set of broadcasts to anonymous viewers — for example a handful
  of public demo cameras on a marketing site. That anonymous grant is
  scoped to exactly those broadcast paths: an anonymous session can list
  and watch only those cameras, and nothing else on the relay is
  discoverable or playable without a token.
- **Private broadcasts.** Every other camera is private. A session with no
  token cannot list it, cannot watch it, and cannot even confirm it
  exists — the relay refuses any request for a path outside the public
  grant.

### Token-gated viewing of private cameras

When an authorised Hub user opens a private camera in Live view, the
browser asks the Hub backend for a **viewer token** for that one camera.
The Hub then:

1. **Checks permission** — that the signed-in user is allowed to view that
   device, using the same Live view permission enforced everywhere else in
   the Hub.
2. **Mints a scoped token** — a short-lived JSON Web Token (JWT, signed
   with ES384) whose grant names **only that camera's broadcast path** and
   which is valid for just a few minutes.
3. **Returns it to the browser**, which presents the token to the relay as
   it subscribes.

The relay verifies the token's signature against its **public**
verification key and then admits the session to exactly the broadcast the
token names — nothing more. The matching **private signing key never
leaves the Hub backend**: the relay holds only the public half, so it can
*verify* tokens but can never *mint* them.

{{< rete caption="Token-gated MoQ viewing. The browser asks the Hub API for a viewer token for one camera; the Hub checks the user's permission and returns a short-lived, single-broadcast JWT; the browser subscribes to the relay with that token; the relay verifies the signature against its public key and serves only that broadcast. The private signing key stays in the Hub; the relay only ever holds the public key." alt="Token-gated MoQ viewing: the browser requests a scoped token from the Hub API, receives a short-lived JWT, and subscribes to the relay, which verifies it and serves only the named broadcast" height="480" >}}
{
  "groups": [
    { "id": "hub",     "label": "Hub",     "x":    0, "y":  20, "w": 360, "h": 420 },
    { "id": "browser", "label": "Browser", "x":  420, "y":  20, "w": 360, "h": 420 },
    { "id": "relay",   "label": "Relay",   "x":  840, "y":  20, "w": 360, "h": 420 }
  ],
  "nodes": [
    { "id": "api",      "kind": "hub",      "x":  40, "y": 180, "w": 280, "h": 140,
      "header": "HUB API", "title": "Mint viewer token", "subtitle": "Check permission, sign JWT" },
    { "id": "frontend", "kind": "frontend", "x": 460, "y": 180, "w": 280, "h": 140,
      "header": "BROWSER", "title": "Live view", "subtitle": "Authorised user" },
    { "id": "agent",    "kind": "agent",    "x": 880, "y":  60, "w": 280, "h": 120,
      "header": "AGENT", "title": "Publish private broadcast", "subtitle": "devices/<key>/live.hang" },
    { "id": "relay",    "kind": "moq",      "x": 880, "y": 280, "w": 280, "h": 130,
      "header": "MOQ RELAY", "title": "Verify + authorise", "subtitle": "Public key, per-broadcast" }
  ],
  "connections": [
    { "from": "frontend", "to": "api",      "fromSide": "left",   "toSide": "right", "label": "1. Request token (this camera)" },
    { "from": "api",      "to": "frontend", "fromSide": "right",  "toSide": "left",  "label": "2. Scoped JWT (~minutes)", "kind": "dashed" },
    { "from": "frontend", "to": "relay",    "fromSide": "right",  "toSide": "left",  "label": "3. Subscribe + token" },
    { "from": "relay",    "to": "frontend", "fromSide": "left",   "toSide": "right", "label": "4. This broadcast only", "kind": "dashed" },
    { "from": "agent",    "to": "relay",    "fromSide": "bottom", "toSide": "top",   "label": "Publish (private)" }
  ]
}
{{< /rete >}}

In short:

- **Least privilege.** A viewer token grants **one** camera for a few
  minutes. It cannot be used to enumerate or watch any other camera, and
  it expires quickly, so even a leaked token exposes at most a single
  stream for a short window.
- **No standing anonymous access to private cameras.** Private broadcasts
  are invisible and unplayable without a valid token; the public grant is
  limited to the cameras a deployment has deliberately chosen to make
  public.
- **Authorisation stays in the Hub.** The relay only verifies signatures;
  *who* may watch *which* camera is decided by the Hub's existing
  [roles and permissions](/docs/hub/roles) at the moment the token is
  minted.

If a tile stays on **Preview** or falls back to another transport for a
private camera, check that `moqEnabled` is on, that the relay holds the
correct public verification key, and that the signed-in user actually has
the Live view permission for that device — without it the Hub declines to
mint a token and the browser has nothing to present to the relay.

## Filtering and searching

A control bar sits above the grid and lets you narrow the list of tiles
to the cameras you want to watch:

{{< figure src="hub-livestream-filter.png" alt="The Live view filter bar with the Sites multi-select expanded next to the search field and the Status filter." caption="The filter bar above the grid lets you search by name, restrict the list to one or more sites, and filter on the device status (Active, Idle, Offline)." class="stretch">}}

- **Search** — free-text search on the device name.
- **Sites** — restrict the grid to devices that belong to the selected
  sites. The dropdown shows the same site hierarchy as the rest of Hub.
- **Status** — keep only the *Active*, *Idle* or *Offline* devices. The
  three options show a live count next to their label so you can see at
  a glance how many cameras are in each state.

The number of devices currently visible is shown in the page title
(*"Live view (N)"*). Filters update both the URL and the counter in real
time.

## Grid layout

The grid layout toggle on the right of the control bar switches between
one, two, three and four columns. The selection is persisted in your
browser, so the next time you open Live view the page reopens with the
same density.

{{< figure src="hub-livestream-grid-toggle.png" alt="The 1/2/3/4 column grid toggle on the right side of the filter bar." caption="Use the column toggle to adjust how densely the streams are packed on the page. Fewer columns means bigger tiles; more columns means more cameras at a glance." class="stretch">}}

### Pagination modes

The number of tiles rendered on a page is controlled by a few
environment variables on the hub-frontend, so administrators can pick
the mode that best fits their deployment:

- **Scroll** *(default)* — tiles are rendered in batches. A **Load more**
  button at the bottom of the page appends the next batch on demand. The
  page size is controlled by `featureLiveviewPageSize` (defaults to 6).
- **Numbered pagination** — when `featureLiveviewPaginationMode` is set
  to `numbered`, a classic page-number bar is shown at the bottom and you
  pick the page size from a dropdown (4, 8, 12, 16 or 25 streams).
- **Max streams** — when `featureLiveviewPaginationMode` is set to
  `maxStreams`, the grid starts empty and you pick the devices to stream
  yourself, up to the cap defined by `featureLiveviewMaxStreams`
  (defaults to 25). This mode is useful on lower-end machines where
  decoding every connected camera at once would be too expensive.

## Reading a tile

Every tile shares the same three pieces of chrome: a header with the
device name and a status badge, the live video itself, and a control bar
that appears on hover.

{{< figure src="hub-livestream-badges.png" alt="A Live view tile header with the device name and its current status badge." caption="Each tile header shows the device name (clickable, links to the device detail page) and a status badge driven by MQTT — Online, Idle, Event detected or Offline." class="stretch">}}

### Status badges

The badge to the right of the device name is driven by the messages the
Agent publishes over MQTT:

- **Online** *(green)* — the Agent is online and its camera stream is
  connected.
- **Idle** *(yellow)* — the Agent is online, but its video stream appears
  to be offline. Click the badge to jump to the device's detail page and
  troubleshoot the connection.
- **Event detected** *(red)* — motion was detected on this device in the
  last 30 seconds. The badge automatically returns to *Online* once the
  motion window expires.
- **Offline** *(neutral)* — the Agent is not online.

### Stream controls

Hovering a tile reveals the control bar at the bottom and the quality
switcher at the top. These controls stay hidden when you are not
interacting with the tile so they don't obscure the picture.

{{< figure src="hub-livestream-stream.png" alt="A Live view tile with the Preview/Live switcher, the talk button, the mute button and the fullscreen button visible." caption="Hover a tile to reveal the Preview/Live switcher (top), and the talk, mute and fullscreen controls (bottom). The blinking dot reports the health of the underlying stream." class="stretch">}}

- **Preview / Live** — switches the tile between the MQTT snapshot
  transport (Preview) and the real-time HD transport (Live). Depending on
  how the Hub is configured, Live is delivered over WebRTC (default) or
  HLS. Live requires a Gold subscription or higher; when your plan does
  not include Live the button is shown disabled with a tooltip explaining
  the upgrade path. The little blinking dot next to the switcher reports
  the health of the running stream — hover it in Live mode to see the
  live statistics: the full WebRTC set (resolution, FPS, bitrate, codec,
  RTT, jitter, packets lost, …) on WebRTC deployments, or resolution,
  bitrate and codec on HLS.
- **Talk** — only shown when the Agent reports a back-channel (ONVIF
  audio output or a compatible camera) and the tile is in Live over
  WebRTC. Press and hold to send your microphone audio to the camera's
  speaker. The surrounding volume bar visualises the level you're
  sending. Talk relies on the WebRTC back-channel, so it is unavailable
  when the Hub is configured for HLS.
- **Mute / Unmute** — only shown in Live. Toggles the audio track of
  the incoming stream.
- **Fullscreen** — pops the tile out to a fullscreen overlay.
  Double-clicking the tile is a shortcut for the same action. Press *Escape* or
  click the *Exit fullscreen* button to return to the grid.

### PTZ overlay

When the device has ONVIF enabled and your role grants the *PTZ*
permission, an additional overlay is rendered on top of the stream:

- A **pan/tilt joystick** in the centre of the tile lets you reposition
  the camera. Hold *Shift* while dragging for finer control.
- A **zoom slider** on the side controls the optical zoom.
- A **presets** dropdown lists every preset configured on the camera, so
  you can jump back to a known position in a single click. Selecting
  *Save preset* records the current position under a new name.
- A **digital I/O** menu exposes the relays the camera advertises over
  ONVIF — useful to trigger an alarm, open a gate or switch a light from
  the same view.

Each individual feature can be turned off per role from the **Roles**
configuration page (see the [roles documentation](/docs/hub/roles)).

### Empty and offline states

A tile that cannot show a video falls back to a friendly placeholder
explaining why:

- **Device Offline** — the Agent is offline. Check the Agent (or the
  Factory deployment that runs it). A **Manage Devices** button links to
  the Devices page.
- **Device Idle** — the Agent is online, but the camera stream seems to be
  offline. A **Manage Devices** button links to the Devices page so you
  can review the Agent configuration.
- **No permissions** — your role (or the device's role override) does
  not grant the *Live view* permission. The tile also shows a
  **Manage Devices** button.
- **Stream paused** — the tile is currently out of the viewport. Hub
  pauses tiles that are not on screen to save CPU and bandwidth, and
  resumes them automatically when you scroll back.

When the whole account has no connected device yet, the page collapses
to a single placeholder that walks you through connecting your first
Agent.

## Subscription requirements

Live view is available on every paid plan. The features it exposes are
gated by the subscription level:

- **Free / no plan** — Live view is hidden. An *Info* banner at the top
  of the page invites the user to subscribe.
- **Below Gold** — only the Preview (MQTT) transport is available. The
  Live toggle is shown disabled with a tooltip linking to the
  subscription page.
- **Gold or higher** — both Preview and Live transports are available.
  On WebRTC deployments this also includes two-way talk and the full live
  WebRTC statistics; when the Hub is configured for HLS, Live is
  available at the same Gold tier but without two-way talk.

The relevant subscription level for a given account is loaded once at
sign-in and applied to every tile on the page.

## Troubleshooting

If a tile stays black or never leaves the *Connecting* state:

1. Confirm that the Agent is shown as **online** on the **Devices**
   page. A red dot there means Hub hasn't received a heartbeat from the
   Agent for three minutes, so check the Agent's
   [Hub connection](/docs/agent/connect-to-hub#troubleshooting) first. An
   Agent can be online while its MQTT connection is down; step 2 checks that.
2. Switch the tile to **Preview** to check whether MQTT alone works. If
   Preview works but Live does not, the issue is on the WebRTC path
   (firewall, STUN/TURN reachability).
3. Hover the blinking dot on a Live tile to read the live WebRTC stats.
   A persistent high *Packets Lost* or *RTT* indicates a network issue
   between the Agent and the TURN server.
4. Reload the page. The component will renegotiate every running
   stream, which often resolves transient MQTT or WebRTC glitches.

On Hubs configured for HLS the Live path is plain HTTPS rather than
WebRTC, so steps 2–3 do not apply. Instead, confirm that the browser can
reach the Hub API over HTTPS (the live playlist is served from
`/storage/live/...`) and that your session has not expired — an expired
token makes the authenticated playlist and segment requests fail.

For deeper diagnostics, the browser's developer tools expose the same
console logs as the rest of the Hub app — every stream lifecycle event
is tagged with the device key, which makes it easy to filter the noise.
