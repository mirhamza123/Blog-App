FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "start"]


# Stage 1: Install production dependencies
# FROM node:18-alpine AS deps

# WORKDIR /app

# COPY package*.json ./
# RUN npm ci --omit=dev

# # Stage 2: Production runtime image
# FROM node:18-alpine AS runner

# WORKDIR /app
# ENV NODE_ENV=production

# COPY --from=deps /app/node_modules ./node_modules
# COPY package*.json ./
# COPY . .

# EXPOSE 5000

# CMD ["npm", "start"]