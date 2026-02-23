FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
# question d'optimisation de charger tout ce qui commencer par package et qui finit par .json
#source le manuel complet docker de Robert Frangias
RUN npm install
COPY . .
EXPOSE 80
CMD ["node", "server.js"]
