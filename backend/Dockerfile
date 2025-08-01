FROM node:20-alpine3.20
RUN apk update && apk upgrade
WORKDIR /app
COPY package*.json ./
RUN npm install --production && npm audit fix --force
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
