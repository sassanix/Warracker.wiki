# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/code.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/code.svg" width="24" alt="code icon"></picture> Contributing

Warracker is open source (AGPL-3.0) and contributions are welcome — code, translations, documentation, and bug reports all count.

## Contents

- [How to contribute](#how-to-contribute)
- [Setting up a development environment](#setting-up-a-development-environment)
- [Translating](#translating)
- [Reporting bugs](#reporting-bugs)
- [Reporting security issues](#reporting-security-issues)

## How to contribute

1. **Start with an issue.** Before writing a pull request, make sure the change has been discussed in an issue — open one if it does not exist yet. This avoids duplicate or unwanted work.
2. **Fork** the repository.
3. **Create a branch** for your change: `git checkout -b feature/amazing-feature`.
4. **Commit** your change with a clear message: `git commit -m "Add: amazing feature"`.
5. **Push** to your fork and **open a pull request** with a clear explanation of what changed and why.

Guidelines from the project:

- Keep each pull request focused on a single change.
- Match the project's existing code style and naming conventions.
- Be respectful and constructive in discussion.

## Setting up a development environment

You need Python 3.15 (matching the Docker image) and a PostgreSQL server (15 is what the Docker setup uses).

```bash
git clone https://github.com/sassanix/Warracker.git
cd Warracker
python -m venv venv
source venv/bin/activate
pip install -r backend/requirements.txt
```

Then configure the database connection with the usual variables (`DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` — see [Configuration](Configuration)), create the schema, and run the backend:

```bash
python backend/migrations/apply_migrations.py
gunicorn --config backend/gunicorn_config.py 'backend:create_app()'
```

The frontend is static files in `frontend/` — serve that directory with any static file server and proxy `/api/` requests to the backend. For the full production-like stack (nginx, supervisor, cron), use the Docker setup instead — see [Getting Started](Getting-Started).

## Translating

The interface is translated into 20 languages. Translations live in `locales/` and are compiled with Babel (`pybabel compile`). To add or fix a language:

1. Edit the relevant `.po` file in `locales/`.
2. Compile and check the result in the running app before submitting.
3. Open a pull request — and start with an issue first if it is a new language, so the language list and coverage can be coordinated.

Note that translations must stay in the repository: do not remove locale files, even for languages you do not use.

## Reporting bugs

A good bug report has the Warracker version (About page), the install method, steps to reproduce, and relevant log lines. See [FAQ](FAQ) for the full checklist.

## Reporting security issues

Security vulnerabilities are **not** public issues. Use GitHub's private vulnerability reporting on the repository — see [Security](Security).
