FROM node:24-alpine3.22

WORKDIR /app

# Create non-root user
RUN addgroup -S app && adduser -S app -G app

# Copy package files first
COPY --chown=app:app package*.json ./

# Install dependencies
RUN npm ci

# Copy application files
COPY --chown=app:app . .

# Run as non-root user
USER app

EXPOSE 3001

CMD ["npx", "nodemon", "app.js"]