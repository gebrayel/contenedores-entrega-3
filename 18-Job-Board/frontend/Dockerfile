FROM node:jod-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

ARG API_URL=http://localhost:8080/api/jobs

RUN sed -i "s|http://localhost:8080/api/jobs|${API_URL}|g" src/App.jsx

RUN npm run build

FROM nginx:stable-alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80