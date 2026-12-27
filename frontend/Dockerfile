# Étape 1 : Construire l'application Angular
FROM node:22-alpine AS build

WORKDIR /app

# Copier les fichiers de dépendances
COPY package*.json ./

# Installer les dépendances Angular
RUN npm install

# Copier le code source
COPY . .

# Compiler l'application Angular
RUN npm run build


# Étape 2 : Servir l'application avec Nginx
FROM nginx:alpine

# Copier les fichiers Angular compilés
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html

# Exposer le port HTTP
EXPOSE 80

# Démarrer Nginx
CMD ["nginx", "-g", "daemon off;"]
