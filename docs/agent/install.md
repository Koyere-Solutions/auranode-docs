---
slug: /agent/install
title: Install the agent
sidebar_label: Install
---

# Install the agent

You need a server credential. In the panel, go to **Servers → Add server**; you'll get a
token that looks like `ant_…`.

The value may only be displayed while you add the server, but it is **not a single-use
token**. The agent stores it and uses it to authenticate until you rotate the credential or
delete the server. Treat it like a password: do not paste it into a shell command, ticket,
chat message or log.

## One‑line install

Run this on the server, as root:

```bash
curl -fsSL https://get.auranode.app/agent | sudo bash
```

The installer prompts for the credential through `/dev/tty` with echo disabled. This keeps
the value out of shell history, process arguments and the downloaded script's standard
input. For unattended automation, inject `AURANODE_TOKEN` from your secret manager; do not
store a literal token in the job definition or repository.

The installer:

1. Detects your architecture (`amd64` / `arm64` / `armv7`).
2. Resolves the **latest** release and downloads the matching tarball from GitHub.
3. **Verifies the binary's SHA‑256** against the release's `checksums.txt` (the install
   aborts if it doesn't match).
4. Creates the `auranode` system user, the config/data/log directories, and a hardened
   `systemd` service.
5. Enables and starts the service.

The server should appear in your panel within a few seconds.

:::warning If a token was exposed
Rotate it in the panel, update `/etc/auranode/agent.env` with the replacement using a
root-only editor, and restart `auranode-agent`. Removing it from shell history does not make
an already exposed credential safe again.
:::

## What gets installed

| Path | Purpose |
| --- | --- |
| `/usr/local/bin/auranode-agent` | The agent binary |
| `/etc/auranode/agent.env` | Token + backend URL (mode `600`, owner `root:auranode`) |
| `/var/lib/auranode/` | Local buffer database |
| `/var/log/auranode/` | Agent logs |
| `/etc/systemd/system/auranode-agent.service` | The service unit |

## Pinning a version

By default the installer picks the latest release. To install a specific version:

```bash
curl -fsSL https://get.auranode.app/agent | \
  AURANODE_AGENT_VERSION=v1.13.2 sudo -E bash
```

## Verify it's running

```bash
systemctl status auranode-agent
journalctl -u auranode-agent -f
```

## Uninstall

```bash
sudo systemctl disable --now auranode-agent
sudo rm -f /usr/local/bin/auranode-agent /etc/systemd/system/auranode-agent.service
sudo rm -rf /etc/auranode /var/lib/auranode /var/log/auranode
sudo userdel auranode
```

Then remove the server from your panel.

## Next

- [Updating the agent](/agent/updates)
- [The systemd service](/agent/service)
- [Bounded privileged mode](/agent/privileged)
