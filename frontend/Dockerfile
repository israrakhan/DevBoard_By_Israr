# # Stage 1 — build the app into static files
# FROM node:20-alpine AS build
# WORKDIR /app
# COPY package*.json ./
# RUN npm ci --legacy-peer-deps
# COPY . .
# RUN npm run build

# # Stage 2 — small image that only serves the build (no nginx)
# FROM node:20-alpine
# WORKDIR /app
# RUN npm install -g vite@5 && npm cache clean --force
# COPY --from=build /app/dist ./dist
# COPY vite.preview.config.js ./vite.config.js
# EXPOSE 4173
# CMD ["vite", "preview", "--host", "0.0.0.0", "--port", "4173"]

# ------------------------------------------------------------------
# FROM node:22-alpine AS build
# WORKDIR /app

# COPY package.json package-lock.json ./
# RUN npm ci --legacy-peer-deps

# COPY . .
# RUN npm run build

# FROM node:22-alpine AS runtime
# ENV NODE_ENV=production PORT=4173
# WORKDIR /app

# COPY --from=build --chown=node:node /app/dist ./dist
# COPY --chown=node:node static-server.mjs ./static-server.mjs

# USER node
# EXPOSE 4173
# CMD ["node", "static-server.mjs"]
# ------------------------------------------------------------------
    # Build the Vite application; this stage is not included in the runtime image.
FROM node:20-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci --legacy-peer-deps

COPY . .
RUN npm run build

# Serve only static assets. Node, npm, Vite, and esbuild are absent from the runtime image.
FROM nginx:alpine AS runtime
COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=build --chown=nginx:nginx /app/dist/ /usr/share/nginx/html/

EXPOSE 8080
# USER 101:101
ENTRYPOINT ["nginx", "-g", "daemon off;"]
