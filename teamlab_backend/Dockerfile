# Build from the repository root:
# docker build -f teamlab_backend/Dockerfile .
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

ARG APP_UID=1000
ARG APP_GID=1000

RUN groupadd --gid "${APP_GID}" app \
    && useradd --uid "${APP_UID}" --gid app --create-home app \
    && mkdir -p /workspace \
    && mkdir -p /backend_static/static \
    && chown -R app:app /workspace /backend_static

WORKDIR /workspace

COPY teamlab_backend/requirements.txt /tmp/requirements.txt
RUN pip install --requirement /tmp/requirements.txt \
    && rm /tmp/requirements.txt

COPY --chown=app:app teamlab_backend/ /workspace/teamlab_backend/
COPY --chown=app:app tests/ /workspace/tests/
COPY --chown=app:app pytest.ini /workspace/pytest.ini
COPY --chown=app:app docs/ /workspace/docs/

WORKDIR /workspace/teamlab_backend

USER app

EXPOSE 8000

# Gunicorn defaults are suitable for local development; Compose can override
# them through GUNICORN_* environment variables.
CMD ["sh", "-c", "exec gunicorn teamlab_backend.wsgi:application --bind 0.0.0.0:8000 --workers ${GUNICORN_WORKERS:-2} --timeout ${GUNICORN_TIMEOUT:-120} --graceful-timeout ${GUNICORN_GRACEFUL_TIMEOUT:-30} --keep-alive ${GUNICORN_KEEPALIVE:-5} --access-logfile - --error-logfile -"]
