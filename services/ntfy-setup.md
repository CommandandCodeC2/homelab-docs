# Ntfy Self-Hosted Setup

## Overview

Self-hosted ntfy instance to enable push notifications from a scheduled remote agent.
Required because the cloud agent environment blocks outbound requests to `ntfy.sh`,
but can reach public custom domains.

---

## Container Setup

- **Image:** `binwiederhier/ntfy`
- **Host:** Docker VM, port `8080`
- **Compose file:** `~/Containers/ntfy/docker-compose.yml`
- **Config method:** Environment variables (not `server.yml`)

### docker-compose.yml

```yaml
services:
  ntfy:
    image: binwiederhier/ntfy
    container_name: ntfy
    command: serve
    environment:
      - TZ=UTC
      - NTFY_BASE_URL=https://notify.yourdomain.com
      - NTFY_AUTH_FILE=/var/cache/ntfy/auth.db
      - NTFY_AUTH_DEFAULT_ACCESS=deny-all
      - NTFY_UPSTREAM_BASE_URL=https://ntfy.sh
    volumes:
      - /opt/ntfy/cache:/var/cache/ntfy
      - /opt/ntfy/etc:/etc/ntfy
    ports:
      - "8080:80"
    restart: unless-stopped
```

---

## Nginx Proxy Manager

- **Domain:** `notify.yourdomain.com` → `<docker-host-ip>:8080`
- **SSL:** Enabled (Let's Encrypt)
- **WebSocket support:** Must be enabled — without it, the iOS app receives HTTP 400
  and cannot register for APNs push

---

## Authentication

- **Default access:** `deny-all` — all publish and subscribe requests require credentials
- **Auth database:** persisted at `/opt/ntfy/cache/auth.db` (survives container restarts)
- **Topic:** `<your-topic-name>`

### User setup commands

```bash
# Add a publisher user
docker exec -it ntfy ntfy user add --role=user <username>

# Grant read-write access to your topic
docker exec -it ntfy ntfy access <username> <topic> read-write

# Generate an access token (use this in API calls instead of a password)
docker exec -it ntfy ntfy token add <username>
```

---

## Scheduled Agent Integration

The notification is sent by a scheduled remote agent using a `curl` POST:

```bash
curl -s -o /dev/null -w "%{http_code}" -X POST \
  -H "Authorization: Bearer <your-ntfy-token>" \
  -H "Title: Your Title - $(date '+%B %d, %Y')" \
  -H "Priority: default" \
  -H "Tags: shield,computer" \
  -H "Content-Type: text/plain" \
  --data-binary "MESSAGE_BODY_HERE" \
  https://notify.yourdomain.com/<topic>
```

A `200` response confirms delivery.

---

## iOS Push Notifications

ntfy uses `ntfy.sh` as an APNs upstream proxy for self-hosted servers.
When the iOS app subscribes to a self-hosted topic, it registers the device's
APNs token with ntfy.sh against a SHA-256 hash of `base-url + topic`.
When the server receives a message, it sends a poll request to ntfy.sh,
which triggers the APNs push to the device.

### iOS app setup

1. **Settings → Accounts → Add account** → `https://notify.yourdomain.com` → enter credentials
2. **Subscribe** to your topic with "Use another server" enabled
3. Leave the app open for ~10 seconds after subscribing to allow APNs registration to complete

### Troubleshooting iOS push

| Symptom | Fix |
|--------|-----|
| Notifications only appear when app is opened | WebSocket support not enabled in NPM — enable it in the proxy host settings |
| Push works on one device but not another | Stale APNs token — delete and reinstall the ntfy app to force fresh registration |
| No notifications at all | Check iOS Settings → ntfy → Notifications and Background App Refresh |

---

## Gotchas

- **WebSocket support in NPM is required.** Without it, the iOS app's WebSocket upgrade
  request is rejected (HTTP 400), preventing APNs token registration.
- **Environment variables, not config file.** Setting `base-url` in `server.yml` did not
  populate the `/v1/config` endpoint correctly in testing. Using `NTFY_BASE_URL` env var
  worked for server-side hash computation even though `/v1/config` still shows `base_url: ""`.
- **Stale APNs token.** If a device previously used ntfy.sh directly, switching to a
  self-hosted server requires reinstalling the ntfy app to get a fresh APNs token.
- **Winter clock change.** If your cron schedule targets a local time, remember to update
  it when DST ends (e.g. CEST UTC+2 → CET UTC+1 shifts the UTC cron by one hour).
