# Server & Deployment Guide (Contabo)

## 1. Connecting to the Server

We use SSH (Secure Shell) to connect to the remote Contabo server.

- **Host IP:** ask the team for the IP address
- **User:** `root`
- **Project location:** `/root/barkandambrosiagallery`
- **Data location (persistent):** `/root/barkandambrosia_data`

### How to connect

Open your terminal (Mac/Linux) or PowerShell (Windows) and run:

```bash
ssh root@<server-ip>
```

If you set up an SSH key, this logs you in automatically. Otherwise, enter the root password.

## 2. Debugging & Maintenance

Once logged in, navigate to the project folder:

```bash
cd /root/barkandambrosiagallery
```

### Viewing logs (the most important command)

If the website crashes (Error 500/502), check the logs to see the Python traceback.

```bash
# View web logs (scrolling real-time)
docker compose -f docker-compose.yml -f docker-compose.prod.yml logs -f web

# View database logs
docker compose -f docker-compose.yml -f docker-compose.prod.yml logs -f db
```

Press `Ctrl+C` to exit the log view.

### Restarting the server

If something is stuck or you changed `.env.prod`:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml restart
```

### Entering a container

If you need to run `manage.py` commands manually (like creating a superuser):

```bash
# Run a temporary container to execute a command
docker compose -f docker-compose.yml -f docker-compose.prod.yml run --rm web pixi run python manage.py <COMMAND>

# Example: create a superuser
docker compose -f docker-compose.yml -f docker-compose.prod.yml run --rm web pixi run python manage.py createsuperuser
```

## 3. Development vs. Production

We use a "two-file strategy" for Docker:

1. `docker-compose.yml` — the base / development config.
2. `docker-compose.prod.yml` — the production override.

| Feature | Development (local laptop) | Production (Contabo server) |
| --- | --- | --- |
| **Command** | `docker compose up` | `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d` |
| **Code updates** | Hot-reloading: code is mounted (`.:/app`); changes appear instantly. | Static build: code is copied into the image; you must rebuild to see changes. |
| **Debug mode** | `True` — shows detailed error pages. | `False` — shows a generic "Server Error (500)" for security. |
| **Database** | Uses `devpass`; data is stored in a Docker volume (hidden). | Uses the secure password from `.env.prod`; data is stored in `/root/barkandambrosia_data`. |
| **Static files** | Served by Django (slow, dev only). | Served by WhiteNoise/Gunicorn (optimized). |
| **Ports** | `8000` and `5432` (DB) are open. | Only `8000` is open; the database port `5432` is closed for security. |

### How the files work together

- **On your laptop:** Docker reads `docker-compose.yml` and ignores the prod file. It sees variables like `${POSTGRES_PASSWORD:-devpass}` and defaults to `devpass` because there's no `.env.prod`.
- **On Contabo:** we explicitly tell Docker to use both files (`-f ... -f ...`). `docker-compose.prod.yml` overrides settings in the base file (like volume locations and commands). `.env` is symlinked to `.env.prod` so Docker automatically fills in the secure passwords.

## 4. Deployment Workflow (GitHub Actions)

You do **not** need to manually update the server code.

1. Merge a PR into `main` (see [Git Workflow](Git-Workflow) — nobody pushes to `main` directly).
2. GitHub Actions automatically:
   - Logs into Contabo.
   - Pulls the new code.
   - Rebuilds the Docker images.
   - Restarts the containers using the production config.

Because merging to `main` deploys straight to production, make sure your change is tested (see [Getting Started](Getting-Started#4-running-the-tests)) and reviewed before merging.
