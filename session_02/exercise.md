## Run 1 server ubuntu bằng docker

```bash
docker run -d -it --name ubuntu-demo ubuntu:26.04
# Truy cập
docker exec -it ubuntu-demo bash
# list up
ls
# list up dạng cột
ls -l
# list ra danh sách + những file ẩn
ls -a
# hiển thị file ẩn + hiển thị dọc
ls -la
```

## cd - change directory

```bash
# truy cập vào folder cá nhân (Home/Desk), bất kể đứng ở đâu
cd
# truy cập vào folder cá nhân (root...) (Home/Desk), bất kể đứng ở đâu
cd ~
# folder gốc bự nhất
cd /
# 1 dấu chấm folder hiện tại, dùng để đi tới
cd .
# 2 dấu chấm folder cha, dùng để lùi (lùi từng cấp)
cd ..
# quay về folder trước đó đã đứng (không theo cấp bật)
cd -
```

## directory

- Absolute path: path tuyệt đối
  - cứng ngắc
  - luôn bắt đầu bằng dấu /
- Relative path: path tương đối
  - linh hoạt
  - không bắt đầu từ dấu /

## pwd = print working directory

show path đang đứng

## mkdir = make directory

dùng để tạo folder

## rm = remove

xóa file hoặc thư mục

- không có thùng rác như máy tính cá nhân
- `r`: recursive xóa thư mục và toàn bộ file, thư mục con bên trong
- `f`: ép xóa

```bash
rm -rf <directory>
```

## mv = move

```bash
mv <directory from> <directory to>
```

- di chuyển

## cp = copy

```bash
cp <directory from> <directory to>
```

- `-r`: copy tất cả các file bên trong folder

## df = disk free

- xem dung lượng

```bash
df

# human readable
df -h

# du = disk usage
du
# List up dung lượng
du -sh *
# Tìm folder chiếm dung lượng
du -h
```

## free

xem RAM

```bash
free
```

## top

xem realtime

## kill

để kill tiến trình

```bash
# kill hợp lệ từng bước
kill [PID]
# kill ép
kill -9 [PID]
```

## chmod

thay đổi quyền

- dạng số
  - 4 r: read
  - 2 w: write
  - 1 e: excute

```bash
chmod 700 [directory]
```

- dạng chữ(dễ nhớ)
  - u: user
  - g: group
  - o: other
    `+` : upsert (chưa có thì tạo mới còn không thì update)
    `-` : remove
    `=` : replace

```bash
chmod u=rwx,g=x,o=rx [directory]
# xóa hết
chmod u=,g=,o= [directory]
```

## Tạo file

- 3 công cụ trình soạn thảo
  - cat: thường được cài, dở nhất => show nhanh file
  - vim: ít hơn , xịn => chỉnh sửa nội dung
  - nano: xịn nữa nữa

```bash
# >:replace
# >>: append vào cuối
cat > admin.txt abc
```

## Cài công cụ với apt (quản lý gói package) - Ubuntu/Linux Mint/Debian

```bash
apt update && apt install vim
```

## vim

```bash
vim [ten_file]
# insert
i
# save & exit
:wq

# di chuyển con trỏ về đầu và xóa mọi thứ sau con trỏ
gg
dG
```

## ctrl. + R

reverse-i-search

## grep

tìm kiếm nội dung file

```bash
grep "B" docker.json
```

## pipe `|`

- lấy output của command bên trái làm input của command bên phải

```bash
cat docker.conf | grep "B"
```

## history

- show ra lịch sử lệnh

```bash
history

!20 # chấm than + stt lệnh
```
