FROM node:26-alpine AS base
RUN npm install -g pnpm@11.5.3

WORKDIR /app

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/api/package.json ./apps/api/
COPY packages/db/package.json ./packages/db/

# Install API and its workspace dependencies, including @repo/db at runtime.
RUN pnpm install --filter api... --frozen-lockfile

# Copy source
COPY packages/db ./packages/db
COPY apps/api ./apps/api

EXPOSE 4000

CMD ["pnpm", "--filter", "api", "dev"]
