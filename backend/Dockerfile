# Build from the repo root:  docker build -f backend/Dockerfile -t task-manager-backend .
# The root is the build context because npm workspaces keep the only lockfile there.

# ---- Build stage: install all deps and compile TypeScript ----
FROM node:22-alpine AS build
WORKDIR /app

# Workspace manifests first, so the npm ci layer is cached until dependencies change
COPY package.json package-lock.json .npmrc ./
COPY backend/package.json backend/
COPY frontend/package.json frontend/
RUN npm ci --workspace backend

COPY backend/tsconfig.json backend/
COPY backend/src backend/src
RUN npm run build --workspace backend

# ---- Runtime stage: production deps + compiled JS only ----
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app

COPY package.json package-lock.json .npmrc ./
COPY backend/package.json backend/
COPY frontend/package.json frontend/
RUN npm ci --workspace backend --omit=dev && npm cache clean --force

COPY --from=build /app/backend/dist backend/dist
# runSchema.ts reads src/db/schema.sql relative to the working directory
COPY backend/src/db/schema.sql backend/src/db/schema.sql

WORKDIR /app/backend
USER node
EXPOSE 5000
CMD ["node", "dist/server.js"]
