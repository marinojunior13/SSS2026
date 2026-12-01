FROM python:3.14-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --branch main --depth 1 https://github.com/marinojunior13/SSS2026.git .

WORKDIR /app/esercitazione-03-somebanking/backend

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000

CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]