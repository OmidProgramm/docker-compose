FROM node:24-alpine3.22

WORKDIR /app

RUN addgroup -S app && adduser -S app -G app

COPY --chown=app:app package*.json ./

RUN npm ci

COPY --chown=app:app . .

USER app

ENV VITE_API_URL=http://localhost:3001

EXPOSE 3000

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]