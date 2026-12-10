# syntax=docker/dockerfile:1
FROM python:3.13-alpine

WORKDIR /app

COPY requirements.txt .
RUN --mount=type=secret,id=api_token,required=true \
    test -s /run/secrets/api_token \
    && pip install --no-cache-dir --no-compile --require-hashes -r requirements.txt

COPY app.py .

USER 10001:10001
CMD ["python", "app.py"]
