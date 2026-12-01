FROM node:26-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --branch main --depth 1 https://github.com/marinojunior13/SSS2026.git .

WORKDIR /app/esercitazione-03-somebanking/frontend

RUN sed -i 's|http://127.0.0.1:8000|/api|g' src/app/core/services/bank.services.ts

RUN npm ci

EXPOSE 4200

CMD ["npm", "start", "--", "--host", "0.0.0.0"]