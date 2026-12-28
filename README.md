# ansible role vaultwarden

Runs [Vaultwarden](https://github.com/dani-garcia/vaultwarden), a server for the Bitwarden apps, on Debian in a rootless Podman container, with its data in PostgreSQL, on the same host by default.

## What it does

- Adds a system user through the `users` role. The container runs as this user, and its home directory holds the settings, the data directory and the container images.
- Writes the database it needs, with its user and password, to the local fact `vaultwarden` through the `facts` role.
- Runs the `postgresql` role, which installs and starts PostgreSQL and creates the user and the database from the fact. With `vaultwarden_postgresql_role_enabled` off, it leaves PostgreSQL alone.
- Connects Vaultwarden to PostgreSQL over its Unix socket or, with `vaultwarden_postgresql_socket` off, over TCP with a password. On the socket, PostgreSQL recognizes the system user (`peer` authentication), so there is no database password and PostgreSQL needs no open port for it.
- Writes the settings to `vaultwarden.env`, readable only by root and the user.
- Runs the container as a systemd service of the user through the `podman` role, without capabilities and with a read-only root file system. A change of the settings or the version restarts it.
- Enables and starts the service with `vaultwarden_enabled` on, then waits until Vaultwarden answers and fails the run if it doesn't; otherwise disables and stops it, which is the default. The user, the settings and the database are set up either way, and PostgreSQL keeps running.

Vaultwarden listens on `127.0.0.1` only and has no TLS of its own: the web vault needs HTTPS, so put a reverse proxy in front of it, see [below](#reverse-proxy).

## Requirements

- [`users`](https://github.com/its-me/ansible.role.users), [`facts`](https://github.com/its-me/ansible.role.facts), [`postgresql`](https://github.com/its-me/ansible.role.postgresql), [`podman`](https://github.com/its-me/ansible.role.podman) and [`apt`](https://github.com/its-me/ansible.role.apt) roles, found by their short names: next to this role in `roles/`, or in the same collection
- `community.general` and `ansible.posix` collections, for the `users` role, and `community.postgresql`, for the `postgresql` role
- Debian 13 or later

## Variables

| Variable | Default | Description |
|---|---|---|
| `vaultwarden_enabled` | `false` | Enable and start the service and restart it after a change; otherwise disable and stop it |
| `vaultwarden_domain` | | Domain for browsers and apps, such as `vault.example.com`, without `https://` and with a port if it isn't 443; required |
| `vaultwarden_version` | see [defaults](defaults/main.yml) | Version of the image |
| `vaultwarden_image` | `ghcr.io/dani-garcia/vaultwarden:<version>` | Image |
| `vaultwarden_listen_host` | `127.0.0.1` | Address on the host the container listens on; IPv6 in brackets, such as `'[::1]'` |
| `vaultwarden_listen_port` | `8080` | Port on the host |
| `vaultwarden_signups_allowed` | `false` | Let anyone who reaches the server create an account |
| `vaultwarden_admin_token` | `''` | Argon2 hash of the password of the admin page, `/admin`; empty turns the page off |
| `vaultwarden_options` | `''` | Other [settings](https://github.com/dani-garcia/vaultwarden/blob/main/.env.template), as text with lines `NAME=value` |
| `vaultwarden_user` | `vaultwarden` | System user |
| `vaultwarden_base_dir` | `/opt` | Directory of the home directory |
| `vaultwarden_home` | `<base_dir>/<user>` | Home directory; change it only for a user that already exists with another one |
| `vaultwarden_data_dir` | `<home>/data` | Attachments, keys and icons |
| `vaultwarden_env_file` | `<home>/vaultwarden.env` | Settings file |
| `vaultwarden_postgresql_role_enabled` | `true` | Run the `postgresql` role on this host; by default `true` with the socket or with `vaultwarden_postgresql_host` on this host, and `false` with another host |
| `vaultwarden_postgresql_database` | `vaultwarden` | Database |
| `vaultwarden_postgresql_user` | `vaultwarden_user` | PostgreSQL user; on the Unix socket it has to be the system user |
| `vaultwarden_postgresql_password` | `''` | Password of the PostgreSQL user, required without the socket |
| `vaultwarden_postgresql_socket` | `true` | Connect over the Unix socket; `false` connects to the host and port below |
| `vaultwarden_postgresql_host` | `127.0.0.1` | Host of the database; `127.0.0.1` is the host of the role, not the container |
| `vaultwarden_postgresql_port` | `5432` | Port of the database |

The variables of the `postgresql` role apply here too, except for `postgresql_enabled` and `postgresql_facts`, which are always on:

- By default PostgreSQL is tuned to take the whole host. Give it a share, such as `postgresql_memory: 1GB`.
- With `postgresql_hba` of your own, keep a rule that lets the user in: `{type: local, database: vaultwarden, user: vaultwarden, method: peer}`.

## Usage

```yaml
vaultwarden_enabled: true
vaultwarden_domain: vault.example.com
vaultwarden_admin_token: '{{ vault_vaultwarden_admin_token }}'
vaultwarden_options: |
  SMTP_HOST=smtp.example.com
  SMTP_FROM=vault@example.com
  SMTP_USERNAME=vault@example.com
  SMTP_PASSWORD={{ vault_vaultwarden_smtp_password }}

postgresql_memory: 1GB
```

Podman passes the values on as they are written, so leave out quotes around them. Keep secrets in Ansible Vault.

### Database over TCP

Without the Unix socket, Vaultwarden connects to PostgreSQL on `127.0.0.1` of the host with a password, which the default rules of the `postgresql` role allow:

```yaml
vaultwarden_postgresql_socket: false
vaultwarden_postgresql_password: '{{ vault_vaultwarden_postgresql_password }}'
```

### Database on another host

```yaml
vaultwarden_postgresql_socket: false
vaultwarden_postgresql_host: db.example.com
vaultwarden_postgresql_password: '{{ vault_vaultwarden_postgresql_password }}'
```

The role writes the fact on the host of Vaultwarden only, so the server needs the user and the database from its own variables, with an address to listen on and a rule for the connection:

```yaml
postgresql_objects:
  users:
    - vaultwarden:{{ vault_vaultwarden_postgresql_password }}
  databases:
    - vaultwarden:vaultwarden
```

The same applies with `vaultwarden_postgresql_role_enabled: false` and PostgreSQL on this host: the database has to exist before this role runs, as Vaultwarden doesn't start without it.

### First account

New accounts are off by default. Either set `vaultwarden_signups_allowed: true`, create the account and remove the variable again, or invite users from the admin page. This asks for the password of the page and prints its hash:

```bash
podman run --rm -it ghcr.io/dani-garcia/vaultwarden:latest /vaultwarden hash
```

Settings saved in the admin page go to `config.json` in the data directory and win over those of this role.

### Reverse proxy

With the [`nginx`](https://github.com/its-me/ansible.role.nginx) and [`letsencrypt`](https://github.com/its-me/ansible.role.letsencrypt) roles, run in the order `vaultwarden`, `letsencrypt`, `nginx`:

```yaml
letsencrypt_certificates:
  - name: vault.example.com

nginx_enabled: true
nginx_sites:
  - name: vault.example.com
    extras: |
      map $http_upgrade $connection_upgrade {
          default upgrade
          ''      close
      }
    options: |
      listen 443 ssl
      listen [::]:443 ssl
      server_name vault.example.com
      ssl_certificate /etc/letsencrypt/live/vault.example.com/fullchain.pem
      ssl_certificate_key /etc/letsencrypt/live/vault.example.com/privkey.pem
      client_max_body_size 525m
    locations:
      - name: /
        options: |
          proxy_pass http://127.0.0.1:8080
          proxy_http_version 1.1
          proxy_set_header Host $host
          proxy_set_header X-Real-IP $remote_addr
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for
          proxy_set_header X-Forwarded-Proto $scheme
          proxy_set_header Upgrade $http_upgrade
          proxy_set_header Connection $connection_upgrade
```

### Service

```bash
systemctl --user -M vaultwarden@ status vaultwarden
journalctl _SYSTEMD_USER_UNIT=vaultwarden.service
```

### Backup

The role makes no backups. Both parts are needed to restore: the database, such as with `pg_dump`, and the data directory. Back them up before raising `vaultwarden_version`, as a new version can change the tables.

## Tags

| Tag | Tasks |
|---|---|
| `vaultwarden` | All tasks, with those of the roles it uses |
| `packages` | Package installation |
| `config` | Local fact, database, settings and container, and the configuration of PostgreSQL |
| `service` | State of PostgreSQL and the container |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container and checks that a second run changes nothing. It verifies the user, the local fact, the files, the service Quadlet generates and that the user connects to its database with the address given to Vaultwarden, that a domain with a protocol fails the run, the settings for a database over TCP, on this host and on another, and that the service starts at boot only when enabled. The container has no systemd, so the scenario doesn't start Vaultwarden.

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
