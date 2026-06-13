# ZeroClaw on Kubernetes — multi-instance deployment

This deploys **one isolated ZeroClaw instance per user**, each in its own namespace, with its
own persistent state, its own Mattermost channel, and network isolation between instances. All
instances share a single Mattermost bot account. Users are onboarded one at a time as they
register.

Image: `docker.io/yoongjh/zeroclaw-mattermost:v0.8.0-mattermost` (custom build with Mattermost
channel support; the official `-debian` and non-debian images do NOT include it).

---

## Architecture

| Concern        | How it's separated                                              |
| -------------- | --------------------------------------------------------------- |
| Compute/state  | One StatefulSet (1 replica) + its own PVC per user              |
| Namespace      | `zeroclaw-<N>` per instance                                     |
| Identity       | **Shared** Mattermost bot account; user access controlled via `peer_groups` |
| Conversation   | One Mattermost **channel** per user                             |
| Network        | NetworkPolicy: same-namespace ingress only; egress to DNS + Mattermost + LLM |

Each instance is a single-user app — **never scale `replicas` above 1.**

---

## Prerequisites

- A Kubernetes cluster with a working **StorageClass** (dynamic PVCs).
- `kubectl` (v1.27+, includes built-in Kustomize) with cluster access.
- Cluster can pull `docker.io/yoongjh/zeroclaw-mattermost:v0.8.0-mattermost` and `busybox:1.36`
  (for air-gapped clusters see [Air-gapped migration](#air-gapped-migration)).
- An internal **OpenAI-compatible LLM endpoint** (URL ending in `/v1`, plus a model ID and,
  if required, an API key).
- A reachable **Mattermost server**, and permission to create **bot accounts** and **channels**.

---

## Repository layout

```
zeroclaw-test/
├── namespaces.yaml                  # optional bulk namespace creation
├── base/
│   ├── kustomization.yaml
│   └── zeroclaw.yaml                # Secret, StatefulSet (+ V3 config seed), Service, NetworkPolicy
└── overlays/
    ├── _template/                   # copy this to onboard a new instance
    ├── inst-1/                      # per-instance overlays
    ├── inst-2/
    └── inst-3/
```

---

## Mattermost setup

All Mattermost API calls below use the bot token for authentication. Replace `<MM_URL>` with
your Mattermost server address (e.g. `http://192.168.50.210:8065`) and `<BOT_TOKEN>` with
the bot's access token.

### 1. Create a bot account (once)

Create a bot account in Mattermost that all ZeroClaw instances will share. This only needs to
be done once.

1. Go to **Integrations > Bot Accounts > Add Bot Account** in the System Console, or use the API:

```bash
curl -X POST "<MM_URL>/api/v4/bots" \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"username": "system-bot", "display_name": "System Bot"}'
```

2. Generate an access token for the bot:

```bash
# Get the bot's user ID first
curl -s "<MM_URL>/api/v4/users/username/system-bot" \
  -H "Authorization: Bearer <ADMIN_TOKEN>" | jq '.id'

# Create a personal access token for the bot user
curl -X POST "<MM_URL>/api/v4/users/<BOT_USER_ID>/tokens" \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"description": "zeroclaw"}'
```

The response includes a `token` field — this is the `mm-bot-token` value for `base/zeroclaw.yaml`.

### 2. Look up IDs you will need

**Get a user's ID from their username:**

```bash
curl -s "<MM_URL>/api/v4/users/username/<USERNAME>" \
  -H "Authorization: Bearer <BOT_TOKEN>" | jq '.id'
```

**Get a channel's ID from its name:**

```bash
curl -s "<MM_URL>/api/v4/teams/<TEAM_ID>/channels/name/<CHANNEL_NAME>" \
  -H "Authorization: Bearer <BOT_TOKEN>" | jq '.id'
```

To find the team ID first:

```bash
curl -s "<MM_URL>/api/v4/teams" \
  -H "Authorization: Bearer <BOT_TOKEN>" | jq '.[].id, .[].name'
```

Alternatively, open the channel in the Mattermost web UI and click **View Info** — the channel
ID is shown at the bottom of the info panel.

### 3. Create a channel for the user

```bash
curl -X POST "<MM_URL>/api/v4/channels" \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "team_id": "<TEAM_ID>",
    "name": "zeroclaw-<USERNAME>",
    "display_name": "ZeroClaw - <USERNAME>",
    "type": "P"
  }'
```

`type` can be `"O"` (public) or `"P"` (private). The response includes the channel `id`.

### 4. Add the bot and the user to the channel

```bash
# Add the bot
curl -X POST "<MM_URL>/api/v4/channels/<CHANNEL_ID>/members" \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "<BOT_USER_ID>"}'

# Add the user
curl -X POST "<MM_URL>/api/v4/channels/<CHANNEL_ID>/members" \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "<USER_ID>"}'
```

---

## One-time Kubernetes setup

Edit **`base/zeroclaw.yaml`** once. These values are shared by every instance:

1. `storageClassName:` — set to your StorageClass (currently `local-path`).
2. `LLM_BASE_URL` — your OpenAI-compatible endpoint, e.g. `http://192.168.50.5:8080/v1`.
3. `LLM_MODEL` — your model ID, e.g. `test-model3070`.
4. `MM_URL` — your Mattermost server, e.g. `http://192.168.50.210:8065`.
5. In the `zeroclaw-secrets` Secret:
   - `mm-bot-token` — the bot access token from [Mattermost setup](#1-create-a-bot-account-once).
   - `llm-api-key` — your LLM API key (use any non-empty value if the endpoint needs none).
6. In the `zeroclaw-isolation` NetworkPolicy egress:
   - Mattermost `ipBlock` — set the CIDR and port (e.g. `192.168.50.210/32`, port `8065`).
   - LLM `ipBlock` — set the CIDR and port (e.g. `192.168.50.5/32`, port `8080`).

Then validate the build for one example instance:

```bash
kubectl kustomize overlays/inst-1 | less
```

---

## Onboarding a new user

Do this each time a user registers. Replace `<N>` with the instance number and `<USERNAME>`
with the Mattermost username.

### 1. Get the Mattermost IDs

Get the **channel ID** and **user ID** as described in [Mattermost setup](#2-look-up-ids-you-will-need).
If the channel does not exist yet, create one and add both the bot and the user to it
(see [steps 3 and 4](#3-create-a-channel-for-the-user)).

You need two values:
- `MM_CHANNEL_ID` — the channel ID (26-character string)
- `MM_ALLOWED_USER` — the user's Mattermost user ID (26-character string, **not** the username)

### 2. Create the namespace

```bash
kubectl create namespace zeroclaw-<N>
```

### 3. Create the overlay from the template

```bash
cp -r overlays/_template overlays/inst-<N>
```

Edit `overlays/inst-<N>/kustomization.yaml`:
- `namespace: zeroclaw-<N>`
- `MM_CHANNEL_ID` — the channel ID from step 1
- `MM_ALLOWED_USER` — the Mattermost user ID from step 1

### 4. Deploy

```bash
kubectl apply -k overlays/inst-<N>
kubectl rollout status -n zeroclaw-<N> statefulset/zeroclaw
```

### 5. Verify

See [Verifying an instance](#verifying-an-instance), then hand the user their channel.

---

## Verifying an instance

```bash
# Check the init container seeded config correctly
kubectl logs -n zeroclaw-<N> zeroclaw-0 -c seed-config

# Check peer_groups loaded with the correct user ID
kubectl exec -n zeroclaw-<N> zeroclaw-0 -- zeroclaw config list --filter peer_groups

# Check the daemon connected to Mattermost
kubectl logs -n zeroclaw-<N> zeroclaw-0 | grep -i "mattermost.*listening"

# Optional: open the dashboard
kubectl port-forward -n zeroclaw-<N> svc/zeroclaw 42617:42617
```

The container image is scratch-based (no shell, `cat`, `ls`, etc.). Use `zeroclaw` CLI commands
for inspection. Then post a message in the user's Mattermost channel and confirm a reply.

---

## Removing a user

```bash
kubectl delete -k overlays/inst-<N>
kubectl delete namespace zeroclaw-<N>
rm -r overlays/inst-<N>
```

Then archive or delete the channel in Mattermost:

```bash
# Archive (soft-delete)
curl -X DELETE "<MM_URL>/api/v4/channels/<CHANNEL_ID>" \
  -H "Authorization: Bearer <ADMIN_TOKEN>"

# Or permanently delete
curl -X POST "<MM_URL>/api/v4/channels/<CHANNEL_ID>/permanent-delete" \
  -H "Authorization: Bearer <ADMIN_TOKEN>"
```

---

## How user authorization works

User authorization uses `[peer_groups]` in `config.toml`. The init container seeds a
`peer_groups.allowed` section with the Mattermost user ID passed via the `MM_ALLOWED_USER`
environment variable:

```toml
[peer_groups.allowed]
channel        = "mattermost.main"
agents         = ["assistant"]
external_peers = ["<MATTERMOST_USER_ID>"]
```

Key details:
- `external_peers` requires the Mattermost **user ID** (26-character string), not the username.
  Using the username will silently fail — messages will be rejected as "unauthorized user".
- There is no `allowed_users` field on `MattermostConfig` in this build. The `peer_groups`
  mechanism is the only way to authorize users.
- There is no `bind-mattermost` CLI command. The only way to set `peer_groups` is via the
  config.toml seed (neither `zeroclaw config set` nor the REST API can create peer_groups
  entries).
- No pairing handshake or CLI commands are needed.

---

## v0.8.0 config schema (V3)

The image uses config schema V3. A valid config requires:

1. A **provider** entry (`[providers.models.custom.<name>]`) with `uri`, `model`, `api_key`.
2. A **risk profile** (`[risk_profiles.<name>]`) with a `level`.
3. An **agent** (`[agents.<name>]`) referencing the provider and risk profile, bound to channels.
4. A **channel** (`[channels.mattermost.<alias>]`) with `url`, `bot_token`, `channel_ids`.
5. A **peer_groups** entry for user authorization.
6. A **gateway** block for the dashboard/API.

The init container in `base/zeroclaw.yaml` writes this config automatically — do not paste an
old-schema config over it.

---

## Verified against v0.8.0-mattermost image

These have been verified on the running deployment:

- **Data path / HOME** — config is seeded to `/zeroclaw-data/.zeroclaw/config.toml` with
  `HOME=/zeroclaw-data`. The binary reads it correctly.
- **`runAsUser: 1000`** — works; the static Rust binary runs as an arbitrary UID.
- **Mattermost channel key** — v0.8.0 uses `channel_ids = ["<id>"]` (array, not singular).
- **Channel -> agent binding** — `channels = ["mattermost.main"]` on the agent block works.
- **User authorization** — uses `[peer_groups.<name>]` with `external_peers` containing the
  Mattermost user ID. The `allowed_users` field does NOT exist in this build.
- **Image** — the official `ghcr.io` images (both `-debian` and non-debian) do NOT include
  Mattermost channel support. The custom `docker.io/yoongjh/zeroclaw-mattermost:v0.8.0-mattermost`
  build is required.

---

## Air-gapped migration

The structure is identical in an air-gapped network. Only two kinds of change:

1. **Images** — mirror `docker.io/yoongjh/zeroclaw-mattermost:v0.8.0-mattermost` and `busybox:1.36`
   into your internal registry, update both `image:` fields in `base/zeroclaw.yaml`, and add
   `imagePullSecrets` if the registry needs auth.
2. **Endpoints** — point `LLM_BASE_URL` and `MM_URL` at internal addresses, and update the
   NetworkPolicy egress `ipBlock`s to match.

No inbound connectivity is required: ZeroClaw connects out to Mattermost over the bot token +
WebSocket, and out to the LLM endpoint.

---

## Alternative: single-daemon multi-agent

v0.8.0 can run many named agents in one daemon — one pod, with an `[agents.<user>]` plus a
`[channels.mattermost.<user>]` block per registered user, all dispatched by name. That is denser
and cheaper, but isolation is logical (shared process, shared node, shared memory backend) rather
than the namespace/network/pod isolation this layout provides. Use it only if you don't need hard
separation between users.
