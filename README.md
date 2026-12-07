
# SupernovaBnB

A space-themed booking site inspired by Airbnb. Users can list spaces to rent, request a night's stay, and approve or decline the requests that come in for their own spaces.

Built in a team of five during the Python phase of the Makers Academy software engineering bootcamp (November 2026), working in pairs with daily stand-ups and test-driven development.

## Features

- Sign up, log in and log out (passwords stored as hashes)
- Browse all spaces and view the details of each one
- Request to book a space for a night, with checks for dates that are already booked, unavailable or in the past
- Owners can't book their own spaces
- **My Spaces:** list a new space with a name, description, price, available dates and an image
- **Booking requests:** owners see the requests for their spaces and accept or decline them
- **My Bookings:** see your requests and their status, with past bookings marked as expired

## Tech stack

| Area | Tools |
| --- | --- |
| Language and framework | Python 3.13, Flask, Jinja templates |
| Database | PostgreSQL, psycopg |
| Testing | Pytest, Playwright |
| DevOps | Docker, Docker Compose, GitHub Actions (CI) |

## How it's structured

The app follows a model and repository pattern:

- `lib/` holds the models (`Space`, `Booking`, `User`) and the repositories that run the SQL for each table
- `app.py` holds the Flask routes
- `templates/` holds the pages, with shared components (nav, space cards, booking cards) in `templates/components/`
- `seeds/` holds the SQL that resets the database with test data
- `tests/` holds unit tests for the models and repositories, and Playwright tests that drive the app in a browser

The model and repository layer has 93% test coverage.

## Running it locally

You'll need Python 3.13 and PostgreSQL.

```bash
# Clone the repo and set up a virtual environment
git clone https://github.com/charlieloughran/supernova-bnb.git
cd supernova-bnb
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install

# Create the development and test databases
createdb supernova_bnb
createdb supernova_bnb_test

# Load the seed data into the development database
psql -d supernova_bnb -f seeds/users.sql
psql -d supernova_bnb -f seeds/spaces.sql
psql -d supernova_bnb -f seeds/bookings.sql

# Start the app
python app.py
```

Then open http://localhost:5001.

### With Docker

Set a database username and password, then start the app and database together:

```bash
POSTGRES_USER=supernova POSTGRES_PASSWORD=choose-a-password docker compose up --build
```

The seed data loads automatically the first time the database starts. The app runs on http://localhost:5001.

## Running the tests

```bash
pytest
```

The tests reset the test database from the seed files before they run, so `supernova_bnb_test` needs to exist first. The same suite runs on every push and pull request through GitHub Actions.

## My role

I worked across the back end and the front end:

- Wrote the design recipe and test-drove the `Space` model and repository
- Built the My Spaces area: adding a space linked to the signed-in user, image uploads, and the list of a user's own spaces
- Built accepting and declining booking requests test-first, including a repository method to find bookings by user and status
- Moved the feature tests from Flask's test client to Playwright
- Led the final front-end redesign of the navigation, forms, cards and page layouts

## Team

Built with Alison Kieselack, Callum Monk, Llani Rainey and Nicholas Ademola.
