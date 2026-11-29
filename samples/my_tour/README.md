# Thư mục tour của bạn

Cấu trúc giống thư mục `samples/zind`, nhưng không có số liệu chuẩn. Web chỉ cho luyện thao tác, không chấm điểm được.

```
my_tour/
├── tour.json      ← danh sách ảnh, tên phòng, chiều cao camera
└── panos/
    ├── 01.jpg     ← ảnh 360° dạng equirectangular, tỉ lệ 2:1
    ├── 02.jpg
    └── ...
```

## Cách làm

1. Chép ảnh 360° vào thư mục `panos/`.
2. Sửa `tour.json`: mỗi ảnh một dòng, gồm `file` (đường dẫn ảnh) và `name` (tên phòng hiện ở cột camera).
   - `cameraHeight` là chiều cao camera, tính bằng mét. Trong video, app hiển thị Camera = 1.25.
   - Nếu một ảnh có chiều cao camera khác, thêm `"cameraHeight": 1.40` vào riêng dòng của ảnh đó.
   - Có thể bỏ hẳn `tour.json`: web sẽ lấy mọi ảnh trong thư mục, xếp theo tên file, và đặt tên phòng theo tên file.
3. Mở `index.html`, bấm **?** ở góc dưới trái, chọn **🏠 Mở thư mục ảnh 360° (ZInD / tour của bạn)…**, rồi chọn thư mục `my_tour`.

## Tự lưu ảnh từ trình xem 360° (nếu quy định bài test cho phép)

1. Mở trang trong Chrome hoặc Edge, nhấn `F12`, chọn tab **Network**, gõ `jpg` vào ô lọc.
2. Nhấn `F5` để tải lại trang, rồi bấm qua từng phòng.
3. Bấm cột **Size** để xếp theo dung lượng. Ảnh 360° là file lớn nhất, xem trong tab Preview sẽ thấy ảnh dẹt tỉ lệ 2:1.
4. Chuột phải vào file, chọn **Open in new tab**, rồi **Save image as…** vào thư mục `panos/`.

Nếu chỉ thấy nhiều ảnh nhỏ hình vuông (dạng cubemap hoặc tile) mà không có ảnh 2:1, web hiện chưa đọc được dạng đó.

Không dán link có `emplannerToken` vào chỗ công khai: đó là mã đăng nhập vào tài khoản của bạn.
