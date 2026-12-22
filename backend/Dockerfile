# Production dependencies
FROM node:24-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev


# Production application
FROM node:24-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

# Update Alpine packages
RUN apk upgrade --no-cache

# Copy production dependencies
COPY --from=dependencies --chown=node:node /app/node_modules ./node_modules

# Copy only required application files
COPY --chown=node:node package*.json ./
COPY --chown=node:node src ./src

# Run application as non-root
USER node

EXPOSE 5000

CMD ["npm", "start"]