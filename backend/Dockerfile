
# Stage 1: Install production dependencies
FROM node:24-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

# Stage 2: Production runtime
FROM node:24-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

# Apply available Alpine security updates
USER root
RUN apk upgrade --no-cache

# Copy production dependencies
COPY --from=dependencies --chown=node:node /app/node_modules ./node_modules

# Copy backend application
COPY --chown=node:node . .

# Run application as non-root
USER node

EXPOSE 5000

CMD ["npm", "start"]
