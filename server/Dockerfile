FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --index-url https://pytorch.org torch torchvision

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ENV CLIP_ENABLED=true
ENV HF_HOME=/tmp/hf_cache

CMD ["sh", "-c", "gunicorn -w 1 -b 0.0.0.0:${PORT:-8001} --timeout 120 'app:create_app()'"]
