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
| [Homepage](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#homepage) | Service | :white_check_mark: | Customizable dashboard listing the server's services and bookmarks |
| [Stalwart](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#stalwart) | Service | :white_check_mark: | outgoing mail relay for the other services (SMTP submission + DKIM) |
| [Prometheus](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#prometheus) | Service | :white_check_mark: | metrics collection and time series database, backing the Homepage widgets |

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

## `caddy.https_redirections[].redirect_to`

Target of a permanent HTTP redirect for the route, instead of a reverse proxy. Caddy placeholders such as `{uri}` are allowed.

* **Type:** String
* **Example:** `https://home.mydomain.com{uri}`

## `caddy.https_redirections[].custom`

Caddy directives inserted verbatim into the route's site block, for anything `internal_port` and `redirect_to` cannot express. Exactly one of `internal_port`, `redirect_to` or `custom` must be set per route. Remember that Caddy orders directives itself (`respond` runs before `reverse_proxy`), so scope `respond` with a matcher.

* **Type:** Multi-line string
* **Example:**
  ```
  @public not remote_ip 192.168.0.0/24
  respond @public 403
  reverse_proxy host.containers.internal:3008
  ```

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

---

# `homepage`

Configuration for [Homepage](https://gethomepage.dev/), a static dashboard that lists your services, bookmarks and status widgets. The container runs as the image's unprivileged `node` user, mapped to `u_homepage` on the host. Its configuration directory is `/home/u_homepage/config`: Homepage fills it with default `settings.yaml`, `services.yaml`, `bookmarks.yaml` and `widgets.yaml` files on first start, and changes made there as `u_homepage` are applied live without a restart. Expose it through Caddy with a `caddy.https_redirections` route pointing at `homepage.http_port`, and list that route in `homepage.allowed_hosts`.

> **Note:** Homepage has no authentication of its own. Only expose it behind Caddy on a host name you control, and keep widget API keys in `homepage.environment` (as `HOMEPAGE_VAR_*` variables referenced from the YAML files) rather than in the config files themselves. The Docker socket integration is not supported here: a rootless Podman socket would only see the Homepage container, so use each service's API integration instead.

## `homepage.image`

The image of Homepage to deploy.

* **Type:** String
* **Example:** `ghcr.io/gethomepage/homepage:v1`

## `homepage.http_port`

Port to listen for HTTP requests.

* **Type:** Integer
* **Example:** `3011`

## `homepage.allowed_hosts`

Host names Homepage accepts requests for, joined into the required `HOMEPAGE_ALLOWED_HOSTS` variable. Include the Caddy route and, if you access it directly, `<server-ip>:<http_port>`.

* **Type:** List of Strings
* **Example:** `[home.mydomain.com, 192.168.0.11:3011]`

## `homepage.environment`

Optional extra environment variables passed to the container, typically `HOMEPAGE_VAR_*` secrets referenced as `{{HOMEPAGE_VAR_*}}` in the YAML configuration files.

* **Type:** Map of String to String
* **Purpose:** Keep API tokens out of the configuration directory.
* **Example:** `{ HOMEPAGE_VAR_JELLYFIN_KEY: <MY API TOKEN> }`

## `homepage.services`

Services of this repository to list on the dashboard, each with its status widget. The key is the template name (`adguardhome`, `forgejo`, `immich`, `jellyfin`, `prometheus`, `wg_easy`): the widget type, icon and description come from a built-in catalog. `href` is the link of the tile and `port` the internal port of the service, reached as `host.containers.internal:<port>` (or give a complete `url`). The tile can be adjusted with `name`, `group` (`Services` by default), `icon` and `description`; every other key (`key`, `username`, `password`, `fields`...) is passed through to the [widget](https://gethomepage.dev/widgets/) as-is.

* **Type:** Map of Maps
* **Example:**
  ```yaml
  services:
    jellyfin:
      href: https://jellyfin.mydomain.com
      port: 3002
      key: <JELLYFIN API KEY>
    prometheus:
      href: https://prometheus.mydomain.com
      port: 3013
  ```

## `homepage.custom_services`

Additional tiles written in Homepage's own [service format](https://gethomepage.dev/configs/services/): a `name`, an optional `group` (`Services` by default) and any service key (`href`, `icon`, `description`, `siteMonitor`, `widget`...), copied verbatim into `services.yaml`. Combined with the [Prometheus](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#prometheus) template, a `prometheusmetric` widget displays any PromQL query on any application that exposes metrics.

* **Type:** List of Maps
* **Example:**
  ```yaml
  custom_services:
    - name: vLLM
      group: Workstation
      href: http://192.168.0.27:8000/v1/models
      icon: mdi-brain
      description: Qwen3.8-27B
      widget:
        type: prometheusmetric
        url: http://host.containers.internal:3013
        metrics:
          - label: Running / waiting
            query: vllm:num_requests_running + vllm:num_requests_waiting
          - label: KV cache used
            query: vllm:kv_cache_usage_perc
            format: { type: number, scale: 100, suffix: " %" }
  ```

---

# `stalwart`

Configuration for the [Stalwart](https://stalw.art) mail server, deployed as the outgoing mail relay of the other services.

A home server usually cannot deliver mail by itself: residential ISPs block outbound port 25 and their address ranges are rejected by the major providers.
This template therefore deploys Stalwart as a *submission* server for the applications of the home server (Forgejo, Joplin, Immich, Overleaf...), which hands every message to the SMTP service of a mail provider (the one hosting the mailboxes of the domain, or a transactional service such as Brevo or Amazon SES) over authenticated submission on port 465 or 587, which are not blocked.
The applications get a single set of credentials, a persistent queue with retries when the provider is unreachable, DKIM signing, and a web administration interface.

Stalwart keeps its whole configuration in its database and only exposes it through its management API, so `stalwart-init.service` runs the setup wizard and applies the relay configuration at first boot:

* setup wizard: hostname, domain, DKIM keys, logs to the journal, no Let's Encrypt certificate (port 443 belongs to Caddy);
* a relay route to the provider, used for every recipient, including the addresses of the domain itself since their mailboxes are hosted by the provider;
* a submission listener (STARTTLS) published on `smtp_port`;
* an account for the applications;
* the administrator password.

The web administration interface is exposed over plain HTTP on the internal port and is meant to be published through a [Caddy](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#caddy) HTTPS redirection at `self_url`: open `https://mail.mydomain.com/admin` and log in as `admin` with `admin_password`.

Each application that sends mail is then configured with:

* **SMTP host:** `host.containers.internal`
* **Port:** `smtp_port`
* **Security:** STARTTLS. The certificate is self-signed, so enable the option of the application that skips certificate verification (`FORCE_TRUST_SERVER_CERT` in Forgejo, `EMAIL_SMTP_TLS_REJECT_UNAUTH=false` in Overleaf, *Ignore certificate errors* in Immich...).
* **Username** / **Password:** `sender.name` / `sender.password`
* **From address:** `sender.name@domain`. Stalwart rejects messages from any other address; the display name is free (`Forgejo <noreply@mydomain.com>`).

DNS records to publish at the DNS provider of the domain:

* **DKIM:** once the service is up, open *Management › Domains* in the web interface, then *View DNS Zone file* on the domain, and copy only the `_domainkey` TXT records. Do not import the whole file: the other records (MX, SPF, MTA-STS...) describe a full mail server hosted at home.
* **DMARC:** `_dmarc.mydomain.com. TXT "v=DMARC1; p=none; rua=mailto:postmaster@mydomain.com"`, tightened to `p=quarantine` once the reports show SPF and DKIM passing.
* **SPF:** no change. Messages leave from the provider, so the SPF record must include the provider, not the home IP address.
* **MX:** no change, incoming mail keeps going to the provider.

> **Note:** Mailbox providers usually require the From address to match the authenticated mailbox and cap the hourly volume (OVH: about 200 messages per hour). In that case set `sender.name` to the local part of the mailbox given in `relay.username`. Transactional services accept any address of a verified domain.

> **Note:** Stalwart checks passwords against a strength policy (zxcvbn score of at least 3); a weak `admin_password` or `sender.password` makes `stalwart-init.service` fail, with the reason in `journalctl --user -u stalwart-init.service`. The service can be started again once the password has been changed.

> **Note:** Automatic DKIM key rotation requires DNS management by Stalwart through the API of the DNS provider, which can be enabled later from the domain settings; until then the initial keys stay in use.

## `stalwart.image`

The image of Stalwart to deploy.

* **Type:** String
* **Example:** `docker.io/stalwartlabs/stalwart:v0.16`

## `stalwart.http_port`

Port to listen for HTTP requests (web administration interface).

* **Type:** Integer
* **Example:** `3012`

## `stalwart.smtp_port`

Port to listen for SMTP submissions from the applications (STARTTLS).

* **Type:** Integer
* **Example:** `2525`

## `stalwart.self_url`

Public hostname of the server.

* **Type:** String
* **Purpose:** Caddy route of the web interface, to which the web login is bound; also used in SMTP greetings and message headers.
* **Example:** `mail.mydomain.com`

## `stalwart.domain`

Mail domain of the applications, created in Stalwart with its DKIM keys.

* **Type:** String
* **Example:** `mydomain.com`

## `stalwart.admin_password`

Password of the `admin` account of the web interface.

* **Type:** String
* **Example:** `Sunny-Meadow-Cactus-42`

## `stalwart.relay.host`

SMTP server of the mail provider to which every message is handed.

* **Type:** String
* **Example:** `smtp.mail.ovh.net`

## `stalwart.relay.port`

Port of the provider's SMTP server: `465` for implicit TLS, any other value for STARTTLS.

* **Type:** Integer
* **Example:** `465`

## `stalwart.relay.username`

Username to authenticate with the provider, usually the full address of the mailbox.

* **Type:** String
* **Example:** `me@mydomain.com`

## `stalwart.relay.password`

Password to authenticate with the provider.

* **Type:** String
* **Purpose:** Passed to the container as an environment variable read by the relay route, so it can be changed without touching the database.
* **Example:** `<PROVIDER MAILBOX PASSWORD>`

## `stalwart.sender.name`

Name of the Stalwart account used by the applications, whose address is `sender.name@domain`.

* **Type:** String
* **Purpose:** SMTP username of the applications and local part of their From address.
* **Example:** `noreply`

## `stalwart.sender.password`

Password of the account used by the applications.

* **Type:** String
* **Example:** `Sunny-Meadow-Cactus-42`

---

# `prometheus`

Configuration for [Prometheus](https://prometheus.io/), a metrics collector and time series database. Each job of `prometheus.jobs` scrapes a static list of `host:port` targets over HTTP (`/metrics` by default) every `scrape_interval`, and the samples are kept for `retention` in a named volume. Prometheus also scrapes itself. The generated `/home/u_prometheus/config/prometheus.yml` is bind-mounted read-only into the container: edit it as `u_prometheus` and Prometheus re-reads it within 30 seconds, no restart needed.

Its purpose in this repository is to feed the [Homepage](https://github.com/fhamonic/fcos-homeserver/wiki/Templates#homepage) dashboard: a `prometheus` entry in `homepage.services` shows the targets up and down, and an entry of `homepage.custom_services` with a `prometheusmetric` widget displays the result of any PromQL query, for any application exposing metrics (see there).

> **Note:** Prometheus has no authentication and its web interface lets anyone query the collected data. Homepage reaches it on `host.containers.internal:<http_port>` without any Caddy route, so either do not publish it at all or use a `custom` route restricted to the local network, as in the example `metaconfig.yaml` (`@public not remote_ip 192.168.0.0/24` followed by `respond @public 403`).

## `prometheus.image`

The image of Prometheus to deploy.

* **Type:** String
* **Example:** `docker.io/prom/prometheus:v3`

## `prometheus.http_port`

Port to listen for HTTP requests (web interface and API).

* **Type:** Integer
* **Example:** `3013`

## `prometheus.retention`

How long samples are kept before being deleted from the data volume.

* **Type:** String (Prometheus duration: `y`, `w`, `d`, `h`, `m`, `s`)
* **Example:** `30d`

## `prometheus.scrape_interval`

Interval between two scrapes of a target, for the jobs that do not set their own.

* **Type:** String (Prometheus duration)
* **Example:** `15s`

## `prometheus.jobs`

Scrape jobs, one per monitored application. Each job has a `name` (the `job` label of its series) and a list of `targets` (`host:port`). An optional `labels` map is attached to every series of the job, and any other key is copied as-is into the generated `scrape_config` (`scrape_interval`, `metrics_path`, `scheme`, `basic_auth`, `params`..., see the [Prometheus configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config)).

* **Type:** List of Maps
* **Example:**
  ```yaml
  jobs:
    - name: vllm
      targets:
        - 192.168.0.27:8000
      scrape_interval: 5s
  ```
