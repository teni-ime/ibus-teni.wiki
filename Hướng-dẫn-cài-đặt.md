Mục lục
-------
* [Tải package và cài đặt](#tải-package-và-cài-đặt)
* [Thêm repository và cài đặt](#thêm-repository-và-cài-đặt)
* [Tải mã nguồn, build và install](#tải-mã-nguồn-build-và-install)

Tải package và cài đặt
----------------------
1. Tải package tại trang [release](https://github.com/teni-ime/ibus-teni/releases)
2. Cài đặt bằng cách double click vào file, nếu file không được mở bằng trình cài đặt thì chạy command tại thư mục chứa file
 * Ubuntu/Kali/.../Debian: `sudo dpkg -i ibus-teni-<version>.deb`
 * CentOS/Fedora/.../RedHat: `rpm -i ibus-teni-<version>.rpm`
 * Manjaro/.../Arch: `sudo pacman -U ibus-teni-<version>.tar.gz`
3. Restart IBus bằng command: `ibus restart`

*Sau khi cài đặt xong thì cần cấu hình Input method và IBus: [[Hướng dẫn cấu hình]]*

Thêm repository và cài đặt
-------------------------
(Cập nhật khi release bản chính thức)


Tải mã nguồn, build và install
------------------------------

1. Cài đặt package cần thiết
* **go** (Centos, Fedora, openSuse,...) hoặc **golang** (Ubuntu, Debian, ArchLinux,...) để build
* **make** để chạy Makefile
 ```sh
  sudo apt install make golang -y
  #hoặc
  sudo yum install make go -y
 ```
2. Clone hoặc tải mã nguồn
3. Build và install
 ```sh
  sudo make install
 ```
4. Gỡ bỏ:
 ```sh
  sudo make uninstall
 ```