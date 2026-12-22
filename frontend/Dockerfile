# Stage 1: Build React application
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Stage 2: Production Nginx runtime
FROM nginxinc/nginx-unprivileged:stable-alpine

# Temporarily switch to root to patch Alpine packages
USER root

# Upgrade installed packages, including Nginx
RUN apk upgrade --no-cache

# Copy frontend build files
COPY --from=build --chown=101:101 /app/dist /usr/share/nginx/html

# Run Nginx as non-root
USER 101

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]