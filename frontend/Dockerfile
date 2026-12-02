# Build from the repo root:
#   docker build -f frontend/Dockerfile --build-arg VITE_API_URL=https://api.example.com/api -t task-manager-frontend .
# The root is the build context because npm workspaces keep the only lockfile there.

# ---- Build stage: compile the React app into static files ----
FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json .npmrc ./
COPY backend/package.json backend/
COPY frontend/package.json frontend/
RUN npm ci --workspace frontend

COPY frontend/ frontend/

# Vite inlines VITE_* variables at build time, so the API URL must be given
# as a build argument; it cannot be changed when the container starts.
ARG VITE_API_URL=http://localhost:5000/api
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build --workspace frontend

# ---- Runtime stage: serve the static files with Nginx ----
FROM nginx:alpine
COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/frontend/dist /usr/share/nginx/html
EXPOSE 80
