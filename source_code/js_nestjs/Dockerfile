FROM node:26-alpine AS builder

WORKDIR /app
# Tải thư viện
COPY package-lock.json .
COPY package.json .
RUN npm install
# Copy source code 
COPY . .
# Build source code
RUN npm run build

# Tạo stage 2 để chứa build code
FROM node:26-alpine AS runner

WORKDIR /app

# from bắt đầu từ /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

CMD ["node","./dist/main.js"]


# docker build -t nest-image .
# docker run --name my-nest-app -d -p 3008:3000 --env-file=.env nest-image