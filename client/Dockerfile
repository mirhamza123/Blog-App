FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host"]


# Stage 1: Build Vite/React app
# FROM node:18-alpine AS builder

# WORKDIR /app

# COPY package*.json ./
# RUN npm ci

# COPY . .
# RUN npm run build

# # Stage 2: Serve built static files with Node 'serve'
# FROM node:18-alpine AS runner

# WORKDIR /app
# RUN npm install -g serve

# COPY --from=builder /app/dist ./dist

# EXPOSE 5173

# CMD ["serve", "-s", "dist", "-l", "5173"]