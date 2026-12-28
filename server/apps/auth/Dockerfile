FROM node:24-alpine

WORKDIR /app

RUN addgroup -S airi && adduser -S airi -G airi

RUN corepack enable

COPY pnpm-lock.yaml pnpm-workspace.yaml package.json tsconfig.json ./
COPY patches/ ./patches/
COPY dev-in-future/catalog.yaml dev-in-future/catalog.yaml
COPY dev-in-future/server/apps/auth dev-in-future/server/apps/auth
COPY server/packages/auth-shared server/packages/auth-shared

RUN sed -i '/^catalog:/r dev-in-future/catalog.yaml' pnpm-workspace.yaml \
    && sed -i '/!dev-in-future/d' pnpm-workspace.yaml \
    && sed -i '/^packages:/a\  - dev-in-future/server/apps/auth' pnpm-workspace.yaml \
    && pnpm install --no-frozen-lockfile --ignore-scripts --filter @proj-airi/auth-server...

RUN pnpm -F @angela/auth-server run build

EXPOSE 3000

USER airi

CMD ["pnpm", "-F", "@angela/auth-server", "start"]
