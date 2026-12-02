# Stage 1: Build Angular application
FROM node:24-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

# Inject API_URL into production environment.ts at build time
ARG API_URL=http://localhost:8080
RUN node -e "const fs = require('fs'); const p = 'src/environments/environment.ts'; const c = fs.readFileSync(p, 'utf8').replace(/apiUrl:\s*'[^']*'/, 'apiUrl: ' + JSON.stringify(process.env.API_URL)); fs.writeFileSync(p, c);"

RUN npm run build

# Stage 2: Serve with Nginx
FROM nginx:alpine

# Custom Nginx config for Angular SPA routing
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy compiled Angular production bundle
COPY --from=builder /app/dist/riwitask/browser /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
