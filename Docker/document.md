## Image - hình ảnh

- Source code ở trạng thái sẵn sàng run
- Tạo image
- Cài thêm extentions : Docker, Container Tool, Docker DX
- Tool debug image : docker dive

```bash
# -t là đặt tên
docker build . -t nextjs-demo
# ký tự chấm là đứng tại thư mục hiện tại có dockerfile
 devops-06/Docker/src/source_code/js_nextjs main ✗ ❯ docker build . -t nextjs-demo
```

=> Sau khi cài xong sẽ tạo ra 1 image

- Để view image bóc tách thì dùng : dive nextjs-demo

## Container

- `-p`: publish => giá trị sử dụng là port
- `-d`: chạy ngầm không chiếm terminal

```bash
# bên trái port máy , bên phải là port source code
# tên image để cuối
# --name là tên của container

docker run -d -p 3005:3000 --name nextjs-demo nextjs-demo # lệnh chạy container

# -f: xem log real time
docker logs [Container_name/id] -f

docker inspect next nextjs-demo

#
docker container/image remove [CONTAINER_NAME/ID]
docker container/image stop [CONTAINER_NAME/ID]
```

## Network

- cho các container nói chuyện với nhau
  - ip: chỉ với network bridge (default)
    - không dùng IP gọi nhau, vì khi restart địa chỉ IP bị thay đổi
  - tên container (domain): chỉ khi chủ động gắn network do chính mình tạo ra
    - domain sẽ không thay đổi
  - tên service docker compose

- bridge:
  - network mặc định cho container
- host:
  - sử dụng network của máy tính cá nhân, dễ bị trùng port
- name:
  - container bị cô lập

```bash
docker network list
docker network ls

docker network remove [NETWORK_NAME/ID]
docker network disconnect [NETWORK_NAME/ID]

# gắn 1 cái network vào container
docker network connect/disconnect [NETWORK_NAME/ID] [container_name]
# tạo 1 cái network
docker network create [NETWORK_NAME]
```

_Chú ý:_

> Trong docker các container giao tiếp với nhau port bên tay phải
> Ngoài docker gọi vào thì dùng tay phải

## Volume

## Tối ưu build image

## Build với ngôn ngữ

## Clear tránh đầy ổ cứng (lưu trữ)
