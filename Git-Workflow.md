# Git Workflow

`main` auto-deploys to production (see [Deployment](Deployment)), so **nobody pushes to `main` directly.** All work happens on a branch and goes through a pull request.

## 1. Start a branch

Branch off an up-to-date `main`, named after the issue you're working on:

```bash
git checkout main
git pull origin main
git checkout -b <issue#>-short-description
```

Example: `git checkout -b 154-upload-feedback`

## 2. Make and test your changes

Work locally against `http://localhost:8000` (see [Getting Started](Getting-Started)), and run the test suite before you open a PR:

```bash
docker compose run --rm web pixi run python manage.py test beetlesgallery --noinput
```

## 3. Commit

```bash
git add .
git commit -m "Description of what I changed"
```

- *If there are new dependencies, run `docker compose build` again.*
- *If there are database changes, run `docker compose run --rm web pixi run migrate`.*

## 4. Push your branch

```bash
git push -u origin <issue#>-short-description
```

## 5. Open a pull request

Open a PR on GitHub from your branch into `main`. In the description:

- Say what the change does and why.
- Reference the issue, e.g. `Closes #154`.
- Note how you tested it (which commands you ran, what you checked manually).

Wait for CI to pass and for review before merging. Once merged into `main`, GitHub Actions deploys it automatically — see [Deployment](Deployment).

## Tips

- Keep PRs scoped to one issue where possible; it's fine to stack PRs (branch B off branch A) if a task is naturally split into parts.
- Pull `main` again before opening your PR if it's been a while, to catch conflicts early:
  ```bash
  git fetch origin
  git merge origin/main
  ```
