# tên image đã tạo
# hướng dẫn source BE và FE chạy chung container
# BE
FROM nest-image AS be_nestjs

# FE
FROM js_nextjs AS fe_nextjs

FROM node:24-alpine

# workdir viết như bên dưới là cd, tức là đang đứng ngay thư mục này luôn
WORKDIR /app/be
COPY --from=be_nestjs /app .
# COPY --from=be_nestjs /app/dist .
# COPY --from=be_nestjs /app/node_modules .


WORKDIR /app/fe

COPY --from=fe_nextjs /app .

# COPY --from=fe_nextjs /app/.next .
# COPY --from=fe_nextjs /app/node_modules .
# COPY --from=fe_nextjs /app/package.json .
# COPY --from=fe_nextjs /app/server.js .

# CMD sẽ chạy source khi container run

#BE
# CMD ["node","dist/main.js","server.js"]
# sh : công cụ của linux là công cụ shell
# "" là các tham số 
# ten_file.sh
# -c : command line
# set port cho be
CMD ["sh","-c","PORT=3001 node /app/be/dist/main.js & node /app/fe/server.js"] 

#FE
# CMD ["node","server.js"]


# docker build -t nest_next_js .
# docker run --name nest_next_js -d -p 8005:3001 -p 3008:3000 --env-file=../../js_nestjs/.env nest_next_js 