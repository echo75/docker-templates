FROM node:20-alpine

WORKDIR /frontend

ENV NODE_ENV=development

RUN chown -R node:node /frontend

USER node

COPY --chown=node:node package*.json ./

RUN npm ci --no-audit --no-fund

COPY --chown=node:node . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
