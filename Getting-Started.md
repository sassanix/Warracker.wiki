# Getting Started

## Prerequisites

- Docker and Docker Compose installed on your system.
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

Install Warracker from Community Apps (Tools > System). The listing
points at `ghcr.io/sassanix/warracker/main:latest`. As with any
install, Warracker requires a PostgreSQL database: install a
PostgreSQL container first, create a database and user, then point the
`DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` variables at it.

## After installing

- Create the first account: it becomes the admin, who manages other
  users and roles. See [Authentication](Authentication).
- Add your first warranty: see [User Guide](User-Guide).
- For the full feature list and screenshots, see the
  [README](https://github.com/sassanix/Warracker#readme).
