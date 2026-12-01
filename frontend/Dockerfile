FROM node:24-alpine3.22
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
RUN chown -R app:app /app
USER app
COPY --chown=app:app package*.json .
RUN npm install
COPY --chown=app:app . .
ENV REACT_APP_API_URL=http://localhost:3001
EXPOSE 3000
RUN ["npm" , "dev"]
