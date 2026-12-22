FROM python:3.12.8-slim

LABEL org.opencontainers.image.authors="Salma Souit" \
      org.opencontainers.image.version="1.0" \
      org.opencontainers.image.title="roombook-api"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# DÃ©pendances d'abord (cache), sans cache pip
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Code ensuite
COPY . .

# Utilisateur non root
RUN useradd --create-home --uid 1001 appuser
USER 1001

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
