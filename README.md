# Dota Match Database

A legacy Django database project that models Dota players, matches, rankings, tournaments, premium users, and administrative roles.

## Project highlights

- Relational entities for gamers, matches, MMR, tournaments, and match participation
- Django views and templates for browsing record counts and session activity
- Imported models that preserve an existing SQL schema through `managed = False`
- Static assets and deployment files from the original coursework environment

## Data model

The central relationships are:

```text
DotaUser -> DotaGamer -> DotaMmr
                     -> DotaGamerMatch -> DotaMatch
DotaTournament -> DotaTournamentMatch -> DotaMatch
```

See [`models.py`](models.py) and [`DotaSite/models.py`](DotaSite/models.py) for the complete schema mapping.

## Local setup

This repository uses Django 2.1 and is retained as a historical database project. Use a compatible Python environment and configure credentials through environment variables.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DJANGO_SECRET_KEY="replace-for-local-use"
export DB_NAME="your_database"
export DB_HOST="localhost"
export DB_USER="your_user"
export DB_PASSWORD="your_password"
python manage.py runserver
```

Optional variables: `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`, and `DATABASE_URL`.

## Security status

The current configuration reads secrets from environment variables. Historical commits previously contained development credentials; any credential exposed in Git history must be rotated before reuse. Do not commit `.env` files or production databases.

## Modernization path

For production use, upgrade Django and dependency versions, replace unmanaged authentication tables with Django’s supported auth models, add migrations and automated tests, and review password storage in the imported schema.

## License

MIT. See [`LICENSE`](LICENSE).
