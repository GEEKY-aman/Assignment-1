FROM node:18-alpine AS base

WORKDIR /app

# Copy package files first for better layer caching
COPY package.json package-lock.json* ./

# Install production dependencies only
RUN npm install --omit=dev

# Copy source code
COPY src/ ./src/

# Run as non-root user for security
USER node

EXPOSE 3001

CMD ["node", "src/index.js"]
