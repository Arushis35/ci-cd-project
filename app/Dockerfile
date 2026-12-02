FROM node:26.13.1-slim

WORKDIR /app

# Copy dependency manifests first
COPY package.json package-lock.json ./

# Install production dependencies only
RUN npm ci --omit=dev

# Copy application source
COPY --chown=node:node src ./src

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

# Run as non-root user
USER node

CMD ["node", "src/server.js"]