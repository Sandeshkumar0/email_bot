# Email Bot

A Flask form that submits messages to an SMTP provider. Flask renders the page and handles submissions at `POST /send-email`.

## Getting started

```sh
python -m venv .venv
# Activate the virtual environment for your shell.
python -m pip install -r requirements.txt
python -m flask --app app run
```

Configure the SMTP environment settings referenced by `app.py`. Use a development mailbox when testing message delivery.

## Project files

- [Flask routes and SMTP integration](app.py)
- [Email form](templates/index.html)
- [Stylesheet](static/style.css)
