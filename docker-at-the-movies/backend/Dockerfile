FROM node:20-alpine

WORKDIR /backend

COPY package*.json ./

RUN npm install

COPY src/ ./

EXPOSE 3000

CMD ["npm", "run", "dev"]
