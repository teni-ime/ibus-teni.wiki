Hướng dẫn cấu hình
==================
* [Ubuntu 17,18](#ubuntu-17-18)
* [Ubuntu 16](#ubuntu-16)
* [Các distro khác](#c%C3%A1c-distro-kh%C3%A1c)

Ubuntu 17, 18
------------------
#### 1. Keyboard input method system: IBus
*Từ start menu, gõ "lang" để tìm và mở **Language support***

<img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/ubuntu-18-language-support.png" width="400"/>

#### 2. Add an input source: Vietnamese(Teni)
* Từ start menu, gõ "set" để tìm và mở **Settings***
* Tại danh sách bên trái, bấm vào **Region & Language**
* Bấm nút **[+]** bên dưới **Input sources**

  <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/ubuntu-18-region-language.png" width="600"/>

  <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/ubuntu-18-add-an-input-source.png" width="600"/>

* Gõ "viet", chọn **Vietnamese**, chọn **Vietnamese(Teni)**, bấm **Add**

  <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/ubuntu-18-add-an-input-source-vietnamese-teni.png" width="600"/>

Ubuntu 16
------------------
#### 1. Keyboard input method system: IBus
*Từ start menu, gõ "lang" để tìm và mở **Language support***

  <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/ubuntu-16-language-support.png" width="400"/>

#### 2. Add an input source: Vietnamese(Teni)
* Từ start menu, gõ "text" để tìm và mở **Text Entry***
* Bấm nút **[+]** bên dưới **Input sources to use**
* Gõ "viet", chọn **Vietnamese(Teni)(IBus)**, bấm **Add**

  <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/ubuntu-16-text-entry.png" width="600"/>

Các distro khác
---------------
#### 1. Input method: IBus
Thường có trong **Language setting**, có thể tìm thấy khi gõ "lang" tại start menu.
#### 2. IBus preferences: Add Vietnamese Teni
* Gõ "ibus" tại start menu để tìm **IBus preferences**
* Chọn tab **Input method**, bấm nút **Add**

  <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/other-ibus-preferences.png" width="500"/>

* Bấm vào nút more (3 ô vuông) và gõ "viet", chọn **Vietnamese**, chọn **Teni**, bấm **Add**

  <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/other-ibus-preferences-add.png" width="500"/>


* Một số distro khác cần phải chỉ định input method bằng biến môi trường, hãy thêm 3 dòng sau vào cuối file ~/.bashrc
(mở file này bằng cách chạy lệnh `gedit ~/.bashrc`)
```
export GTK_IM_MODULE="ibus"
export QT_IM_MODULE="ibus"
export XMODIFIERS="@im=ibus"
```
Cần logout và login lại để có tác dụng.