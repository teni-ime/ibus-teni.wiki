Mục lục
-------
* [Tải package và cài đặt](#tải-package-và-cài-đặt)
* [Thêm repository và cài đặt](#thêm-repository-và-cài-đặt)
* [Tải mã nguồn, build và install](#tải-mã-nguồn-build-và-install)

Tải package và cài đặt
----------------------


Thêm repository và cài đặt
-------------------------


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