FROM python:3.10-slim

# Set workdir to root of repository so the app can reference ../static and ../models
WORKDIR /app

# Copy entire repository (static and models are expected at repo root)
COPY . /app

WORKDIR /app/backend

RUN python -m pip install --upgrade pip

# Install requirements and ensure a server is available
RUN pip install --no-cache-dir -r requirements.txt uvicorn gunicorn

EXPOSE 8000

# Default MODELS_DIR matches the code's default, can be overridden in Render envs
ENV MODELS_DIR="./models"

# Use shell form so $PORT is expanded by the shell at runtime (Render provides $PORT)
CMD sh -c "gunicorn main:app -w 4 -b 0.0.0.0:${PORT:-8000}"
