---
title: 'Connect a Google Nest doorbell to Hub'
description: 'Forward Google Nest doorbell and camera event clips to Vault and Hub with the open-source doorbell agent, and watch the Nest live stream in Hub over WebRTC.'
date: '2026-12-10'
author:
  name: 'Cedric Verstraeten'
  url: 'https://github.com/cedricve'
  avatar: 'https://github.com/cedricve.png?size=72'
images: ['social.png']
weight: 9
toc: true
product: 'Hub'
level: 'Intermediate'
duration: '45 min'
tags: ['Google Nest', 'Doorbell', 'WebRTC']
---

{{< tutorial-byline >}}

{{< tutorial-header alt="The Google Nest logo above the word Doorbell, a plus sign, and the UUG wordmark, in white on black." >}}

A Google Nest doorbell has no RTSP stream, so the Kerberos Agent cannot record it. Google records every event itself: a doorbell press, a person, a parcel, motion. The open-source [doorbell agent](https://github.com/uug-ai/doorbell) takes those clips from Google and forwards them to Vault or Hub, where they appear like recordings from any other camera. It also brings the doorbell's live stream into Hub's live view.

{{< tutorial-meta time="~45 min" level="Intermediate" stack="Google Nest · Device Access · Docker · Hub" prerequisites="A Nest doorbell in the Google Home app, a Hub account and Docker" >}}

{{< tutorial-panel tone="brand" icon="video-camera" title="What you'll do" >}}
By the end of this tutorial you will have:

- A Google master token that lets the agent list events and download their clips
- Optionally, a Device Access project (one-time US$5 fee) and Google Cloud OAuth client for live view
- The agent configured with your Hub keys and, optionally, your Vault
- Each Nest camera shown in Hub as a device that is online
- New event clips arriving in Hub's recordings
- The doorbell's live stream playing in Hub's HD live view
{{< /tutorial-panel >}}

## Before you start

You need:

- A Google Nest doorbell or camera, set up in the Google Home app. Battery and wired doorbells both work.
- The **consumer** Google account (for example a gmail.com address) that sees the doorbell in the Google Home app. A separate account that you invite to the home is safer than your main account; see the warning below.
- A Hub account, with the **public key** and **private key** that link agents to it. [Assign an Agent](/docs/hub/configuration#assign-an-agent) shows where Hub displays them.
- Optionally, a Vault account with an access key, secret key, directory and provider (see [Connect to Vault](/docs/agent/connect-to-vault/)).
- Docker on a machine that is always on. It only needs outbound HTTPS and UDP; it does not have to be on the doorbell's network.
- For live view only: a credit card for Google's one-time US$5 Device Access registration fee.

{{< callout type="warning" >}}
**Recordings use unofficial endpoints.** Google has no public API for Nest event clips. The agent signs in like the Google Home app and downloads clips from the endpoints the Google Home web app uses, as community projects such as Home Assistant's Google Home integration do. Google can change or block them at any time, so treat this integration as best effort.

The **master token** you create in Step 2 gives access to the whole Google account, not only to the cameras. Store it like a password, never commit it, and prefer a separate Google account that only has access to the home.
{{< /callout >}}

## How it works

The agent talks to Google in two ways:

- **Recordings.** With the master token, the agent reads the cameras from the account's home graph and, every minute, lists each camera's events of the last three hours. Once an event has ended, it downloads the full-quality MP4, remuxes it without re-encoding into the fragmented MP4 that Vault and Hub expect, and uploads it. While Google answers, it sends the same heartbeat as the Kerberos Agent for each camera, so Hub shows them as online.
- **Live view.** Live view uses Google's official [Smart Device Management (SDM) API](https://developers.google.com/nest/device-access/api), which requires a Device Access project. When you open a doorbell in Hub, Hub's viewer sends a WebRTC offer to the agent over Hub's MQTT broker, exactly as it does for a Kerberos Agent. The agent opens a WebRTC stream from Google, then relays the video to the viewer, through TURN when needed.

{{< rete caption="Clips go from Google to the agent and on to Vault or Hub. For live view, Hub's viewer signals the agent over MQTT and the agent relays Google's WebRTC stream to the browser." alt="Nest doorbell clips flowing through Google and the doorbell agent to Vault and Hub, with live view signalled over MQTT and relayed through TURN" height="560" >}}
{
  "groups": [
    { "id": "google", "label": "Google", "x": 0, "y": 20, "w": 300, "h": 500 },
    { "id": "yours", "label": "Your machine", "x": 380, "y": 20, "w": 280, "h": 500 },
    { "id": "kerberos", "label": "Vault and Hub", "x": 740, "y": 20, "w": 520, "h": 500 }
  ],
  "nodes": [
    { "id": "nest", "kind": "camera", "x": 40, "y": 80, "w": 220, "h": 130,
      "header": "GOOGLE HOME", "title": "Nest events", "subtitle": "Clips of the last 3 h", "badges": ["gcp"], "groupId": "google" },
    { "id": "sdm", "kind": "webrtc", "x": 40, "y": 320, "w": 220, "h": 130,
      "header": "DEVICE ACCESS", "title": "SDM API", "subtitle": "WebRTC live stream", "badges": ["gcp"], "groupId": "google" },
    { "id": "agent", "kind": "agent", "x": 420, "y": 195, "w": 200, "h": 140,
      "header": "UUG-AI/DOORBELL", "title": "Doorbell agent", "subtitle": "Forward + relay", "badges": ["docker"], "groupId": "yours" },
    { "id": "vault", "kind": "vault", "x": 780, "y": 60, "w": 200, "h": 120,
      "header": "VAULT", "title": "Recordings", "subtitle": "AGENT_CLOUD=kstorage", "groupId": "kerberos" },
    { "id": "mqtt", "kind": "mqtt", "x": 780, "y": 340, "w": 200, "h": 120,
      "header": "MQTT", "title": "Hub broker", "subtitle": "Offer, answer, ICE", "groupId": "kerberos" },
    { "id": "hub", "kind": "hub", "x": 1030, "y": 195, "w": 200, "h": 140,
      "header": "HUB", "title": "Recordings + live", "subtitle": "Heartbeats, HD view", "groupId": "kerberos" }
  ],
  "connections": [
    { "from": "nest", "to": "agent", "fromSide": "right", "toSide": "left", "label": "Events + MP4" },
    { "from": "sdm", "to": "agent", "fromSide": "right", "toSide": "left", "label": "WebRTC", "animated": true },
    { "from": "agent", "to": "vault", "fromSide": "top", "toSide": "left", "label": "Clips (tus)" },
    { "from": "vault", "to": "hub", "fromSide": "right", "toSide": "top", "label": "Recordings" },
    { "from": "agent", "to": "mqtt", "fromSide": "bottom", "toSide": "left", "label": "Signalling", "kind": "dashed" },
    { "from": "mqtt", "to": "hub", "fromSide": "right", "toSide": "bottom", "kind": "dashed" },
    { "from": "agent", "to": "hub", "fromSide": "right", "toSide": "left", "label": "Heartbeats + video", "animated": true }
  ]
}
{{< /rete >}}

## Step 1: Get the agent

The agent is published as a hardened, signed container image for amd64 and arm64. Pick the latest version on the [releases page](https://github.com/uug-ai/doorbell/releases) and pull it:

```bash
docker pull ghcr.io/uug-ai/doorbell:v1.0.1
```

Create a working folder with an empty settings file. You fill it in during the next steps:

```bash
mkdir doorbell && cd doorbell
touch .env.local
chmod 600 .env.local
```

{{< callout type="info" >}}
Docker reads `.env.local` literally: write `KEY=value` lines **without quotes**, even when a value contains spaces. Quotes would become part of the value.
{{< /callout >}}

## Step 2: Create the Google master token

The agent needs a master token to list the events and download their clips. You create it once; the agent stores nothing else.

1. Turn on 2-Step Verification for the Google account, then create an **app password** at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).
2. Run the `login` command and enter the email address and the app password when asked:

   ```bash
   docker run --rm -it ghcr.io/uug-ai/doorbell:v1.0.1 login
   ```

3. Copy the two lines it prints, `GOOGLE_EMAIL=…` and `GOOGLE_MASTER_TOKEN=aas_…`, into `.env.local`.

The app password is used once and can be deleted afterwards. The master token stays valid until the account password changes or you remove the device from the account's security settings.

If Google answers `BadAuthentication`, sign in through the browser instead:

1. Open [accounts.google.com/EmbeddedSetup](https://accounts.google.com/EmbeddedSetup) in a private browser window, sign in with the account, and accept the terms. The page may keep loading after that; that is fine.
2. Open the browser's developer tools, go to **Application → Cookies → accounts.google.com**, and copy the value of the `oauth_token` cookie (it starts with `oauth2_4/`).
3. Run the login with that cookie, and copy the two lines it prints into `.env.local`:

   ```bash
   docker run --rm -it ghcr.io/uug-ai/doorbell:v1.0.1 login --oauth-token
   ```

The cookie works only once. If the exchange fails, sign in again for a new cookie.

## Step 3: Set up Device Access for live view

Skip this step if you only want recordings. Live view needs Google's official SDM API, which takes four parts: a Device Access registration, a Google Cloud project, a Device Access project, and a one-time consent.

### Register for Device Access (US$5)

Open the [Device Access Console](https://console.nest.google.com/device-access) with the **same consumer Google account** that has the doorbell. Google Workspace accounts cannot register. Accept the terms of service and pay the one-time, non-refundable **US$5** registration fee. Registration gives you the Device Access Sandbox, which you can use for your own home indefinitely.

### Create a Google Cloud project and OAuth client

In the [Google Cloud console](https://console.cloud.google.com/):

1. Create a project, for example `doorbell`.
2. Under **APIs & Services → Library**, enable the **Smart Device Management API**.
3. Open **Google Auth Platform** (**APIs & Services → OAuth consent screen**) and set up an **External** app with your email address. Then, under **Audience**, publish the app so its status is **In production**. While the app is in *Testing*, Google expires its sign-ins after seven days and live view stops.
4. Under **Clients** (or **APIs & Services → Credentials**), create an **OAuth client ID** of type **Web application**. Add `https://www.google.com` as an **authorized redirect URI**.
5. Copy the **client ID** and the **client secret**.

### Create the Device Access project

Back in the [Device Access Console](https://console.nest.google.com/device-access), create a project:

1. Give it a name.
2. Paste the OAuth **client ID** from the previous step.
3. Leave events (Pub/Sub) disabled; the agent does not use them.
4. Copy the **Project ID** shown on the project page.

### Give the agent access to the cameras

Run `sdm-login` and enter the project ID, the client ID and the client secret:

```bash
docker run --rm -it ghcr.io/uug-ai/doorbell:v1.0.1 sdm-login
```

It prints a consent link. Open it in a browser and sign in with the same Google account:

1. Choose the home and switch on the cameras and doorbells that the agent may stream.
2. Google warns that it has not verified the app. That app is your own project: select **Advanced → Go to *your project* (unsafe)** and allow access.
3. Google then redirects to `https://www.google.com/?code=…`. Copy that **full address** from the address bar and paste it into the terminal.

`sdm-login` lists the cameras it can stream (for a doorbell, `live=WEB_RTC`) and prints four lines: `GOOGLE_SDM_PROJECT_ID`, `GOOGLE_SDM_CLIENT_ID`, `GOOGLE_SDM_CLIENT_SECRET` and `GOOGLE_SDM_REFRESH_TOKEN`. Add them to `.env.local`.

Check the Google side before involving Hub. The test saves 20 seconds of H.264 video from one camera to `data/live/`:

```bash
mkdir -p data
docker run --rm --env-file .env.local --user "$(id -u):$(id -g)" -v "$PWD/data:/data" \
  ghcr.io/uug-ai/doorbell:v1.0.1 live-test "Front door"
```

Use the camera's name from the Google Home app.

## Step 4: Connect the agent to Hub and Vault

Add the Hub keys and choose where clips go. The variable names are the ones the Kerberos Agent uses:

```bash
# Hub: heartbeats (the cameras show up in Hub) and live view
AGENT_HUB_URI=https://api.cloud.kerberos.io
AGENT_HUB_KEY=<your Hub public key>
AGENT_HUB_PRIVATE_KEY=<your Hub private key>

# Where clips go: kstorage uploads to your Vault, kerberoshub uploads through Hub
AGENT_CLOUD=kstorage
AGENT_KERBEROSVAULT_URI=https://vault.kerberos.io/api
AGENT_KERBEROSVAULT_ACCESS_KEY=<access key>
AGENT_KERBEROSVAULT_SECRET_KEY=<secret key>
AGENT_KERBEROSVAULT_DIRECTORY=<directory>
AGENT_KERBEROSVAULT_PROVIDER=<provider>
```

Use the Hub API address of your own installation when you self-host Hub. With `AGENT_CLOUD=kerberoshub`, leave out the Vault lines.

### Name the devices

Every Nest camera becomes a Hub device. List the cameras and their recent events first:

```bash
docker run --rm --env-file .env.local -e AGENT_KEY=nest \
  ghcr.io/uug-ai/doorbell:v1.0.1 list
```

Then choose the Hub device keys. With one camera, the device key is `AGENT_KEY`. With several, each camera becomes `<AGENT_KEY>-<camera name>`, unless you map them yourself with `DOORBELL_CAMERAS`. A mapped camera also uses its key as its name in Hub, and `-` leaves a camera out:

```bash
AGENT_KEY=home
DOORBELL_CAMERAS=Front door=front-doorbell,Garage=garage-doorbell
```

### Live view settings

For live view, also add Hub's MQTT broker and the STUN/TURN servers. These are the defaults of the Kerberos-hosted Hub; a self-hosted Hub uses its own broker and TURN server (see [Set up WebRTC live view with TURN](/tutorials/hub/setup-webrtc-turn/)):

```bash
AGENT_MQTT_URI=tcp://mqtt.kerberos.io:1883
AGENT_STUN_URI=stun:turn-fra1.kerberos.io:3478
AGENT_TURN_URI=turn:turn-fra1.kerberos.io:3478
AGENT_TURN_USERNAME=<turn username>
AGENT_TURN_PASSWORD=<turn password>
```

When your Hub account uses end-to-end encryption, add the same keys as for your Kerberos Agents. Without them, the agent cannot read Hub's live view requests. Write the private key on one line, with each line break as `\n`:

```bash
AGENT_ENCRYPTION=true
AGENT_ENCRYPTION_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\nMIIE…\n-----END PRIVATE KEY-----\n
AGENT_ENCRYPTION_SYMMETRIC_KEY=<symmetric key>
```

All other settings, such as the poll interval and how far back the first run looks, are documented in the agent's [.env.example](https://github.com/uug-ai/doorbell/blob/main/.env.example).

## Step 5: Run the agent

Start the agent with a volume for its state. The volume holds the checkpoint of forwarded events, so the agent never uploads an event twice:

```bash
docker run -d --name doorbell --restart unless-stopped --read-only \
  -v doorbell-data:/data --env-file .env.local \
  ghcr.io/uug-ai/doorbell:v1.0.1
docker logs -f doorbell
```

A working start looks like this:

```text
level=INFO msg="doorbell agent started" version=v1.0.1 google_account=… target="vault …"
level=INFO msg="live view on" turn=true force_turn=false end_to_end_encryption=true
level=INFO msg="MQTT connected, listening for live view requests" brokers=1
level=INFO msg=camera camera="Front door" model="Nest Doorbell (battery)" device_key=front-doorbell
level=INFO msg="Google reachable, sending heartbeats"
```

Run **one** agent per Google home. Two agents for the same cameras would both answer every live view request, and live view would break.

On Kubernetes, run the same image as a single-replica Deployment (`strategy: Recreate`) with the settings in a Secret, loaded with `envFrom`, and a small persistent volume mounted at `/data`. The image runs as user 65532 with a read-only root filesystem; set `fsGroup: 65532` so the agent can write to the volume.

## Step 6: Verify in Hub

1. Open **Devices** in Hub. Each camera appears under the device key you chose and shows as online within a few seconds.
2. Ring the doorbell, or walk in front of the camera. Google records the event. The agent forwards it about 30 seconds after the event ends, at the next poll. Open **Recordings** and play the clip.
3. Open the doorbell's live view and switch it to **HD**. The first picture appears after a few seconds. A battery doorbell first has to wake up, which can take up to about 15 seconds.

On its first run, the agent forwards the events of the last three hours (`DOORBELL_BACKLOG`). Without a Nest Aware or Google Home Premium subscription, Google keeps only three hours of event history, so keep the agent running: events older than that when it starts again are gone. With a subscription, a longer `DOORBELL_LOOKBACK` lets the agent catch up after downtime.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `login` fails with `BadAuthentication` | Use an app password, not the account password, or sign in with `login --oauth-token` (Step 2). |
| Google shows `redirect_uri_mismatch` during consent | Add `https://www.google.com` as an authorized redirect URI of the OAuth client, then start `sdm-login` again. |
| `sdm-login` reports a malformed code | Paste the `https://www.google.com/?code=…` address Google redirected to, not the consent or warning page. |
| Live view stops working after a week | The OAuth consent screen is still in *Testing*. Publish it (In production) and run `sdm-login` again. |
| `AGENT_ENCRYPTION_PRIVATE_KEY: no PEM block` | Write the key on one line with `\n` for each line break, without quotes. |
| A camera does not use the device key you mapped | Remove the quotes around `DOORBELL_CAMERAS` in the Docker env file, and check the camera's name with `list`. |
| The cameras are not in Hub | Check `AGENT_HUB_URI`, `AGENT_HUB_KEY` and `AGENT_HUB_PRIVATE_KEY`, and look for heartbeat errors in the logs. |
| Live view stays black | Use **HD** mode: the agent serves WebRTC only, not SD snapshots. On an end-to-end encrypted account, set the `AGENT_ENCRYPTION*` keys. Make sure only one agent runs. |
| Live view times out behind a strict firewall | Set `AGENT_FORCE_TURN=true` so all media goes through TURN. |
| No new clips | Check that the event shows in the Google Home app history. Then look for Google errors in the logs: Google may have changed the unofficial endpoints. |

## Next steps

- Read the [doorbell agent README](https://github.com/uug-ai/doorbell#readme) for all settings, the Google endpoints it uses, and how to run it from source.
- Learn how Hub's [live view](/docs/hub/livestream) chooses between WebRTC, HLS and snapshots.
- Set up [notifications](/docs/hub/notifications) so a doorbell event reaches you through Hub's channels.
