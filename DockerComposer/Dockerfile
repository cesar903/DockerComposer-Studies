# Define a imagem base usada para criar o container.
# Aqui usamos Node.js versão 20 rodando sobre Alpine Linux.
# Alpine é uma distribuição Linux extremamente leve, ideal para containers
# porque reduz o tamanho final da imagem.
FROM node:20-alpine


# Define o diretório de trabalho dentro do container.
# Todos os próximos comandos serão executados dentro de /app.
# Se a pasta não existir, o Docker cria automaticamente.
WORKDIR /app


# Copia os arquivos package.json e package-lock.json
# da máquina local para dentro do container no diretório /app.
# O * significa que ele pega ambos arquivos.
# Isso é feito separado do restante do código para aproveitar o cache do Docker.
COPY package*.json ./


# Executa o comando npm install dentro do container.
# Isso instala todas as dependências do projeto definidas no package.json
# e cria a pasta node_modules dentro do container.
RUN npm install


# Copia todo o restante do código da aplicação
# (src, assets, configs, etc) da máquina local para dentro do container.
COPY . .


# Executa o script de build do projeto definido no package.json.
# No caso de projetos React com Vite, esse comando geralmente gera
# os arquivos otimizados de produção dentro da pasta "dist".
RUN npm run build


# Instala globalmente o pacote "serve".
# Esse pacote é um pequeno servidor HTTP usado para servir
# arquivos estáticos (como o build do React) em produção.
RUN npm install -g serve


# Informa ao Docker que a aplicação dentro do container
# utiliza a porta 3000.
# Isso é apenas informativo para o Docker; a porta só ficará acessível
# externamente se for mapeada quando o container for executado.
EXPOSE 3000


# Define o comando padrão que será executado quando o container iniciar.
# "serve -s dist -l 3000" significa:
# - serve → servidor estático
# - -s dist → serve a pasta "dist" (build do React)
# - -l 3000 → roda o servidor na porta 3000
CMD ["serve", "-s", "dist", "-l", "3000"]