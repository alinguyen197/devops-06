FROM python:3.13-slim AS builder

WORKDIR /app

# Tải thư viện
# tải requirement dô app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.13-slim AS runner

WORKDIR /app

COPY --from=builder /install /usr/local

COPY app.py .
COPY gunicorn.conf.py .

CMD ["gunicorn","app:app"]

# docker build -t python-image .
# docker run --name python-container -d -p 8004:8080 --env-file=.env python-image