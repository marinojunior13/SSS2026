FROM python:3.14-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --branch develop --depth 1 https://github.com/mmenapace/SomeBankingApp.git .

WORKDIR /app/backend

RUN sed -i 's|jwks = PyJWKClient.*|jwks = PyJWKClient(os.environ.get("KEYCLOAK_JWKS_URL", f"{issuer}/protocol/openid-connect/certs"))|' auth.py

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000

CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]