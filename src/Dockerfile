FROM python:3.12-slim-bookworm

# Pull in Debian security fixes that are newer than the published base image
# (e.g. zlib CVE-2026-85091, linux-pam CVE-2025-6020, zstd CVE-2026-124851).
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]
