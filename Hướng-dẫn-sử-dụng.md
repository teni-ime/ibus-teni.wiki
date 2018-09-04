Hướng dẫn sử dụng
=================
### Menu
Thay đổi kiểu gõ, kiểu đánh dấu bằng menu, IBus Teni không có màn hình cài đặt.

   <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/ubuntu-18-menu.png" width="150"/>

### Phím tắt
Dùng phím tắt mặc định của IBus (thường là ⊞Win+Space) để chuyển đổi giữa các IME, IBus-Teni không có phím tắt để chuyển chế độ gõ

### Pre-edit
IBus-Teni dùng pre-edit để xử lý phím gõ, IBus-Teni không bật gạch chân chữ, tuy nhiên hầu hết chương trình không hỗ trợ mode này nên vẫn còn hiện đường gạch chân.
Liên quan đến pre-edit thì IBus Teni sẽ xử lý như sau:
* Pre-edit bắt đầu khi nhấn một phím a-z (thêm [] ở kiểu gõ Telex)
* Pre-edit kết thúc khi nhấn một phím ngoài a-z và ngoài 0-9 (và khác [] ở kiểu gõ Telex)
* Một chuỗi có dấu nhưng không có trong từ điển tiếng Việt sẽ được trả lại các kí tự đã gõ
* Nhấn phím Esc sẽ trả lại các phím đã gõ từ khi bắt đầu pre-edit.
* **Khi pre-edit chưa kết thúc mà nhấn chuột vào chỗ khác thì có 3 khả năng xảy ra tùy chương trình**
    * **Chữ đang gõ bị mất**
    * **Chữ đang gõ được commit vào vị trí mới con trỏ**
    * **Chữ đang gõ được commit vào vị trí cũ**
* **Vì vậy đừng quên commit: khi gõ chỉ một chữ, hoặc chữ cuối câu, hoặc sửa chữ giữa câu: nhấn phím *Ctrl* để commit.**

*<a href="https://thefullsnack.com/posts/go-tieng-viet-linux.html" target="_blank">Xem giải thích pre-edit tại thefullsnack.com</a>*

### Loại trừ ứng dụng
Khi bật lựa chọn này thì những ứng dụng nào được liệt kê trong *Danh sách loại trừ* sẽ không gõ tiếng Việt được.

Bấm vào menu *Danh sách loại trừ* để mở file chứa danh sách loại trừ, đầu file có hướng dẫn cách thêm một chương trình vào danh sách này.

### Keyboard layout
IBus Teni không đặt layout khác cho bàn phím, vì vậy menu *Show Keyboard Layout* sẽ không hiện thị gì cả.
Layout bàn phím là mặc định của hệ thống hoặc của bộ gõ trước khi chuyển đến IBus Teni.