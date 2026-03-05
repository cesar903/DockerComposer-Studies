FROM node:20-alpine

WORKDIR /app

# Copia os arquivos de dependências
COPY package*.json ./

# Instala as dependências (express, mysql2, cors, dotenv)
RUN npm install

# Copia o código fonte (index.js, etc)
COPY . .

# REMOVIDO: RUN npm run build (Não é necessário para JS puro)

EXPOSE 5000

# Comando para iniciar o servidor
CMD ["npm", "start"]