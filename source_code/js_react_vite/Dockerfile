FROM node:26-alpine AS builder

WORKDIR /app
# tải thư viện
COPY package-lock.json .
COPY package.json .

RUN npm install
#sau khi install xong copy qua
COPY . .

RUN npm run build

# dấu chấm là vị trí của thư mục hiện tại chứa file Dockerfile
# docker build --no-cache -t js-react-vite .
# docker run --name my-react-app -d -p 3007:80  js-react-vite

FROM nginx:alpine AS runner

COPY --from=builder /app/dist /usr/share/nginx/html
