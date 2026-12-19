## Run 1 server ubuntu bằng docker

```bash
# docker sẽ chạy container (ubuntu-demo) với image ubuntu:26.04
# image : hệ điều hành  lõi
# container : giống cái máy tính chạy hệ điều hành (image)
# -d : không chiếm dụng terminal
# -it : sẽ có terminal để gõ dạng lệnh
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

## touch

- Dùng để tạo file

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

- xem dung lượng ổ đĩa

```bash
df

# human readable
df -h
```

## du = disk usage

- xem dung lượng thư mục

```bash
# list ra tận thư mục con
du

# List up dung lượng ở level thư mục cha thôi, ko có show thằng con
du -sh *

# -h human readable
du -h
```

## free

xem RAM

```bash
free

# human readable
free -h
```

## top

- xem RAM realtime
- sau khi chạy nhấn `m` để xem thanh tiến trình
- thoát nhấn `ctrl + C`
- máy ec2 (AWS) : có thêm `htop` màu mè đẹp hơn về UI
- phần SWAP sẽ không dùng

<details>
<summary>top & htop</summary>

[top&amp;htop](./assets/top&htop.png)

</details>

## kill

để kill tiến trình

```bash
# kill hợp lệ từng bước
kill [PID]

# kill ép
kill -9 [PID]
```

## chmod

```bash
drwxr-xr-x   1 root root 4096 Dec 19 03:58 ..
-rwxr-xr-x

d : ký tự cho folder
- : ký tự cho file
l : symbol link
s : socket
```

Thay đổi quyền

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
# truy cập tới file , sau đó nhập giá trị vào file -> Ctrl + D lưu và thoát
cat > admin.txt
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

# di chuyển con trỏ về đầu
gg
# xóa mọi thứ sau con trỏ
dG
```

## ctrl. + R = reverse-i-search

- Tìm kiếm lại những lệnh đã gõ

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

# chạy lại lệnh nào đó sau khi show history
# chấm than + stt lệnh
!20
```

## Thư mục null -> thùng rác (xóa xong mất luôn không có lưu trữ để restore)
