# syntax=docker/dockerfile:1

# ============ Étape 1 : build de l'application React ============
FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# ============ Étape 2 : Nginx sert les fichiers statiques ============
# Variante "unprivileged" : Nginx tourne sans root et écoute sur le port 8080.
FROM nginxinc/nginx-unprivileged:alpine

COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist /usr/share/nginx/html

ENV BACKEND_URL=http://backend:8080

EXPOSE 8080