# CRPAS

**Climate-Responsive Precision Agriculture System** is a Django application that turns farm location, crop, and weather information into localized agricultural risk insights and advisories for smallholder farmers in Kenya.

CRPAS brings together farmer and farm management, geospatial lookup, weather data, risk analysis, and notifications in one application. It is built as a practical full-stack project, with Django-rendered pages, external data integrations, scheduled work, and automated tests.

## The problem

Farmers make time-sensitive decisions with highly local context: where a field is, what is being grown, and what weather and soil conditions are expected. Generic alerts can be difficult to act on. CRPAS models each farmer and farm so that weather signals and recommendations can be associated with a crop and location.

## What it does

- **Farmer accounts:** Custom email-based Django user model, with email and phone verification flows.
- **Farm profiles:** Supports maize, beans, and intercropped maize-and-beans farms, including acreage, GPS coordinates, and Kenyan administrative location.
- **Location resolution:** Uses reverse geocoding and a local Kenya administrative geography database to resolve county, sub-county, and ward.
- **Weather and risk insights:** Retrieves forecast and soil data, then generates farm-specific advisories and risk analysis.
- **Conversations:** Stores chat threads associated with a farmer and, optionally, a specific farm.
- **Notifications:** Persists dashboard notifications and supports configurable website, email, and SMS delivery preferences.
- **Scheduled processing:** Includes management commands and scheduled tasks for advisory and notification workflows.

## Engineering highlights

- Django models connect accounts, farmers, farms, chat threads, notification preferences, and notification history.
- External integrations are separated into application modules for weather/geocoding, risk analysis, and message delivery.
- Advisory processing includes retries for data retrieval and skips sending an advisory when required live data is unavailable.
- Tests use Django's test framework with pytest/pytest-django; external service calls are mocked in relevant test cases.
- Docker Compose configurations provide a development stack and a production-oriented Gunicorn/Nginx stack.

## Architecture

```mermaid
flowchart LR
    Browser[Farmer or staff browser] --> Django[Django views and templates]
    Django --> DB[(PostgreSQL)]
    Django --> Geo[Geocoding and Kenya location data]
    Django --> Weather[Weather and soil APIs]
    Django --> Risk[Risk analysis and advisory generation]
    Scheduler[Scheduled tasks] --> Weather
    Weather --> Risk
    Risk --> Notifications[Notification service]
    Django --> Notifications
    Notifications --> DB
    Notifications --> Channels[Dashboard, email, SMS]
```

## Technology

| Area | Technologies |
| --- | --- |
| Backend | Python 3.10, Django 5.2 |
| Data | PostgreSQL; SQLite for the automated test database |
| Frontend | Django templates, HTML, CSS, JavaScript |
| Integrations | Open-Meteo, Nominatim/OpenStreetMap, Groq, SMTP, configurable SMS gateway |
| Background work | APScheduler and Django management commands |
| Testing | pytest, pytest-django, Django test framework |
| Deployment | Docker Compose, Gunicorn, Nginx |

## Run locally with Docker Compose

You need Docker with the Compose plugin. Create a `.env` file in the project root with local development values:

```dotenv
SECRET_KEY=replace-with-a-local-development-secret
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1,testserver
DB_NAME=crpas
DB_USER=crpas
DB_PASSWORD=change-this-local-password
```

Start the application and database, then apply migrations:

```bash
docker compose up --build -d
docker compose exec web python manage.py migrate
```

Open [http://localhost:8000](http://localhost:8000). To follow application logs or stop the services:

```bash
docker compose logs -f web
docker compose down
```

The Compose file supplies the database host and port to the web container. For features that call external services, add the relevant credentials or endpoint to `.env`:

| Variable | Needed for |
| --- | --- |
| `GROQ_API_KEY` | LLM-assisted risk analysis and advisory generation |
| `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD` | Outbound email using Gmail SMTP |
| `SMS_GATEWAY_URL` | Outbound SMS through your gateway |
| `GOOGLE_OAUTH2_CLIENT_ID`, `GOOGLE_OAUTH2_CLIENT_SECRET` | Google sign-in |

These integrations are not needed to run the automated test suite. Keep real credentials out of source control.

## Run the tests

Use Python 3.10 and install the dependencies from `requirements.txt`. The pytest configuration discovers tests under `app/tests` and uses an in-memory SQLite database.

```bash
python -m pip install -r requirements.txt
SECRET_KEY=pytest-local-secret ALLOWED_HOSTS=localhost,127.0.0.1,testserver \
  python -m pytest
```

`SECRET_KEY` and `ALLOWED_HOSTS` are read by Django settings during test startup. The database variables and external-service credentials are not required for pytest.

## Production deployment

The production Compose configuration runs Django with Gunicorn behind Nginx:

```bash
docker compose -f docker-compose.prod.yml up --build -d
docker compose -f docker-compose.prod.yml exec web python manage.py migrate --noinput
```

Configure production values in `.env`, including a strong `SECRET_KEY`, database credentials, and the production host in `ALLOWED_HOSTS`. The included Nginx configuration does not itself provide a complete TLS setup; configure TLS or a trusted upstream before exposing the service publicly.

## Project layout

```text
app/
  models.py             Account, farmer, farm, chat, and notification data
  views.py              Web and application endpoints
  utils.py              Weather, geocoding, and advisory utilities
  risk_analysis.py      Weather-risk analysis
  notification_utils.py Notification channel delivery
  tasks.py              Scheduled advisory processing
  tests/                Django test suite
crpas/
  settings.py           Django configuration
  urls.py               Project URL routing
county-data/
  kenya_admin.db        Local administrative geography data
```
