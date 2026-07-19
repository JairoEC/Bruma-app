# --- Etapa 1: Construcción (Build) ---
FROM node:20-alpine AS build
WORKDIR /app

# Copiamos archivos de dependencias para aprovechar el caché
COPY package*.json ./
RUN npm install

# Copiamos el resto del código y compilamos
COPY . .
RUN npm run build --prod

# --- Etapa 2: Servir con Nginx ---
FROM nginx:alpine

# Copiamos el build generado en la etapa anterior a la carpeta de Nginx
# Nota: Ajusta 'mi-proyecto' al nombre que aparece en tu archivo angular.json
COPY --from=build /app/dist/cafeteria-frontend/browser /usr/share/nginx/html

# AQUÍ ES DONDE APLICAS EL CAMBIO:
# Sobrescribimos la configuración por defecto de Nginx con la nuestra
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Exponemos el puerto 80
EXPOSE 80

# Comando para iniciar Nginx
CMD ["nginx", "-g", "daemon off;"]
