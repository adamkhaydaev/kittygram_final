FROM node:22-bookworm-slim AS build
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN npm ci

COPY . .
RUN npm run build

FROM alpine:3.22
COPY --from=build /app/build /app/build
CMD ["cp", "-r", "/app/build/.", "/static/"]
