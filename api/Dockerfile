# Image officielle légère, avec une version précise
FROM python:3.12.16-slim

LABEL org.opencontainers.image.title="roombook-api" \
      org.opencontainers.image.description="API de réservation de salles RoomBook" \
      org.opencontainers.image.authors="Ilyas Bouachra" \
      org.opencontainers.image.version="1.0"

# Pas de fichiers .pyc, journaux Python affichés immédiatement
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Utilisateur non root, créé avant la copie du code pour rester en cache
RUN useradd --create-home --uid 10001 appuser

# 1. Les dépendances (changent rarement), sans cache pip
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 2. Le code (change souvent) ; il reste la propriété de root, donc en lecture seule pour appuser
COPY app.py .

# UID numérique (= appuser) : vérifiable sans lire /etc/passwd (règle hadolint DL3066)
USER 10001
EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--access-logfile", "-", "app:app"]
