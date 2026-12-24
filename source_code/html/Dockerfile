# alpine là phiên bản tối ưu nhẹ
# máy cài nginx
FROM nginx:alpine 

# tạo folder workdir
# WORKDIR /usr/share/nginx/html

# Mang vào folder của nginx
COPY . /usr/share/nginx/html


# docker build -t html-image . 
# port mặc định của nginx : 80
# docker run --name html-container -d -p 3006:80 html-image