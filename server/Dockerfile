FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --extra-index-url https://pytorch.org -r requirements.txt

RUN python -c "from transformers import CLIPModel, CLIPProcessor; CLIPProcessor.from_pretrained('openai/clip-vit-base-patch32'); CLIPModel.from_pretrained('openai/clip-vit-base-patch32')"

COPY . .

ENV CLIP_ENABLED=true

CMD ["sh", "-c", "gunicorn -w 1 -b 0.0.0.0:${PORT:-8001} --timeout 120 'app:create_app()'"]
