FROM node:22-alpine

WORKDIR /app

COPY . .

# cài thư viện
RUN npm install

# build source ngôn ngữ
RUN npm run build

# run source
# lệnh CMD sẽ được auto chạy khi start container
CMD ["npm", "start"]

# docker build . -t nextjs-demo
# docker run -d -p 3005:3000 --name nextjs-demo nextjs-demo
