FROM node:24.22.1-bookworm-slim AS builder

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends openssl \
    && rm -rf /var/lib/apt/lists/* 

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npx prisma generate --config prisma7.config.ts

RUN npm run build

FROM builder AS migrate

RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

USER node

CMD ["node_modules/.bin/prisma", "migrate", "deploy", "--config", "prisma7.config.ts"]

FROM node:24.22.1-bookworm-slim AS runner

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends openssl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd -r app \
    && useradd -r -g app -M -s /usr/sbin/nologin app

ENV NODE_ENV=production
ENV TZ=Asia/Makassar
ENV PORT=3001

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev --omit=optional \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /root/.npm

COPY --from=builder /app/dist ./dist

RUN mkdir -p uploads \
    && chown app:app uploads

USER app

EXPOSE 3001

CMD ["node", "dist/main"]