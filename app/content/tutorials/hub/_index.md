---
title: 'Hub'
weight: 3
toc: false
---

Hands-on tutorials for [Hub](https://github.com/kerberos-io/hub) — the central pane of glass to monitor and manage all your Agents and sites.

## Tutorials

- [Connect Microsoft Entra ID](/tutorials/hub/connect-entra-id/) — let people sign in with their Microsoft work account, fill teams from Entra ID groups, and provision people with SCIM.
- [Connect Okta](/tutorials/hub/connect-okta/) — let people sign in through Okta, fill teams from Okta groups, and provision people with SCIM.
- [Connect Google Workspace](/tutorials/hub/connect-google-workspace/) — let people sign in with their Google work account, limited to your own organisation.
- [Connect Keycloak](/tutorials/hub/connect-keycloak/) — let people sign in through your own Keycloak and fill teams from Keycloak groups.
- [Connect your VMS to Claude](/tutorials/hub/connect-your-vms-to-claude/) — add a custom connector in Claude's web UI, supply a scoped access token through Request headers, and query cameras and recordings in a conversation.
- [Connect Hub MCP to Claude Code](/tutorials/hub/connect-mcp-to-claude/) — configure an access-token authorization header, verify the connection, and use Claude to discover devices and search recordings.
- [Manage Hub sites and groups from Kubernetes](/tutorials/hub/provision-sites-with-the-operator/) — install the operator, give it a scoped access token, and create, change and delete sites and groups from manifests or gitops with Argo CD.
- [Apply MongoDB indexes with the CLI](/tutorials/hub/apply-mongodb-indexes/) — select a versioned contract, preview and apply missing indexes, then verify the result locally or with Kubernetes Jobs.
- [Set up your own workflow stage](/tutorials/hub/custom-workflow-stage/) — bring your own microservice into the Hub as a workflow stage, end to end: register it in the Helm chart, receive recordings, and ingest results back. A loitering / dwell-time stage serves as the worked example.
- [Choose a live-stream transport: MoQ vs HLS vs WebRTC](/tutorials/hub/moq-vs-hls-vs-webrtc/) — compare latency, fan-out, firewall compatibility, browser support and two-way media, then validate the choice on your own network.
- [Deploy a MoQ relay on Kubernetes](/tutorials/hub/deploy-moq-relay-kubernetes/) — expose a TLS-enabled relay over UDP 443, then connect the Hub Helm chart and MoQ-capable Agents to it.
- [Set up WebRTC live view with TURN](/tutorials/hub/setup-webrtc-turn/) — deploy an external TURN path, configure Hub and Agents, then verify direct and forced-relay ICE connections.
- [Set up HLS live view](/tutorials/hub/setup-hls-live-view/) — enable firewall-friendly HLS and LL-HLS, validate authenticated CMAF playback, and troubleshoot each startup phase.
- [Connect a Google Nest doorbell to Hub](/tutorials/hub/connect-google-nest-doorbell/) — forward Nest event clips to Vault and Hub with the open-source doorbell agent, set up Device Access for the Nest live stream, and verify recordings and HD live view in Hub.

### Coming soon

- Install Hub (self-hosted)
- Connect an Agent to Hub (until then, see [Connect to Hub](/docs/agent/connect-to-hub) in the Agent docs)
- Onboard your first site and users
