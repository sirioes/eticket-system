FROM node:24.22.1-bookworm-slim AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:24.22.1-bookworm-slim AS runner

RUN apt-get update \
    && apt-get upgrade -y \ 
    && rm -rf /var/lib/apt/lists/* \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx \
    && groupadd -r app \
    && useradd -r -g app -M -s /usr/sbin/nologin app

ENV NODE_ENV=production
ENV TZ=Asia/Makassar
ENV PORT=3000

WORKDIR /app

COPY --from=builder --chown=app:app /app/public ./public
COPY --from=builder --chown=app:app /app/.next/standalone ./
COPY --from=builder --chown=app:app /app/.next/static ./.next/static

RUN chown app:app /app

USER app

EXPOSE 3000

CMD ["node", "server.js"]