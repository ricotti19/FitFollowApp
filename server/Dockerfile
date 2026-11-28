FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

COPY server/requirements.txt .
RUN pip install --no-cache-dir --extra-index-url https://pytorch.org -r requirements.txt gunicorn

COPY server/ .

CMD ["sh", "-c", "gunicorn -w 1 -b 0.0.0.0:${PORT:-8001} --timeout 120 app:app"]
