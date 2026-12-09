FROM node:22-alpine

WORKDIR /app
COPY package.json ./package.json
COPY index.js ./index.js

ENV HOST=0.0.0.0
ENV PROXY_ONLY=1
EXPOSE 8787

CMD ["npm", "start"]
