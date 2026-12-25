FROM node:22-alpine

ENV NODE_ENV=production NODE_OPTIONS=--disable-warning=ExperimentalWarning \
    PORT=8099 TRAMA_DATA=/data TRAMA_WEB=/app/web TRAMA_HOME_ASSISTANT=true TRAMA_COPIES=0

WORKDIR /app
COPY server.mjs ./
COPY web ./web

LABEL io.hass.type="app" io.hass.arch="aarch64|amd64"

CMD ["node", "server.mjs"]
