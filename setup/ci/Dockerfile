FROM python:3.12-slim

WORKDIR /canvasindexer

COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt gunicorn

COPY . .
CMD ["gunicorn", "-c", "gunicorn_config.py", "canvasindexer:create_app()"]
