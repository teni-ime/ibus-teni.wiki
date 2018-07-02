Hướng dẫn sử dụng
=================
### Menu
Thay đổi kiểu gõ, kiểu đánh dấu bằng menu, IBus Teni không có màn hình cài đặt.

   <img src="https://raw.githubusercontent.com/teni-ime/ibus-teni/resource/ubuntu-18-menu.png" width="150"/>


### Phím tắt
Dùng phím tắt mặc định của IBus (thường là ⊞Win+Space) để chuyển đổi giữa các IME, IBus-Teni không có phím tắt để chuyển chế độ gõ

### Pre-edit
*<a href="https://thefullsnack.com/posts/go-tieng-viet-linux.html" target="_blank">Xem giải thích pre-edit tại thefullsnack.com</a>*

IBus-Teni dùng pre-edit để xử lý phím gõ, mặc định sẽ có gạch chân chữ khi đang gõ (có một số chương trình sẽ không hiện đường gạch chân). Liên quan đến pre-edit thì IBus Teni sẽ xử lý như sau:
* Pre-edit bắt đầu khi nhấn một phím a-z
* Pre-edit kết thúc khi nhấn một phím ngoài a-z và ngoài 0-9
* Một chuỗi được commit vào vị trí con trỏ khi pre-edit kết thúc với một chuỗi khác rỗng
* Một chuỗi có dấu nhưng không có trong từ điển tiếng Việt sẽ được trả lại các kí tự đã gõ
* Khi pre-edit kết thúc bằng một phím kí tự (space hoặc các dấu !"#$%&'()~=~|... ) hoặc phím ⏎  thì các phím đó sẽ được thêm vào chuỗi commit
* Khi pre-edit kết thúc bằng một phím phím điều khiển (Ctrl, Tab, F1-F12, Insert, Delete, Home, End, PgUp, PgDn, ↑→↓←,... ) thì phím điều khiển sẽ bị lượt bỏ
  * Khi pre-edit kết thúc bằng phím Esc thì chuỗi commit là các phím đã gõ ban đầu.
  * **Khi pre-edit chưa kết thúc mà nhấn chuột vào chỗ khác thì có 3 khả năng xảy ra tùy chương trình**
    * **Chữ đang gõ bị mất**
    * **Chữ đang gõ được commit vào vị trí mới con trỏ**
    * **Chữ đang gõ được commit vào vị trí cũ**
  * **Vì vậy đừng quên commit: khi gõ chỉ một chữ, hoặc chữ cuối câu, hoặc sửa chữ giữa câu: nhấn Ctrl hoặc phím mũi tên (↑→↓←) để commit.**