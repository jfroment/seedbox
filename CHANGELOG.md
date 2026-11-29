# v3.1.0 (work in progress)

## New features ✨

* [**Traefik**] New ``mtls: optional`` value on rules: a client certificate is required from outside, but not from your private networks (the ranges of your ``internal-only`` middleware: LAN, VPN such as Netbird). One host for both cases, for example Vaultwarden reachable from anywhere with a certificate, and without one at home. Requires ``internalOnly: false``. The script adds a local entrypoint (``mtls-check``) to the generated ``traefik.yaml``. See [Certificate required from outside only](doc/apps/vaultls.md#certificate-required-from-outside-only).

* [**Traefik**] Several domains: declare your other domains in the new ``domains`` section of ``config.yaml``, then serve a service on one of them with the new ``domain`` parameter of rules (it replaces ``${TRAEFIK_DOMAIN}`` in the host, so ``sonarr.${TRAEFIK_DOMAIN}`` becomes ``sonarr.otherdomain.com``). Nothing changes if you only have one domain. Each domain can have its own DNS provider for its certificates (``acmeResolver``: the script adds a certificate resolver for it to the generated ``traefik.yaml``), and the certificate resolver of each rule is chosen from its host. See [Several domains](doc/configuration.md#several-domains).
* [**Traefik**] Wildcard certificates: ``wildcard: true`` on a domain of ``domains`` (your main domain too, with ``${TRAEFIK_DOMAIN}`` as name) asks for one certificate for all its subdomains. See [Wildcard certificate](doc/traefik.md#wildcard-certificate).
* [**Netbird**] Publish services on another domain with an additional proxy: ``netbirdProxy`` on a domain sends its hosts which have no Traefik rule to the proxy of this domain. See [Another domain: an additional proxy](doc/apps/netbird.md#another-domain-an-additional-proxy).

## Bugfixes and improvements ⚙️

* [**Traefik**] ``ACME_MAIL`` was given to Traefik on its command line, which Traefik ignores as soon as it has a configuration file: your Let's Encrypt account had no email. It is now written in the generated ``traefik.yaml``, unless your ``traefik.yaml`` already has one. For the same reason, the ``--entrypoints.secure.http.tls.domains`` arguments suggested by the Netbird documentation had no effect: use ``wildcard`` in ``domains`` instead (see [Netbird requirements](doc/apps/netbird.md#requirements)).
* [**Netbird**] ``traefik-certs-dumper`` now names the files of every certificate ``tls.crt`` and ``tls.key`` (in the directory of its domain, ``*.yourdomain.com/``), instead of naming them after your main domain whatever their domain is. ``netbird-proxy`` reads the new names. If you added your own proxy in a ``compose.override.yaml``, set ``NB_PROXY_CERTIFICATE_FILE=tls.crt`` and ``NB_PROXY_CERTIFICATE_KEY_FILE=tls.key`` on it. On the first run after the update, the proxy may restart a few times until the dumper has written the new files. The previous files (``yourdomain.com.crt`` and ``.key``) are left in ``$HOST_CONFIG_PATH/traefik-certificates``: you can remove them.
* [**Traefik**] Variables of ``.env`` used in hosts (other than ``TRAEFIK_DOMAIN``) are now replaced by their values: they were given to Traefik as ``{{ env "..." }}``, which Traefik could not resolve as they are not in its environment.
* [**script**] ``.env.concat``, a temporary file of ``run-seedbox.sh`` holding the values of all your environment files (passwords, secrets), was left behind when the script stopped on an error or was interrupted, and was not ignored by git. It is now always removed, and ignored by git.
* [**Netbird**] Environment variables can now be given to the Netbird server (``netbird-server`` container), for example ``NB_MCP_ENABLED=true`` to enable its MCP server. They go in the new ``services/netbird/custom/server.env``, created from ``server.sample.env``. The generic ``service.env`` does not apply to Netbird, as none of its containers is named ``netbird``. See [Netbird files](doc/apps/netbird.md#files) and [Services variables](doc/configuration.md#services-variables).
* [**Traefik**] The ``secure`` entrypoint now sets ``readTimeout: "0"`` (and ``idleTimeout: "0"``) in ``traefik.sample.yaml``. Traefik v3 closes requests after 60 seconds by default, which cut the long-lived gRPC streams of Netbird (signal and management) every minute: peers could not negotiate direct connections and services behind ``netbird-proxy`` (Plex for example) became unreachable from time to time. ``tools/sync-templates.sh`` merges the change in your ``services/traefik/custom/traefik.yaml``; if it cannot, add these values under ``entryPoints.secure.transport.respondingTimeouts`` yourself.

# v3.0.0 (The Lighthouse 🗼)

> A new organization, made to be customized without ever conflicting with updates. **Breaking changes**, but the migration is automatic: read the [V3 Migration Guide](doc/UPGRADE_V3.md).

## What's new?

### New organization 🗂️

* [**config**] New ``config.yaml`` format: default values of each service (Traefik rules, dependencies) are now in the service itself (``services/<name>/service.yaml``). You only write what you want to change, and a new ``defaults`` section applies a parameter to all rules. See the [Configuration Guide](doc/configuration.md#configuration-structure-and-parameters).
* [**script**] You never have to edit a file tracked by git anymore, so updates never conflict with your changes. See [Your files and the files of the project](doc/configuration.md#your-files-and-the-files-of-the-project).
  * Customize a bundled service with an override file (``services/<name>/custom/compose.override.yaml``), merged on top of the bundled one. See [Customize a bundled service](doc/configuration.md#customize-a-bundled-service).
  * Traefik configuration files are now yours (``services/traefik/custom/traefik.yaml``, ``middlewares.yaml``, ``tls.yaml``), created from templates (``*.sample.*``) like ``.env`` or ``config.yaml``.
  * The directory mounted in the Traefik container is now generated on each run (``services/traefik/generated-config/``): the script does not modify your ``traefik.yaml`` anymore when ``TRAEFIK_CUSTOM_ACME_RESOLVER`` is set.
* [**script**] One directory per service: ``services/<name>/compose.yaml``, with its default values (``service.yaml``), an optional ``rules.yaml`` (Traefik config file applied when the service is enabled) and its other configuration files.
* [**script**] All your own additions are now in the ``custom`` directory of each service (``services/<name>/custom/``, ignored by git): your changes on a bundled service, your own services (no more ``customFile`` needed) and, for Traefik, your own rules (``services/traefik/custom/rules/``).
* [**config**] ``.env.custom`` is replaced by one environment file per service (``services/<name>/custom/service.env``), without prefix on variables. Services which need or support variables provide a ``service.sample.env``: your file is created from it when you enable the service, required variables (``changeme``) are checked and optional ones are commented. See [Environment variables](doc/configuration.md#environment-variables).
* [**script**] New ``tools/sync-templates.sh`` script, called by ``run-seedbox.sh`` and ``init.sh``: it creates your files from the templates and, when a template changes after an update, merges the change in your file (or warns you if it cannot). Use ``status`` and ``diff`` to see where you stand. See [Templates](doc/configuration.md#templates).
* [**script**] Files generated by the script are now in ``.seedbox/`` (ignored by git) instead of ``services/generated/`` and ``env/``.
* [**script**] The ``local-persist`` Docker plugin is not needed anymore: services mount the directories of ``HOST_CONFIG_PATH`` directly, at the same place as before. Nothing to install as ``root``, and nothing to migrate. Media (``torrents``, ``downloads``, ``documents``) stay shared volumes defined in ``docker-compose.yaml``, plain directories or NFS share.

### New features ✨

* [**Traefik**] New ``internalOnly`` parameter on rules: the service is only reachable from your private networks (``internal-only`` middleware, to adapt in your ``middlewares.yaml``).
* [**Traefik**] Client certificates (mTLS): new ``mtls`` parameter on rules, to restrict a service to the devices which own a certificate you created. The script stops if a rule requires a certificate and no Certificate Authority is found. See [VaulTLS and client certificates](doc/apps/vaultls.md).
* [**Traefik**] Static IP for a service: ``docker-compose.sample.yaml`` has a (commented) ``ipam`` block which keeps a part of the network for static IPs, so no other container can take them. See [Static IP for a service](doc/configuration.md#static-ip-for-a-service).
* [**Traefik**] Traefik is restarted by ``run-seedbox.sh`` when its static configuration (``traefik.yaml``) has changed.
* [**script**] Dependencies between services are declared by services (``requires`` in ``service.yaml``) instead of being hard-coded in the script.
* [**config**] ``config.yaml`` is now checked: the script stops on any unknown parameter, so a typo (``interalOnly``...) cannot silently leave a service unprotected. Parameters are described in a new ``config.schema.json``, which also gives completion and validation in editors supporting YAML schemas. It is generated by the new ``tools/generate_schema.py``.
* [**script**] ``run-seedbox.sh`` can be called from any directory (cron, absolute path...).
* [**script**] The script does not read ``.env`` on its own anymore: it asks Docker Compose for the values, so both always see the same ones (quotes, special characters...).
* [**script**] The name of the Docker Compose project is now always ``seedbox`` instead of the name of the directory: the directory of the seedbox can be renamed or moved.
* [**script**] Missing directories of services (in ``HOST_CONFIG_PATH``) and of media volumes are created by the script, owned by the user of the containers (``PUID`` and ``PGID``) instead of ``root``.
* [**Nextcloud**] ``tools/init-setup-nextcloud.sh`` reads its variables from the environment files of ``mariadb`` and ``nextcloud``.
* [**script**] The installed version is saved in ``.seedbox/version``, to make future migrations reliable.
* [**script**] Clear error when the docker-compose file of a service does not exist.

### New services 💫

All disabled by default in ``config.sample.yaml``, except Seerr.

* ``Jellyfin``: [Media streaming](https://github.com/jellyfin/jellyfin)
* ``Seerr``: [Content requests](https://github.com/seerr-team/seerr), which replaces Overseerr and Ombi
* ``Actual Budget``: [Personal finance](https://github.com/actualbudget/actual)
* ``Mealie``: [Recipes manager](https://github.com/mealie-recipes/mealie)
* ``Stirling PDF`` and ``BentoPDF``: PDF tools
* ``Vaultwarden``: [Passwords manager](https://github.com/dani-garcia/vaultwarden)
* ``VaulTLS``: [Client certificates management](https://github.com/7ritn/VaulTLS), see [documentation](doc/apps/vaultls.md)
* ``FileBrowser Quantum``: [Files explorer](https://github.com/gtsteffaniak/filebrowser), which replaces Filebrowser under the same service name (``filebrowser``), see [documentation](doc/apps/filebrowser.md)
* ``Dockhand``: Containers management, which replaces Portainer, see [documentation](doc/apps/dockhand.md)
* ``Wireguard``: [VPN server](https://github.com/linuxserver/docker-wireguard)
* ``Netbird``: [Mesh VPN and public reverse proxy with access control](https://github.com/netbirdio/netbird), with CrowdSec and automatic export of Traefik certificates (**experimental**, see [documentation](doc/apps/netbird.md))

## Bugfixes and improvements ⚙️

* [**Jackett**] Fix: Jackett had access to the whole config directory and changed the owner of the files of all other services each time it started. It now only uses its own directory (same place as before, nothing to migrate).
* [**ntfy**] Authentication is now enabled (login required, no anonymous access). Create your users with ``NTFY_AUTH_USERS`` in ``services/ntfy/custom/service.env``. New persistent directory: ``$HOST_CONFIG_PATH/ntfy-auth``.
* [**Netdata**] Now runs in host network mode with more access to the host (processes, logs, disks) for complete metrics. As a consequence it is not exposed through Traefik anymore: use ``http://<your-server>:19999``. Image tag is now *latest* instead of *stable*.
* [**Calibre**] ``CALIBRE_PASSWORD`` variable is removed: it was not applied since v2.2 (and showed a warning on each run). Nothing changes: Calibre is still protected by the http authentication of its Traefik rule (``httpAuth: true`` by default).
* [**FlareSolverr**] Use ``nodriver`` driver.
* [**Traefik**] The Docker socket is now mounted read-only in the Traefik container.
* [**Traefik**] Security headers: deprecated options are replaced in the ``middlewares.yaml`` template (``featurePolicy`` becomes ``permissionsPolicy``, ``browserXssFilter`` is removed).
* [**Nextcloud**] The container has no access to the whole config directory of the seedbox anymore (``/seedbox-config``).
* [**Tautulli**] The container only sees the config directory of Plex (read-only, in ``/plex``) instead of the whole config directory of the seedbox.
* All services now use the ``unless-stopped`` restart policy: a container you stopped yourself is not started again when Docker restarts.
* [**init**] ``init.sh`` does not create the Docker network anymore: it is created by Docker Compose.
* Removed obsolete tools and guides: ``tools/legacy/``, ``tools/wip/``, ``tools/config-updater/`` (v1 to v2 migration) and the Traefik v1 to v2 guide.
* [**Nextcloud**] MariaDB is now enabled in the sample configuration, as Nextcloud requires it.
* [**init**] Fix #68: ``local-persist`` driver is not installed anymore (see above).
* [**script**] ``CHECK_FOR_OUTDATED_CONFIG`` variable is removed: you are now warned each time a sample file changes, and ``tools/sync-templates.sh diff`` shows you what changed.
* [**doc**] New [V3 Migration Guide](doc/UPGRADE_V3.md), [Netbird](doc/apps/netbird.md), [VaulTLS](doc/apps/vaultls.md), [Dockhand](doc/apps/dockhand.md), [FileBrowser Quantum](doc/apps/filebrowser.md) and [Plex](doc/apps/plex.md) guides. [Configuration Guide](doc/configuration.md) rewritten for the new organization.
* Fix typos in ``.env.sample`` and broken links in ``README.md``.

## Upgrade notes ⚠️

* ``./run-seedbox.sh`` migrates your installation automatically (``config.yaml``, ``.env.custom``, your own services and Traefik files). Your previous ``config.yaml``, ``.env.custom`` and ``traefik/`` directory are saved in ``.seedbox/backup/``.
* If you edited files tracked by git in ``services/`` or ``traefik/``, ``git pull`` will refuse to update them: see [this section](doc/UPGRADE_V3.md#if-git-pull-fails). Your changes in ``traefik/traefik.yaml`` and ``traefik/custom/*.yaml`` are not carried over: report them in ``services/traefik/custom/``.
* [**Removed services**] ``Overseerr``, ``Readarr``, ``Ombi``, ``Homarr`` and ``Portainer`` are not bundled anymore: these projects are discontinued, or replaced here by another service. If one of them is enabled in your ``config.yaml``, the script stops because its file does not exist anymore.
  * Replacements: Seerr for Overseerr and Ombi (rename ``overseerr`` to ``seerr``, and see the [Seerr migration guide](https://docs.seerr.dev/migration-guide) to keep your data), Dockhand for Portainer, Homepage or Heimdall for Homarr.
  * Still need one of them? Keep it as your own service, in one command: see [Removed services](doc/UPGRADE_V3.md#after-the-migration) and [Add your own service](doc/configuration.md#add-your-own-service).
* [**Filebrowser**] The original Filebrowser is discontinued (archived repository): the ``filebrowser`` service now runs FileBrowser Quantum. It is another application, so users, settings and shares are not migrated (your files are not affected). A password is now required for its ``admin`` user (``services/filebrowser/custom/service.env``, the script asks for it), its data is in ``$HOST_CONFIG_PATH/filebrowser-quantum`` and its default rule has no http authentication anymore, as the application has its own. See [its documentation](doc/apps/filebrowser.md#coming-from-the-previous-filebrowser).
* [**Docker Compose**] Docker Compose v2 (``docker compose`` command, 2.27.2 or above) is now required. The ``DOCKER_COMPOSE_BINARY`` variable is removed and the old ``docker-compose`` binary is not supported anymore.
* [**Docker Compose**] If the directory of your seedbox is not named ``seedbox``, the new project name requires to remove and create all containers again (not their data): the script asks you before doing it. Set ``COMPOSE_PROJECT_NAME`` in your ``.env`` to keep the previous name instead. See the [V3 Migration Guide](doc/UPGRADE_V3.md#after-the-migration).
* [**local-persist**] Your ``docker-compose.yaml`` and your own services may still use volumes of the plugin: they keep working as long as it is installed, and the script lists them. See [how to get rid of it](doc/UPGRADE_V3.md#local-persist-plugin).
* [**script**] Unused Docker images and volumes are not removed anymore after each run, as it applied to the whole host and not only to the seedbox. Set ``DOCKER_PRUNE_AFTER_UPDATE=true`` in your ``.env`` to get the previous behaviour back.
* [**Traefik**] Administration tools are private by default: the default rules of the Traefik dashboard and Dockhand now have ``internalOnly: true`` (like VaulTLS), so they are only reachable from your private networks. Write ``internalOnly: false`` on their rule in ``config.yaml`` to publish them. Installations migrated from v2 are not changed: the migration keeps your Traefik dashboard reachable as before, with an explicit ``internalOnly: false`` that you may want to remove.
* [**Plex**] Its default Traefik rule is removed: Plex uses the network of the host, so Traefik cannot reach it by its name. Use the port ``32400``, or publish it on ``plex.yourdomain.com`` with Netbird: see [Plex documentation](doc/apps/plex.md). Rules you may have for ``plex`` in your ``config.yaml`` are kept by the migration.
* [**Traefik**] HTTP to HTTPS redirection is now global (set on the entrypoint in ``traefik.yaml``) instead of being a middleware on each rule, and generated rules only use the HTTPS entrypoint. ``httpOnly`` rules still work: see [Disable HTTPS completely](doc/configuration.md#disable-https-completely) for the details. The ``redirect-to-https`` middleware, not needed anymore, is removed from ``middlewares.yaml``: if your own Traefik rules use it, remove it from them or add it back in your file.
* [**Netdata**] Its default Traefik rule is removed (see above). If your ``config.yaml`` has rules for ``netdata``, remove them: they cannot reach it anymore.
* [**config**] ``customFile`` is now relative to the directory of the service. Plex hardware transcoding file is now ``compose-hardware-transcoding.yaml`` (updated by the migration).
* [**NFS**] The sample file moved from ``samples/docker-compose.sample.nfs.yaml`` to ``docker-compose.nfs.sample.yaml``. ``samples/`` directory does not exist anymore.
* [**ntfy**] As authentication is now enabled, your clients and scripts must use a user or a token. The http authentication of Traefik is therefore disabled in its default rule (``httpAuth: false``), as both cannot be used together. The migration keeps ``httpAuth: true`` if you had it: remove it from your ``config.yaml``.
* [**Nextcloud** / **Tautulli**] If you used the config directory of the seedbox from these containers (``/seedbox-config`` in Nextcloud, ``/logs`` in Tautulli), add the volume back with an override file (see [Customize a bundled service](doc/configuration.md#customize-a-bundled-service)). In Tautulli, the logs of Plex are now in ``/plex/Library/Application Support/Plex Media Server/Logs``.

# v2.2.2 (The tiny Flame 🔥)

> Yet another bug resolution

## Bugfixes and improvements ⚙️

* [**script**] When no customization where done on Traefik (custom variable beginning with ``TRAEFIK_`` in ``.env.custom``), the ``run-seedbox.sh`` script failed with error:
  ```
  [./run-seedbox.sh] line 320: ./env/traefik.env: No such file or directory
  ```
  This bug was introduced in ``v2.2.1`` release and I'm sorry for it. It should work as expected now.
* [**Flood**] Fix #61
  The feature of Deluge Daemon auth autoconfig was broken since v2.2.0. It should work now and also handle filesystem with different permissions between config directory and media directory.

# v2.2.1 (The little Flame 🔥)

> Bugfix release due to errors on some services after v2.2 release.

## Bugfixes and improvements ⚙️

* [**Portainer**] Remove ``admin`` password auto-configuration. Password is now set on first installation via GUI.
* [**Flood** | **MariaDB** | **Calibre**] Fix variables not taken into account (fix #61)
  * Services which used a ``command`` with environment variables were broken since v2.2 release because app-specific env files are injected with env_file directive in Docker Compose, but some services cannot read from environment variables in their command.

# v2.2 (The Flame 🔥)

## What's new?

### New services 💫

* ``qBittorrent``: [Torrents downloader](https://github.com/qbittorrent/qBittorrent)
  * Use of ``hotio`` build ([documentation here](https://hotio.dev/containers/qbittorrent/)) with VueTorrent and native VPN support (for those who want to avoid gluetun configuration)
  * Use of qBittorrent is recommended over Deluge as the project is more active and its alternative UI setup is easier (no separate container).
* ``Filebrowser``: [Lightweight filebrowser](https://github.com/filebrowser/filebrowser)
* ``Homarr``: [Dashboard](https://github.com/ajnart/homarr)
* ``Homepage``: [Dashboard](https://github.com/gethomepage/homepage) (fix #54)
* ``Mylar``: [Comic Book downloader](https://github.com/mylar3/mylar3)
* ``ntfy``: [Push notifications for your services](https://github.com/binwiederhier/ntfy)
* ``Paperless-ngx``: [Documents management](https://github.com/paperless-ngx/paperless-ngx)

### New features ✨

* Set app-specific environment variables in a dedicated files to load them only for the targeted application.
  See [the documentation](doc/configuration.md#environment-variables) for more details on how it works.
  **Now every app customization is possible**.
* Support Traefik Custom ACME resolver (Cloudflare, OVH, you-name-it...)
  See the [corresponding documentation](doc/traefik.md) to use it.
* Support remote NFS storage for media. Just replace your ``docker-compose.yaml`` by the one in the [samples](samples/docker-compose.sample.nfs.yaml) directory (keep the same ``docker-compose.yaml`` filename). See the [configuration guide section](doc/configuration.md#media-on-nfs-server) to configure properly.

## Bugfixes and improvements ⚙️

* **Gluetun (vpn)**
  * Use ghcr.io image
  * Add ``/dev/net/tun`` mount to container
  * Use non-depracated environment variables
* **Kavita (ebook library management)**
  * Use LinuxServer image and adapt accordingly. Update should be seamless.
* **Overseerr**
  * Use public dns to workaround network issues
* **Plex**
  * Remove useless port bindings as ``network_mode`` is ``host`` for Plex.
* Cleanup old files, refactoring
* Add ``local-persist driver`` installation in init script. It contains a fix which is not (yes) published on the Github official repository.
* Fix ``komga`` default port in config.yaml sample file.
* Docker compose supported version is now at least ``2.27.0``.
* Fix #43: fix warning for jq and output format.
* Refactor ``run-seedbox.sh`` script (use of functions, move code around, tiny fixes...)
* Due to newly added app-specific environment variables, gluetun VPN config and install mode has been refined. Please see the [documentation](doc/configuration.md#vpn) for specific details.
* Add the changelog in ``CHANGELOG.md``.
* Add the current version in ``VERSION``. May be useful later for automatic upgrades between versions.

## ⚠️ Config changes ⚠️

### Nextcloud and DB

MariaDB is now a separate service, and nextcloud is still dependant on it.
In order to enable ``mariadb`` service, either refer to ``config.sample.yaml`` or add the following to your ``config.yaml`` file:

```yaml
# [...]
  - name: mariadb
    enabled: true
    vpn: false
    traefik:
      enabled: false
      rules: []
# [...]
```

### Variables

Due to the refactoring of the app-specific variables (by using ``.env.custom`` file), some old variables present  in ``.env`` must be moved to ``.env.custom`` and prefixed with the service name.

> The ``run-seedbox.sh`` script will detect obsolete configuration in .env and will notify yo and stop to prevent config errors.

If the following variables are present (not commented not absent) in your ``.env`` file, copy it in the new ``.env.custom`` file (either copy the value by using the placeholder already in place in the new file or overriding completely the file).

| Variable in **.env**  | Variable in **.env.custom** |
|---|---|
| Variables starting by ``MYSQL_`` | Add prefix ``MARIADB_`` |
| Variables starting by ``NEXTCLOUD_``| Add **another** ``NEXTCLOUD_`` prefix |
| Variables starting by ``PAPERLESS_`` | Add **another** ``PAPERLESS_`` prefix |
| Variables starting by ``PORTAINER_``| Add **another** ``PORTAINER_`` prefix |
| Variable named ``FLOOD_PASSWORD`` | ``FLOOD_FLOOD_PASSWORD`` |
| Variable named ``CALIBRE_PASSWORD`` | ``CALIBRE_CALIBRE_PASSWORD`` |
| Variable named ``WIREGUARD_ENDPOINT`` | ``GLUETUN_VPN_ENDPOINT_IP`` |
| Variable named ``WIREGUARD_PORT`` | ``GLUETUN_VPN_ENDPOINT_PORT`` |
| Variable named ``WIREGUARD_PUBLIC_KEY`` | ``GLUETUN_WIREGUARD_PUBLIC_KEY`` |
| Variable named ``WIREGUARD_PRIVATE_KEY`` | ``GLUETUN_WIREGUARD_PRIVATE_KEY`` |
| Variable named ``WIREGUARD_PRESHARED_KEY`` | ``GLUETUN_WIREGUARD_PRESHARED_KEY`` |
| Variable named ``WIREGUARD_ADDRESS`` | ``GLUETUN_WIREGUARD_ADDRESSES`` (**plural!**) |

# v2.1 (The Pearl ⚪)

## What's new?
- Plex is now in host network mode. You can safely ignore warnings when Plex image is updated. With host mode, you'll be able to distinct local vs remote connections to Plex in Tautulli (and in Plex dashboard) if your server is at home.
- New services available: [Calibre](https://github.com/linuxserver/docker-calibre) + [Calibre-web](https://github.com/linuxserver/docker-calibre-web) added. They are disabled by default.

## Fixes

- Fix typo in gluetun PGID variable
- Documentation wording edits (thanks again @tromcho)
- Fix #24: now you can add .torrent files in deluge again
- Fix #37: Portainer port + explanation for password generation in .env.sample file
- Fix #32: Now you can specify which ``docker compose`` binary to use. Useful when using ``docker-compose`` binary, even for v2. Defaults to "docker-compose" for retro-compatibility purposes. Please check [.env.sample](.env.sample).
- Fix #20: New documentation in [doc/apps/deluge-flood.md](doc/apps/deluge-flood.md) to explain how deluge must be configured for Flood to work.
- Remove Traefik pilot token, as the feature has been removed from Traefik itself.

# v2.0 (The Swan 🦢)

**Seedbox version 2 is here!** 🔥

Since there are some breaking changes and a configuration structure migration, a major version was mandatory.

## What's new?

* **Configuration change to new YAML format**
  * Run ``config-updater.sh`` to migrate your old services.conf to the new config.yaml format.
  * ⚠️ ``jq`` (v1.5+) and ``yq`` (v4+) are now requirements
  * Easier feature switches
  * If a service is missing, it won't be enabled by default like before. The config is now more declarative.
  * Traefik routing rules are now dynamically generated in a file in Traefik config directory, so no more Docker labels. They became hard to maintain due to all possibilities caused by VPN support or custom files for example.
  * New config syntax documented in the [Configuration Guide](doc/configuration.md#configuration-structure-and-parameters).
* **VPN support**
  * With ``gluetun`` service, you can now place any service behind a VPN.
  * Default gluetun configuration is Wireguard "custom" mode, but see below...
  * More details in the [VPN section of the Configuration Guide](doc/configuration.md#vpn).
* **Support custom services and docker-compose yaml files**
  * Place a docker-compose yaml file in ``services/custom/`` directory, add a service in your config.yaml specifying a ``customFile``, and you are set.
  * Support Plex hardware transcoding using a custom-file, already available in the ``services`` directory (just specify a ``customFile`` on plex service - see [config.sample.yaml](config.sample.yaml)).
  * More details in the [Configuration Guide](doc/configuration.md#add-your-own-service).
* **Support arbitrary Traefik rules**
  * Place a Traefik YAML in ``samples/custom-traefik/`` directory, it will be copied in the Traefik configuration folder.
  * Ideal to forward traffic to other services which do not belong to this seedbox.
  * More details in [this section of the Configuration Guide](doc/configuration.md#integration-with-other-services-custom-traefik-config)
* **Disable certificates for some domains**
  * Using the flag ``httpOnly: true`` on a service, access any service in unsecure mode, delegating certificates management on a higher level (reverse proxy, firewall...). More details in the [Configuration Guide](doc/configuration.md#disable-https-completely).
* **Multiple hosts for any services**
  * The new config structure allows for more customization, for example you can now have many routes on the same service. Let's say, a local unsecured route + a secured one for remote access. Or anything you want.
* **More customization**
  * Such as http authentication which is no more hardcoded but configurable for each service.
  * Configurable paths on host for persistent data
* **New services**
  * ``Gluetun``: [VPN client (see above)](https://github.com/qdm12/gluetun)
  * ``Heimdall``: [Dashboard](https://github.com/linuxserver/Heimdall)
  * ``Readarr``: [Ebook and comic monitor](https://github.com/Readarr/Readarr)
  * ``Komga``: [Comic Book Manager](https://github.com/gotson/komga)
  * ``Kavita``: [Comic / Book Manager](https://github.com/Kareadita/Kavita)
  * ``Syncthing``: [P2P files synchronization](https://github.com/linuxserver/docker-syncthing)
* ⚠️ Docker compose v2.2+ is now required

And also:

* ``update-all.sh`` is now called ``run-seedbox.sh`` but its purpose is the same.
* More checks in ``run-seedbox.sh``. For example, throws an error if Flood is enabled but not Deluge, or if VPN is enabled on a service but the VPN client is not.
* You can now specify where your data lives on your host through new environments variables (see [.env.sample](.env.sample)).
  * This change is backward-compatible as the ``run-seedbox.sh`` script will default to the old "/data/torrents" and "/data/config" paths if these variables are not set.
* ``networks:`` section is now aligned with the new docker compose syntax
* ⚠️ Nextcloud-db has moved. It is now in ``/data/config`` (or somewhere else if you set the new variables for host paths) (see below how to mitigate the errors). [See the dedicated section below](#nextcloud-db-has-moved).
* Disable Traefik access logs
* New flag ``--debug`` for ``run-seedbox.sh`` to see what is happening during configuration parsing.
* Releases are named after LOST mythology. I exhausted all the characters of Person of Interest, so that's time for a change. Only geeks will get it, I know.

## Some reading about configuration

📖 Do not forget to read the [Configuration Guide](doc/configuration.md).

## How to migrate

```sh
./config-updater.sh
# Check the content of your .env file (in comparison with .env.sample which brings new variables)
# Also, check your generated config.yaml and read the config documentation (in doc/configuration.md)
./run-seedbox.sh
```

When everything runs smoothly, you can delete your old configuration file which is now useless:

```sh
rm -f services.conf
```

> ⚠️ Also, please make sure you have read the next section about Nextcloud Database location.

## Nextcloud-db has moved

Since commit e4ede925a8ce09b177206f30487a889da9e10334, nextcloud-db directory (mapped on /var/lib/mysql) has moved from
``/data/nextcloud-db`` to ``$HOST_CONFIG_PATH/nextcloud-db`` (*/data/config/nextcloud-db by default*).

To ensure a smooth transition, you will have to move the directory nextcloud-db into the correct new location, then run some commands to fix the schema:

```sh
mv /data/nextcloud-db/ /data/config/
./run-seedbox.sh
source .env
docker exec -it nextcloud-db mysql_upgrade -u root -p${MYSQL_ROOT_PASSWORD}
docker restart nextcloud nextcloud-db
```

Ensure everything runs nicely by looking at nextcloud-db and nextcloud logs, and by accessing your Nextcloud web UI.

# v1.5 (Carl Elias)

## Changes

- **Prowlarr is set to develop branch**

## Fixes and improvements

- Fix docker-compose timeout variable
- JDownloader now always restarts (align behavior with all services)
- Tiny improvements on Nextcloud
  - Fix startup command
  - New script *update-nextcloud.sh* to update to latest sources and perform Nextcloud upgrades

# v1.4 (Jocelyn Carter)

## New

- **Add Ombi** (disabled by default)
- **Add Overseer**
- **Add Prowlarr** (alternative to Jackett with *arr softwares indexers auto-sync) (*still in alpha*)
- **Add Flood UI** for Deluge (connects directly to Deluge daemon). It is still experimental. Beware of new environment variables in **.env.sample**, used to set password for Deluge RPC connection and (optional) auto-creation of the Deluge "flood" daemon user.
A ``sudo chown -R ${PUID}:${PGUID} /data/config/flood`` should be done if permissions are not correctly set when starting flood (see its logs).
- services.conf file is now per-user, so in this repository there is only the sample file now. Existing services.conf files will be retained, so there should be no impact for users. A warning is now displayed if there is a new service in services.conf.sample to alert users about a configuration "drift" between their file and the "upstream" one.

## Improvements

- Add ``--no-pull`` flag to ``update-all.sh`` script, which skips the pull step. Useful when configuring/debugging/recreating containers.
- Netdata tag is now "**stable**", and Docker socket is mounted as read-only.

# v1.3 (Samantha Groves)

## New

- Sonarr and Lidarr are now on tag *develop*
- Tdarr is now v2 only, all configuration has moved and no procedure to migrate v1 config exist.

## Improvements

- Fix Nextcloud init script
- Fix typos

# v1.2 (Lionel Fusco)

## New

- Use ghcr.io as registry when possible to limit DockerHub rate limits
- Add FlareSolverr to bypass Cloudflare protection with some Jackett indexers
- Possibility to disable each service separately. See README.md

## Improvements

- Netdata: enable new metrics by mapping more host volumes
- Split docker-compose.yml into separate YAML files. Now easier to use, hack and maintain.
- Explicit tag on Tdarr, as v2 is out and migration is not done yet.

## Warning

- Docker-compose 1.28+ is now required.
- After upgrading, all containers will be recreated. No data will be lost. It is due to the new file structure.

# v1.1 (Sameen Shaw)

Maintenance release with the following changes:

- Added [Tdarr](https://github.com/HaveAGitGat/Tdarr) service
- Nextcloud now uses Linuxserver.io image, and has its own database (MariaDB).
- Radarr updated to V3 (channel is now develop)
- Traefik rules and labels a bit simplified (entrypoint declaration is now global for example)

# v1.0 (Harold Finch)

After Traefik 2 update, here's the first milestone.

Initial changelog:
- Traefik v2 with configuration through environment only (config files work out-of-the-box)
- Automatic Let's Encrypt certificates creation and renewal. Launch it and forget it!
- Persistent storage (by using ``local-persist`` docker plugin)
  - For media/downloads
  - For configuration files (easier to backup)
- Shared HTTP authentication for services which have no build-in login enabled by default
- Traefik console enabled and secured by default
- Global HTTP to HTTPS redirection
- Permissions mapping by the use of GID/UID environment variables in containers
- Easy to install: see README.md
- Easy to update
  - ``git pull``
  - ``./update-all.sh``
- All is hackable
