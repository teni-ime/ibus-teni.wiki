Mục lục
-------
* [Tải package và cài đặt](#tải-package-và-cài-đặt)
* [Thêm repository và cài đặt](#thêm-repository-và-cài-đặt)
* [Tải mã nguồn, build và install](#tải-mã-nguồn-build-và-install)
* [Cho phép đọc event chuột](#cho-phép-đọc-event-chuột)

Tải package và cài đặt
----------------------
1. Tải package tại trang [release](https://github.com/teni-ime/ibus-teni/releases)
2. Cài đặt bằng cách double click vào file, nếu file không được mở bằng trình cài đặt thì chạy command tại thư mục chứa file
 * Ubuntu/Kali/.../Debian: `sudo dpkg -i ibus-teni-<version>.deb`
 * CentOS/Fedora/.../RedHat: `sudo rpm -i ibus-teni-<version>.rpm`
 * Manjaro/.../Arch: `sudo pacman -U ibus-teni-<version>.tar.gz`
3. Restart IBus bằng command: `ibus restart`

*Sau khi cài đặt xong thì cần cấu hình Input method và IBus: [[Hướng dẫn cấu hình]]*

Thêm repository và cài đặt
-------------------------
IBus-teni sử dụng openSUSE Build Service để build, [tại đây](https://build.opensuse.org/package/show/home:vietnamese/ibus-teni) bạn có thể tự kiểm tra source code và kết quả build.

Hướng dẫn add repository và cài đặt bằng command cho từng OS được tạo ra bởi openSUSE Build Service [tại đây](https://software.opensuse.org/download.html?project=home:vietnamese&package=ibus-teni).

Bên dưới là các OS có package được build sẵn.

  <a href="https://software.opensuse.org/download.html?project=home:vietnamese&package=ibus-teni"><img width="400px" src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/software.opensuse.org.ibus-teni.png" /></a>

#### Cài đặt từ PPA (cho Ubuntu)
```sh
sudo add-apt-repository ppa:teni-ime/ibus-teni
sudo apt-get update
sudo apt-get install ibus-teni
```

Tải mã nguồn, build và install
------------------------------

1. Cài đặt package cần thiết
* **go** (Centos, Fedora, openSuse,...) hoặc **golang** (Ubuntu, Debian, ArchLinux,...) để compile
* **libX11-devel** hoặc **libx11-dev** cần cho chức năng "loại trừ ứng dụng"
* **make** để chạy Makefile
 ```sh
  sudo apt install make golang libx11-dev -y
  #hoặc
  sudo yum install make go libX11-devel -y
 ```
2. Clone hoặc [tải mã nguồn](https://github.com/teni-ime/ibus-teni/archive/master.zip)
3. Build và install
 ```sh
  sudo make install
 ```
4. Restart IBus:
 ```sh
  ibus restart
 ```
* Gỡ bỏ:
 ```sh
  sudo make uninstall
 ```

Cho phép đọc event chuột
-----------------------
Việc click chuột khi đang gõ khiến cho chữ đang được gõ sẽ bị nhảy đến vị trí mới của con trỏ. ibus-teni có thể xử lý event click chuột bằng cách đọc trực tiếp từ */dev/input/mice*, khi click chuột sẽ reset pre-edit và có thể bắt đầu gõ tại vị trí mới bình thường.

Tuy nhiên */dev/input/mice* là file của hệ điều hành và người dùng không có quyền đọc nội dung từ file này.
Do đó để cho phép ibus-teni xử lý event click chuột cần cấp quyền đọc cho file trên bằng command bên dưới.
```sh
sudo chmod +r /dev/input/mice
```

