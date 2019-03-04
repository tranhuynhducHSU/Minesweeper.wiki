# Tạo trò chơi trên console.

Quy tắc và luật chơi.
   +Ô đầu tiên được chọn sẽ luôn "an toàn" (không là bomb). Tránh chọn bomb dựa vào các số đã có.
Logic trò chơi.
   +Sau lần nhấn đầu tiên:
     +Tạo ra bomb khác vị trí được nhấn với số lượng tùy vào độ khó đã chọn(càng khó càng nhiều bomb).
     +Dựa vào số lượng bomb quanh vị trí được nhấn đầu tiên là:
       +Số 1-8 dựa vào số bomb xung quanh.
       +"Loang": các ô quanh nó đều không có bomb và loang đến ô số hoặc biên.
   +Trò chơi kết thúc khi: chọn phải bomb(thua) hoặc tất cả các ô khác bomb đều được mở(thắng).

Ý tưởng: tạo ra game dò mìn phiên bản đơn giản. Nhập dữ liệu và chơi game bằng bàn phím.
   +Tạo bảng để chơi(9x9, 16x16, 30x30).
   +Chọn ô bằng cách nhập vị trí x,y.
Thực thi:
   +Chọn bảng: tạo ra mảng hai chiều với mỗi phần tử là "sell".
   +Chọn vị trí mở đầu tiên.
   +Xuất danh sách bomb(khác vị trí đầu tiên).
   +Gán danh sách bomb vào bảng.
   +Gán số cho toàn  bộ các ô trong bảng ,số của ô dựa vào số bom xung quanh nó(cận 8).
   +Ẩn tất cả các số và bomb.
   +Xét vị trí đầu tiên: +Nếu là số: mở ra.
                         +Nếu là ô trắng(ô số 0) thì loang quanh nó
                             Thuật toán loang: loang đến các ô cận 8 có giá trị trắng. Các ô trắng loang tiếp đến khi chạm ô số
   +Tiếp tục cho mở đến khi mở phải ô bomb hoặc tất cả các ô ngoại trừ ô bomb đều được mở thì trò chơi kết thúc.



   


