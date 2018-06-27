# Bắt đầu
Bộ gõ Teni được bắt đầu phát triển từ tháng 4/2018, sau khi anh [Lê Quốc Tuấn kêu gọi bảo trì và phát triển ibus-unikey](https://github.com/vn-input/ibus-unikey/issues/14).
Tại thời điểm đó thì ibus-unikey có lỗi hay bị nhảy chữ về đầu dòng khi chat Facebook.
Nhiều người chuyển sang dùng fcitx-unikey, cũng khá ổn, tuy nhiên một vài chương trình thì dòng chữ đang gõ bị lệch ra ngoài. 

IBus Unikey là một bộ gõ sử dụng Unikey Engine, có đầy đủ tính năng như Unikey trên Windows.
Phát triển và bảo trì chắc sẽ tốn rất nhiều công sức.

# Quyết định
Tôi quyết định làm một bộ gõ mới từ đầu với tiêu chí đơn giản:

- Bảng mã chỉ Unicode là đủ, 10 năm nay tôi đã không còn dùng bảng mã TCVN3 hay VNI rồi.
- Kiểu gõ Telex là đủ, sau đổi thành Teni (**Te**lex + V**ni**) và thêm kiểu gõ chỉ Vni.

# Hướng phát triển
Unikey Engine là một engine gõ tiếng Việt chuẩn nhất mà tôi biết (ngoài ra còn có [bộ gõ AVIM](https://vi.wikipedia.org/wiki/Wikipedia:G%C3%B5_ti%E1%BA%BFng_Vi%E1%BB%87t) và [BoGoEngine](https://github.com/BoGoEngine)).
Tuy nhiên tôi thấy Unikey engine khá "cứng": quy tắc kết hợp dấu được thể hiện trong code, khi có một chữ nào đó ngoài những quy tắc đã code thì phải sửa code. 
Ví dụ như chữ "Đắk Lắk" là ngoại lệ mà Unikey engine không thể gõ "Ddawks Lawks" là ra được.

Hướng phát triển của tôi là sử dụng từ điển để đặt dấu thanh, một từ có trong từ điển thì sẽ gõ ra được.
Và tôi tìm thấy nguồn dữ liệu để tạo bộ từ điển tiếng Việt:

   - [Dữ liệu từ điển tiếng Việt của Hồ Ngọc Đức](http://www.informatik.uni-leipzig.de/~duc/Dict/)
   - [Danh sách viết tắt trong tiếng Việt](https://sites.google.com/site/ngo2uochung/research/dsviettat-tieng-viet)

### Dấu thanh trong tiếng Việt
Khi tạo dữ liệu từ tiếng Việt thì tôi mới quan tâm đến [2 kiểu bỏ dấu thanh trong tiếng Việt](https://vi.wikipedia.org/wiki/Quy_t%E1%BA%AFc_%C4%91%E1%BA%B7t_d%E1%BA%A5u_thanh_trong_ch%E1%BB%AF_qu%E1%BB%91c_ng%E1%BB%AF): kiểu cũ và kiểu mới.
Trước giờ tôi chỉ dùng kiểu cũ và thấy hầu hết tiếng Việt tôi đã đọc đều bỏ dấu kiểu cũ, ngay cả trên CMND, hộ chiếu và tờ tiền đều bỏ dấu kiểu cũ.
Tranh cãi về 2 kiểu bỏ dấu này tốn bao nhiêu bài viết, bình luận, phản biện, cuối cùng thì vẫn đang tồn tại 2 kiểu bỏ dấu _đều đúng_.
Liệt kê ra thì chỉ có 90 chữ là bỏ dấu thanh khác nhau thôi:
  + kiểu cũ: [vietnamese.std.dict](https://github.com/teni-ime/ibus-teni/blob/master/dict/vietnamese.std.dict)
  + kiểu mới: [vietnamese.new.dict](https://github.com/teni-ime/ibus-teni/blob/master/dict/vietnamese.new.dict)

# Phát hành
- Phiên bản thử nghiệm không công khai hoàn thành vào cuối tháng 5/2018
- Phiên bản thử nghiệm công khai dự kiến phát hành vào đầu tháng 7/2018
- Phiên bản chính thức dự kiến phát hành sau thử nghiệm công khai 2 tuần
