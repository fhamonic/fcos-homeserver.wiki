# SSH

All administrative access to the FCOS home server should be performed from the machine using the **registered SSH key**, replace xxx as appropriate:

```bash
ssh core@192.168.xxx.xxx
```

---

## Service Users

Each service runs under its own **dedicated user** and group:

* Usernames are prefixed with `u_`
* Group names are prefixed with `g_`

These service users:

* Do **not** have SSH keys or passwords
* Can only be accessed from the host via `machinectl`:

```bash
sudo machinectl --uid=u_jellyfin shell
```

> This opens a shell in the context of the service’s user, allowing inspection and debugging.

---

## Viewing Service Status and Logs

Once logged in as a service user:

* Check **service status**:

```bash
systemctl --user status
```

* View **service logs**:

```bash
journalctl --user
```

> **Tip:** Use `journalctl` [filtering options](https://man7.org/linux/man-pages/man1/journalctl.1.html#FILTERING_OPTIONS) or `grep` to locate relevant entries quickly.

---

## Modifying Service Containers

To update or tweak a service container:

1. Edit the Quadlet configuration file:

```bash
nano .config/containers/systemd/jellyfin.container
```

2. Reload the systemd user daemon:

```bash
systemctl --user daemon-reload
```

3. Restart the service:

```bash
systemctl --user restart jellyfin
```
