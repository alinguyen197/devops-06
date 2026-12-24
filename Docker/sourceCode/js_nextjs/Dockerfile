FROM node:22-alpine AS builder

WORKDIR /app

# chỉ mang những file cần thiết để tải thư viện
COPY ./package.json .
COPY ./package-lock.json .

# cài thư viện gây tốn nhiều thời gian nhất
RUN npm install

COPY . .

# build source ngôn ngữ
RUN npm run build

# run source
# lệnh CMD sẽ được auto chạy khi start container
CMD ["npm", "start"]

# cắt tỉa source node_module
# RUN npm prune --omit=dev


# dấu . là nơi đứng của docker file
# docker build . -t nextjs-demo
# docker run -d -p 3005:3000 --name nextjs-demo nextjs-demo


#####################
#####################

FROM node:22-alpine AS runner 

WORKDIR /app

# --from=builder: luôn đứng ở folder /
# copy từ from app của builder ở trên copy qua runner ở dưới . = app
# COPY --from=builder /app/node_modules ./node_modules
# COPY --from=builder /app/.next ./.next
# COPY --from=builder /app/public ./public
# COPY --from=builder /app/package.json .

# tối ưu bằng cách dùng standalone tối ưu của nextjs 
COPY --from=builder /app/.next/standalone .
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

# change dockerfile sửa thì phải build lại
CMD ["node", "server.js"]