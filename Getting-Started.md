# Getting Started

This guide covers how to set up the project, run it locally, and make changes (Python, HTML, CSS).

See [Git Workflow](Git-Workflow) for how to share your changes, and [Deployment](Deployment) for the production server.

## 1. Prerequisites

Before starting, make sure you have:

- **Docker Desktop** (must be running)
- **Git**
- **(Optional)** [Pixi](https://prefix.dev/) — installed locally it helps with managing `pixi.lock`, though Docker handles the runtime.

## 2. Initial Setup (First Time Only)

If you are cloning this repository for the first time (or setting up a new machine), follow these steps to initialize the environment.

1. **Clone the repository**
   ```bash
   git clone https://github.com/ChristopherMarais/barkandambrosiagallery.git
   cd barkandambrosiagallery
   ```

2. **Build the environment**

   This builds the Docker container and installs all Python (Pixi) and JavaScript (npm) dependencies.
   ```bash
   docker compose build
   ```

3. **Initialize the database**

   Run the migrations to create the database schema.
   ```bash
   docker compose run --rm web pixi run migrate
   ```

4. **Create an admin user**

   You need this to access the upload tools and admin panel.
   ```bash
   docker compose run --rm web pixi run python manage.py createsuperuser
   ```

## 3. Daily Development Cycle

### Step A: Start the server

To view the website, start the containers. This runs the database and the Django web server.
```bash
docker compose up -d
```

- **View the site:** http://localhost:8000
- **Stop the site:** Press `Ctrl+C` in the terminal (or `docker compose down`).

### Step B: Editing code (Python & HTML)

**Hot reloading:** the project is configured to watch your folders. If you edit any `.py` file (views, models) or `.html` template, the server automatically reloads. Just refresh your browser.

### Step C: Editing styles (Tailwind CSS)

Because we use Tailwind, changing classes in HTML (e.g. `text-red-500` to `text-blue-500`) requires recompiling the CSS file.

1. Open a **new terminal** window (keep `docker compose up` running in the first one).
2. Run the CSS watcher:
   ```bash
   docker compose run --rm web pixi run build-css
   ```
   This runs in "watch mode" (it stays open). As you save HTML or JS files, it regenerates `style.css` instantly.

### Step D: Modifying the database (models)

If you edit `models.py` (e.g. adding a new field to `Beetles`), you must update the database schema.

1. **Create the migration file:**
   ```bash
   docker compose run --rm web pixi run python manage.py makemigrations
   ```
2. **Apply the migration:**
   ```bash
   docker compose run --rm web pixi run migrate
   ```

### Step E: Adding new dependencies

- **Python:** add the package to `pixi.toml` under `[dependencies]`, run `pixi install` locally (if you have Pixi) to update `pixi.lock`, then `docker compose build` to rebuild the container.
- **JavaScript:** edit `package.json`, then `docker compose build` to update.

## 4. Running the Tests

```bash
docker compose run --rm web pixi run python manage.py test beetlesgallery --noinput
```

## 5. Cheat Sheet (Commands)

| Goal | Command |
| --- | --- |
| **Start site** | `docker compose up` |
| **Watch CSS** | `docker compose run --rm web pixi run build-css` |
| **Apply DB changes** | `docker compose run --rm web pixi run migrate` |
| **Create migration** | `docker compose run --rm web pixi run python manage.py makemigrations` |
| **Create admin (locally)** | `docker compose run --rm web pixi run python manage.py createsuperuser` |
| **Create admin (server)** | `docker compose -f docker-compose.yml -f docker-compose.prod.yml exec -it web pixi run python manage.py createsuperuser` |
| **Rebuild container** | `docker compose build` |
| **Run arbitrary command** | `docker compose run --rm web pixi run python manage.py <command>` |
| **Rebuild CSS** | `docker compose run --rm web pixi run npx tailwindcss -i ./beetlesgallery/static/css/input.css -o ./beetlesgallery/static/css/style.css --watch` |
| **Rebuild taxonomy tree** | `docker compose run --rm web pixi run python manage.py build_taxonomy_tree` |
| **Run tests** | `docker compose run --rm web pixi run python manage.py test beetlesgallery --noinput` |

Next: [Git Workflow](Git-Workflow) for how to share your changes.
