## 1. Image

=> Bản chất là như là 1 máy ubuntu bình thường và cộng thêm source code hay nội dung gì đó bạn đưa vào

- Source code ở trạng thái sẵn sàng run (sau khi build ra thì nó tĩnh thôi chưa chạy được cần chạy thêm với container có port)
- Tạo image
- Cài thêm extentions : Docker, Container Tool, Docker DX
  - [https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers)
  - [https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)
  - [https://marketplace.visualstudio.com/items?itemName=docker.docker](https://marketplace.visualstudio.com/items?itemName=docker.docker)

- Tool debug image :
  - Dive : [github.com/wagoodman/dive](https://github.com/wagoodman/dive)

```bash
# -t là đặt tên
docker build . -t nextjs-demo
# ký tự chấm (.) là đứng tại thư mục hiện tại có dockerfile => lệnh có dấu . thì nên chú ý
 devops-06/Docker/src/source_code/js_nextjs main ✗ ❯ docker build . -t nextjs-demo

# list up image
docker image list
docker image ls

# Xóa image
docker image remove [CONTAINER_NAME/ID]
docker rmi [CONTAINER_NAME/ID]
```

=> Sau khi cài xong sẽ tạo ra 1 image

- Để view image bóc tách thì dùng : dive nextjs-demo
- Cách cài dive : brew dive (macos)

Folder sau khi chạy build img sẽ giống với thư mục khi tạo ra 1 container

[img&amp;container](./assets/exportImg.png)

## 2. Container

- `-p`: publish => giá trị sử dụng là port
- `-d`: chạy ngầm không chiếm terminal

```bash

# bên trái port từ máy host -> container, bên phải là port container -> source code
# tên image để cuối
# --name là tên của container
docker run -d -p 3005:3000 --name nextjs-demo nextjs-demo # lệnh run tạo container với image

# -f: xem log real time
docker logs [Container_name/id] -f

# xem thông tin của container
docker inspect next nextjs-demo

#
docker container/image remove/rm/rmi [CONTAINER_NAME/ID]
docker container/image stop [CONTAINER_NAME/ID]
docker container.image restart [CONTAINER_NAME/ID]
```

- Port:
  [port](./assets/port.png)

## 3. Network (mạng LAN)

[Network](./assets/network.png)

- cho các container nói chuyện với nhau:
  - ip: chỉ với network bridge (default) => 1 Container tạo ra được gắn với bridge (có địa chỉ IP không có domain) default không có gắn thêm mạng => thì 2 container sẽ gọi được với nhau thông qua IP
    - không dùng IP gọi nhau, vì khi restart địa chỉ IP bị thay đổi

  - tên container (domain): chỉ khi chủ động gắn network do chính mình tạo ra
    - phải dùng do domain sẽ không thay đổi

  - tên service docker compose => tự gắn gọi nhau bằng service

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

=> Sẽ gắn 1 cái network vào 2 container : thì chung 1 network sẽ giao tiếp được với nhau


# để check connect
# trả về html là connect được
# url dùng ip hoặc tên container đều được (phải gắn network)
curl url
```

_Chú ý:_

> Trong docker các container giao tiếp với nhau port bên tay phải
> Ngoài local gọi vào docker thì dùng tay trái (3005:3000)

## 4. Volume

- Mount Directory (sẽ xuất hiện trong container và ngoài máy host)
  - Truyền dữ liệu từ máy host vào container
  - Thư mục trên máy host mà chưa có, thì docker sẽ tự tạo folder (nên chuẩn bị trước folder)
- Mount Volume (name volume)
  - Tạo container mà không mount: mặc định docker sẽ tự tạo `anonymous volumne`, sẽ bị xóa cùng container
  - Tạo container mà có mount: `name volumne`, không bị xóa cùng container
- Backup volume
- Restore volume

```Shell
docker volume list
docker volume create [VOLUME_NAME]
docker volume remove [VOLUME_NAME]


# THỰC HÀNH
docker volume create demo
docker volume remove demo

# Mount volume
docker run --name database　-v [VOLUME_NAME]:[DIRECTORY]

# Mount directory
# Di chuyển vị trí đứng của terminal
# ./ = dấu . là root(pc name)          / = big root
docker run --name ubuntu_mount_directory -v ./folder_host:/folder_container -d -it ubuntu:26.04
```

### 4.1 back_up volume

```bash
docker volume create database_volume

# postgres 18 - run 1 cái container bên trong chạy postgres => tự mount volume
# database_volume:/var/lib/postgres => đường dẫn mỗi database sẽ khác nhau
docker run --name database_volume -e POSTGRES_PASSWORD=12345 -d -p 5432:5432 -v database_volume:/var/lib/postgres postgres:18

# Mongo
docker volume create mongo_data_volume
docker run --name mongo -d -v mongo_data_volume:/data/db mongo

# MySQL
docker volume create mysql_data_volume
docker run --name mysql -d -v mysql_data_volume:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 mysql

# SQL Server
docker volume create sqlserver_data_volume
docker run --name sqlserver -d -v sqlserver_data_volume:/var/opt/mssql -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD='YourStrong!Pass123' mcr.microsoft.com/mssql/server:2022-latest
```

- nạp dữ liệu fake

```bash
docker exec -it database_volume bash

psql -U postgres

# list database
\list

# list table
\dt

\connect postgres

SELECT current_database();

# tạo dữ liệu
CREATE TABLE users (name VARCHAR(255));
INSERT INTO users (name) VALUES('name 1'), ('name 2'), ('name 3'), ('name 4'), ('name 5');

SELECT * FROM users;
```

```bash
docker container stop database
docker container remove database

# https://docs.docker.com/engine/storage/volumes/

# doc: docker run --rm --volumes-from dbstore -v $(pwd):/backup ubuntu tar cvf /backup/backup.tar /dbdata

docker run --rm -d -it \
    -v dbstore:/dir \
    -v "$(pwd)":/backup \
    ubuntu:26.04 \
    tar cvf /backup/backup.tar /dbdata

# --rm: tạo nháp 1 container, sẽ bị xoá sau khi lệnh thực thi xong
# tar: công cụ nén và giải nén
# c: create
# v: verbose in tên file ra terminal
# f: tên file là gì

# làm từng bước

# 1. Tạo container
docker run --name database_backup -d -it \
    -v database_volume:/backup_volume \
    -v "$(pwd)"/backup_directory_host:/backkup_directory_container \
    ubuntu:26.04

# 2. cd vào 2 nơi mount
docker exec -it database_backup bash
cd /backup_volume
cd /backkup_directory_container

# 3. chạy công cụ tar để tạo file
tar cvf /backkup_directory_container/data_postgres.tar -C /backup_volume .

# gom lại 1 lệnh
docker run --rm \
    -v database_volume:/backup_volume \
    -v "$(pwd)"/backup_directory_host:/backkup_directory_container \
    ubuntu:26.04 \
    tar cvf /backkup_directory_container/data_postgres.tar -C /backup_volume .
```

### 4.2 restore_volume

```bash
# doc: docker run --rm --volumes-from dbstore2 -v $(pwd):/backup ubuntu bash -c "cd /dbdata && tar xvf /backup/backup.tar --strip 1"

docker run --rm \
    -v database_volume_new:/restore_volume \
    -v "$(pwd)"/restore_directory_host:/restore_directory_container \
    ubuntu:26.04 \
    tar xvf /restore_directory_container/data_postgres.tar -C /restore_volume

# tạo container database mới dùng volume mới
docker run --name database_new -e POSTGRES_PASSWORD=12345 -d -p 5432:5432 -v database_volume_new:/var/lib/postgresql postgres:18

# kiểm tra dữ liệu có restore được hay không
docker exec -it database_new bash

psql -U postgres

SELECT * FROM users;
```

## 5. Tối ưu build image

## Build với ngôn ngữ

## Clear tránh đầy ổ cứng (lưu trữ)
