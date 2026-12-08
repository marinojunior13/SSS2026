FROM node:26-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --branch develop --depth 1 https://github.com/mmenapace/SomeBankingApp.git .

WORKDIR /app/frontend

RUN sed -i 's|http://127.0.0.1:8000|/api|g' src/app/core/auth.ts

RUN sed -i 's|new URL(apiUrl)|new URL(apiUrl, window.location.origin)|g' src/app/core/auth.interceptor.ts

RUN npm ci

EXPOSE 4200

CMD ["npm", "start", "--", "--host", "0.0.0.0"]