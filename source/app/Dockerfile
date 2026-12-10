# syntax=docker/dockerfile:1
FROM python:3.13-alpine@sha256:758d04216452bb905dc25d2c34792b88c111eb4306b754a4cabb655293fca8a5

WORKDIR /app

COPY requirements.txt .
RUN --mount=type=secret,id=api_token,required=true \
    test -s /run/secrets/api_token \
    && pip install --no-cache-dir --no-compile --require-hashes -r requirements.txt

COPY app.py .

USER 10001:10001
CMD ["python", "app.py"]
