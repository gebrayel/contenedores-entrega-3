FROM node:jod-alpine

WORKDIR /app

COPY package*.json .

RUN npm install

COPY index.js .
COPY ./models ./models

CMD ["node", "index.js"]

EXPOSE 5000