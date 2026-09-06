| Template      | Type | Rootless | Description |
|---------------|:----:|:--------:|-------------|
| [Core](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#core) | &ndash; | | mandatory administration login |
| [AdGuardHome](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#adguardhome) | Service | | DNS filter + DHCP |
| [ext4 Drives](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#ext4_drives) | Storage | | automatic mounting of ext4 drives |
| [Caddy](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#caddy) | Service | :white_check_mark: | reverse proxy + automatic HTTPS |
| [Jellyfin](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#jellyfin) | Service | :white_check_mark: | media server |
| [Overleaf](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#overleaf) | Service | :white_check_mark: | LaTeX collaborative editor |
| [Forgejo](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#forgejo) | Service | :white_check_mark: | Gitea alternative |
| [Immich](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#immich) | Service | :white_check_mark: | self-hosted photo management (Google Photos-like) |
| [Joplin](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#joplin) | Service | :white_check_mark: | note-taking backend (Google Keep-like) |
| [LiveSync](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#livesync) | Service | :white_check_mark: | Obsidian vault synchronization backend (CouchDB) |

# `core`

Global system-level configuration.

## `core.ssh_authorized_keys`

A list of public SSH keys that will be authorized for SSH access on the host.
By default, the `core` user has no password which means that the only way to access root privileges is through SSH authentication with:
```bash
ssh core@192.168.xxx.xxx
``` 

* **Type:** List of strings
* **Purpose:** Enables SSH authentication for administration.
* **Example:**

  * `ssh-rsa AAAAB3NzaC1yc2EAAAABIwAAAQEAklOUpkDHrfHY17SbrmTIpNLTGK9Tjom/BWDSU
GPl+nafzlHDTYW7hdI4yZ5ew18JH4JW9jbhUFrviQzM7xlELEVf4h9lFX5QVkbPppSwg0cda3
Pbv7kOdJ/MTyBlWXFCR+HAo3FXRitBqxiX1nKhXpHAZsMciLq8V6RjsNAQwdsdMFvSlVK/7XA
t3FaoJoAsncM1Q9x5+3V0Ww68/eIFmb1zuUFljQJKprrX88XypNDvjYNby6vw/Pb0rwert/En
mZ+AW4OZPnTPI89ZPmVMLuayrD2cE86Z/il8b+gw3r3+1nKatmIkjn2so1d01QraTlMqVSsbx
NrRFi9wrf+M7Q== schacon@mylaptop.local`

---

# `adguardhome`

Configuration for the AdGuard Home service, including networking and versioning.

AdGuard Home DNS and DHCP features are best suited to a **macvlan** network, where the container behaves as an independent device on the local network.

This allows AdGuard Home to bind to:

* Port **53** (DNS), which is already used by `systemd-resolved` on the FCOS host
* Port **67** (DHCP server)

Before enabling AdGuard Home’s DHCP feature, you should disable any other DHCP server on your local network.

After AdGuard Home has issued IP leases to all local devices, you may re-enable another DHCP server on a **different IP range** as a fallback, in case the home server becomes unavailable.

Devices that already hold a lease will typically attempt to renew it from the same DHCP server at approximately **50% of the lease duration**. If that fails, they will behave like new devices at around **87.5% of the lease duration**, broadcasting a DHCP request and accepting the first valid offer received.

In practice, a locally hosted AdGuard Home instance often responds faster than ISP-provided routers, but this behavior should not be relied upon as a strict guarantee.

> **Note:** macvlan networks isolate containers from the host by default. The FCOS host will not be able to directly communicate with the AdGuard Home container unless additional networking is configured.

## `adguardhome.image`

The image of AdGuard Home to deploy.

* **Type:** String
* **Example:** `docker.io/adguard/adguardhome:latest`

## `adguardhome.macvlan`

Macvlan network configuration allowing AdGuard Home to appear as a separate device on the LAN.

### `adguardhome.macvlan.interface`

The physical network interface used for the macvlan network.

* **Type:** String
* **Example:** `eth0`

### `adguardhome.macvlan.subnet`

The subnet assigned to the macvlan network.

* **Type:** CIDR notation string
* **Example:** `192.168.0.0/24`

### `adguardhome.macvlan.gateway`

The default gateway for the macvlan network.

* **Type:** IP address
* **Example:** `192.168.0.1`

## `adguardhome.ip`

Static IP address assigned to the AdGuard Home instance.

* **Type:** IP address
* **Example:** `192.168.0.10`

> **Note:** Ensure this IP is not and cannot be used by another device, e.g. it is not part of any DHCP IP range.

---

# `ext4_drives`

List of ext4-formatted storage devices to be automatically mounted when available.

### `ext4_drives[].uuid`

The UUID of the block device to mount.
It uniquely identifies a filesystem on a specific partition (i.e. a block device).

You can use:
```bash
lsblk
```
to list connected block devices and partitions, then, replacing `xxx` as appropriate:
```bash
sudo blkid /dev/xxx
```
to obtain the UUID of the desired filesystem.

* **Type:** String
* **Purpose:** Ensures consistent device identification across reboots.

## `ext4_drives[].mount_point`

Filesystem path where the drive will be mounted.

On FCOS, the root filesystem is immutable and writable storage is limited to `/var`.
For this reason, mount points **must** reside under `/var`.

* **Type:** Absolute path
* **Example:** `/var/hdd`

## `ext4_drives[].placeholder_folders`

Directories to be created under the mount point on the host system.

These directories act as placeholders when the device is not present at boot, allowing containers that bind-mount these paths to start normally.
If the device becomes available later, it will be mounted automatically and its contents will transparently shadow the placeholder directories.

* **Type:** List of directory names
* **Purpose:** Subdirectories of the mounted drive for which placeholders should exist.
* **Examples:**

  * `Movies`
  * `Shows`
  * `Music`
  * `Photos`

---

# `caddy`

Configuration for the Caddy reverse proxy.

## `caddy.image`

The image of the Caddy server to deploy.

* **Type:** String
* **Example:** `docker.io/library/caddy:2.10`

## `caddy.http_port`

Port to listen for HTTP requests.
TCP connections are forwarded to Caddy via a UNIX socket for improved performance.

* **Type:** Integer
* **Example:** `80`

## `caddy.https_port`

Port to listen for HTTPS requests.
TCP (and UDP for QUIC/HTTP-3) connections are forwarded to Caddy via UNIX sockets.

* **Type:** Integer
* **Example:** `443`

## `caddy.https_redirections`

List of HTTPS virtual hosts and their corresponding internal services.  
By default, Caddy will automatically request an SSL certificate from Let’s Encrypt for each configured route.

> **Note:** If you reprovision your system multiple times, consider commenting out the HTTPS redirection. Excessive certificate requests may cause Let’s Encrypt to temporarily block your IP.

### `caddy.https_redirections[].route`

Public domain name handled by Caddy.

* **Type:** Fully qualified domain name
* **Example:** `"jellyfin.mydomain.com"`

### `caddy.https_redirections[].internal_port`

Internal HTTP port where the backend service is exposed.

* **Type:** Integer
* **Example:** `3002`

---

# `jellyfin`

Initial configuration for the Jellyfin media server.

## `jellyfin.image`

The image of Jellyfin to deploy.

* **Type:** String
* **Example:** `docker.io/jellyfin/jellyfin:10`

## `jellyfin.http_port`

Port to listen for HTTP requests.
TCP connections are forwarded to the UNIX socket created by Jellyfin **inside the container** (and bind mounted to the host) using a systemd service running `socat`.
This typically doubles the throughput compared to standard container port binding.

* **Type:** Integer
* **Example:** `3002`

## `jellyfin.media_volumes`

List of bind mounts for media libraries.

* **Type:** List of volume mappings
* **Purpose:** Provides read-only access to host media directories.
* **Format:**
  `host_path:container_path:options`
* **Example:** `/var/hdd/Movies:/media/Movies:Z`

## `jellyfin.self_url`

Public URL advertised by Jellyfin to clients.

* **Type:** Domain name
* **Example:** `jellyfin.mydomain.com`

---

# `overleaf`

Configuration for the Overleaf (ShareLaTeX) service.

## `overleaf.mongo_image`

The image of MongoDB used by Overleaf.

* **Type:** String
* **Example:** `docker.io/mongo:8.0`

## `overleaf.redis_image`

The image of Redis used by Overleaf.

* **Type:** String
* **Example:** `docker.io/library/redis:7.4`

## `overleaf.sharelatex_image`

The image for the Overleaf application (named ShareLaTeX for historical reasons).

* **Type:** String
* **Example:** `docker.io/rigon/sharelatex-full:6.0.0`

## `overleaf.http_port`

Port to listen for HTTP requests.

* **Type:** Integer
* **Example:** `3004`

## `overleaf.app_name`

Display name of the Overleaf instance.

* **Type:** String
* **Example:** `My Overleaf`

## `overleaf.self_url`

Public URL advertised by Overleaf to clients.

* **Type:** Domain name
* **Example:** `overleaf.mydomain.com`

## `overleaf.admin_email`

Administrator email login for Overleaf.
After the first boot, you have to log in as the `u_overleaf` user (cf. [Maintenance wiki page](https://github.com/fhamonic/fcos-homeserver/wiki/Maintenance)) and run:
```bash
./create_admin.sh
```
Then Ctrl+click or go to the generated URL and set a password.  
Additional users can then be created from the Overleaf dashboard.

* **Type:** Email address
* **Purpose:** Used for system notifications and administrative access.

---

# `forgejo`

Configuration for the Forgejo Git service.

## `forgejo.image`

The image of Forgejo to deploy.

* **Type:** String
* **Example:** `codeberg.org/forgejo/forgejo:13`

## `forgejo.http_port`

Port to listen for HTTP requests.

* **Type:** Integer
* **Example:** `3005`

## `forgejo.ssh_port`

SSH port for Git operations.

* **Type:** Integer
* **Example:** `2222`

---

# `immich`

Configuration for the Immich photo management service.

## `immich.postgres_image`

The image of PostgreSQL to deploy, including vector extension support.

* **Type:** String

## `immich.valkey_image`

The image of Valkey (Redis-compatible datastore) to deploy.

* **Type:** String
* **Example:** `docker.io/valkey/valkey:8`

## `immich.immich_ml_image`

The image of the Immich Machine Learning service to deploy.
This may be omitted to disable the feature.

* **Optional**
* **Type:** String
* **Example:** `ghcr.io/immich-app/immich-machine-learning:v2`

## `immich.immich_image`

The image of the Immich server to deploy.

* **Type:** String
* **Example:** `ghcr.io/immich-app/immich-server:v2`

## `immich.http_port`

Port to listen for HTTP requests.

* **Type:** Integer
* **Example:** `3006`

## `immich.host_drive_type`

Type of host storage used for metadata (e.g. database and cache), **not** photos.

* **Type:** String
* **Values:** `SSD` or `HDD`

## `immich.photos_volume`

The directory to bind mount where photos are stored.

* **Type:** Absolute path
* **Example:** `/var/hdd/Photos`

---

# `joplin`

Configuration for the Joplin Server.

## `joplin.postgres_version_tag`

PostgreSQL version used by Joplin.

* **Type:** String or integer
* **Example:** `16`

## `joplin.joplin_version_tag`

Version of the Joplin Server application.

* **Type:** String
* **Example:** `3.5`

## `joplin.http_port`

Port to listen for HTTP requests.

* **Type:** Integer
* **Example:** `3007`

## `joplin.self_url`

Public URL advertised by Joplin to clients.

* **Type:** Domain name
* **Example:** `joplin.mydomain.com`

---

# `livesync`

Configuration for the CouchDB backend of the [Obsidian Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) plugin.

The plugin synchronizes Obsidian vaults between devices through a CouchDB database.
This template deploys a single CouchDB container, applies the settings expected by the plugin (mandatory authentication, CORS for the Obsidian desktop and mobile apps, raised request and document size limits) and creates the vault database at first boot, so the upstream initialization script does not need to be run.

CouchDB is exposed over plain HTTP on the internal port and is meant to be published through a [Caddy](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#caddy) HTTPS redirection.

Once the server is up, in Obsidian, install the **Self-hosted LiveSync** community plugin and enter the remote database settings:

* **URI:** `https://livesync.mydomain.com` (the Caddy route)
* **Username** / **Password:** as configured below
* **Database name:** as configured below

Enabling **End-to-End Encryption** with a passphrase is recommended since the vault content is otherwise stored in clear on the server.

> **Note:** The credentials below are those of the CouchDB administrator account, which is also the account used by the plugin, as in the upstream setup guide.

## `livesync.image`

The image of CouchDB to deploy.

* **Type:** String
* **Example:** `docker.io/library/couchdb:3.5`

## `livesync.http_port`

Port to listen for HTTP requests.

* **Type:** Integer
* **Example:** `3010`

## `livesync.username`

Username of the CouchDB administrator account.

* **Type:** String
* **Purpose:** Used by the Obsidian plugin to authenticate.
* **Example:** `admin`

## `livesync.password`

Password of the CouchDB administrator account.

* **Type:** String
* **Purpose:** Used by the Obsidian plugin to authenticate.
* **Example:** `L0NgP@SsW0rD`

## `livesync.database`

Name of the CouchDB database holding the vault, created automatically at first boot.
One database can hold one vault; additional vaults require additional databases, which can be created from the CouchDB web interface at `https://livesync.mydomain.com/_utils`.

* **Type:** String
* **Example:** `obsidiannotes`
