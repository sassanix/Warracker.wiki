# Getting Started

## Contents

- [Prerequisites](#prerequisites)
- [Install with Docker Compose](#install-with-docker-compose)
- [Install on Unraid](#install-on-unraid)
- [Install on Proxmox or TrueNAS](#install-on-proxmox-or-truenas)
- [After installing](#after-installing)

## Prerequisites

- Docker and Docker Compose installed on your system (not needed
  for the Unraid, Proxmox, or TrueNAS routes below).
- A PostgreSQL database. The compose file below includes one; if you
  run Warracker standalone, install a PostgreSQL container first,
  create a database and user, then point `DB_HOST`, `DB_NAME`,
  `DB_USER`, and `DB_PASSWORD` at it.

## Install with Docker Compose

1. Copy the compose file and `.env` example from the
   [`Docker/`](https://github.com/sassanix/Warracker/tree/main/Docker)
   folder of the repository.
2. Fill in the required values in your `.env` file (database
   credentials, `SECRET_KEY`, and so on).
3. Start the stack:

```
docker compose up -d
```

4. Open `http://localhost:8005` in your browser. The first account you
   create automatically becomes the admin.

![Warranty list after first login](images/dashboard.png)

Reference compose file (see the repository for the current version):

```yaml
services:
  warracker:
    image: ghcr.io/sassanix/warracker/main:latest
    ports:
      - "8005:80"
    volumes:
      - warracker_uploads:/data/uploads
    env_file:
      - .env
    depends_on:
      warrackerdb:
        condition: service_healthy
    restart: unless-stopped

  warrackerdb:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    env_file:
      - .env
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
  warracker_uploads:
```

## Install on Unraid

Install Warracker from the
[Community Apps listing](https://ca.unraid.net/apps/warracker-0pkvcdo0mizgxc)
(Tools > System). The listing
points at `ghcr.io/sassanix/warracker/main:latest`. As with any
install, Warracker requires a PostgreSQL database: install a
PostgreSQL container first, create a database and user, then point the
`DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` variables at it.

## Install on Proxmox or TrueNAS

- **Proxmox VE** — use the community helper script, which creates an
  LXC container and installs Warracker without Docker. Full steps:
  [Proxmox](Proxmox).
- **TrueNAS SCALE** — install from the official TrueNAS Apps catalog
  (Apps → Discover Apps), or as a Custom App with the compose file.
  Full steps: [TrueNAS](TrueNAS).

## After installing

First-run checklist:

1. **Create the first account** — it automatically becomes the owner
   and admin, who manages other users and roles. See
   [Authentication](Authentication).

   ![Login page](images/login.png)

2. **Add your first warranty** — click **Add New Warranty** and walk
   through the Product, Warranty, Documents, Tags, and Summary tabs.
   See [User Guide](User-Guide) (it includes a GIF of the whole
   flow).
3. **Set your notification preferences** — in
   **Settings → Notification Settings**, pick Email, Apprise, or
   Both, plus when digests go out. See
   [Notifications](Notifications).
4. **Optional, for admins** — connect Paperless-ngx
   ([Paperless-ngx](Paperless-ngx)) or an OIDC provider
   ([Authentication](Authentication)), and decide whether the global
   view fits your household or team
   ([Settings](Settings) → Site Settings).
5. **Invite others** — with Registration Enabled (Site Settings),
   anyone can register; the owner and admins manage roles from the
   users list.

For the full feature list and screenshots, see the
[README](https://github.com/sassanix/Warracker#readme).
