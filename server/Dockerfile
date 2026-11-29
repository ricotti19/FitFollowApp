FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

ENV CLIP_ENABLED=true
ENV HF_HOME=/app/hf_cache

# Pre-bake CLIP + MiniLM toxicity weights into the Docker image during build
RUN python -c "from transformers import CLIPModel, CLIPProcessor, pipeline; \
    CLIPProcessor.from_pretrained('openai/clip-vit-base-patch32', use_fast=True); \
    CLIPModel.from_pretrained('openai/clip-vit-base-patch32'); \
    pipeline('text-classification', model='minuva/MiniLMv2-toxic-jigsaw-lite')"

COPY . .

CMD ["sh", "-c", "gunicorn -w 1 --threads 4 -b 0.0.0.0:${PORT:-8001} --timeout 120 'app:create_app()'"]
