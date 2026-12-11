FROM python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89b6b319c61425f4439f677a4a8a34 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip download --only-binary=:all: --require-hashes -r requirements.txt -d /wheels
FROM python:3.11-slim@sha256:7032841967d07aa3353905945dc186901c89b6b319c61425f4439f677a4a8a34
WORKDIR /app
COPY --from=builder /wheels /wheels 
COPY requirements.txt .
RUN pip install --no-index --find-links=/wheels --require-hashes -r requirements.txt
COPY app.py .

ENV PYTHONUNBUFFERED=1
USER 10001:10001
CMD ["python", "app.py"]
