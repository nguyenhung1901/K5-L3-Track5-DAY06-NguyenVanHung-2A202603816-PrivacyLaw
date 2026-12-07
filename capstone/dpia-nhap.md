# Capstone · Bản nháp DPIA · Bài thực hành cá nhân

> Tính năng chọn để đánh giá là **gợi ý điểm đến**. Repo Ngày 6 có hệ thống `tap_huan_luyen_goi_y` và luồng nạp dữ liệu cho tập huấn luyện. Đây là bản đánh giá theo dữ liệu hiện có, không khẳng định một mô hình gợi ý đã được đưa vào vận hành.

## 1 · Mô tả

- **Tính năng:** gợi ý điểm đến cho khách dựa trên lịch sử chuyến đi và thông tin vị trí. Mục đích cá nhân hóa là phương án cần đánh giá, không phải chức năng đã được xác nhận triển khai trong đặc tả Ngày 6.
- **Bên kiểm soát:** CaseCo. Hệ thống hiện được mô tả thuộc CaseCo. Tài liệu chưa ghi bên xử lý độc lập cho tập huấn luyện này, vì vậy không tự gán một nhà cung cấp bên ngoài.
- **Dữ liệu được xác nhận:** `app_dat_xe` chứa lịch sử chuyến và vị trí. `kho_phan_tich` lưu mã khách, lịch sử chuyến và vị trí. `tap_huan_luyen_goi_y` nhận ảnh chụp dữ liệu từ kho phân tích theo quý. Số khách hàng, mô hình, thuật toán và thời hạn lưu chưa được cung cấp.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `app_dat_xe` | `kho_phan_tich` | `lich_su_chuyen`, `vi_tri` | Việt Nam | CASECO |
| `kho_phan_tich` | `tap_huan_luyen_goi_y` | `khach_id`, `lich_su_chuyen`, `vi_tri` | Việt Nam | CASECO |

Hai chặng trên xuất hiện trong `du-lieu/lineage.csv`. Tên trường được đối chiếu với `du-lieu/he-thong.csv`. Chưa có dữ liệu chứng minh đầu ra của mô hình được gửi về ứng dụng, nơi chạy suy luận hay bên thứ ba có quyền truy cập. Những luồng đó phải được bổ sung vào DPIA nếu CaseCo quyết định xây dựng chức năng gợi ý trên ứng dụng.

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Thực hiện chuyến xe đang đặt | Luật 91/2025/QH15, Điều 19 khoản 1 điểm d. Xử lý dữ liệu cần thiết để thực hiện thỏa thuận đặt xe. | Điểm đón và điểm đến của chuyến hiện tại |
| Huấn luyện mô hình gợi ý điểm đến theo lịch sử từng khách | Chưa chứng minh được căn cứ hợp pháp cho mục đích riêng. Nếu dựa vào sự đồng ý, phải có đồng ý hợp lệ theo Điều 9 và cơ chế rút lại theo Điều 10. | Lịch sử chuyến và vị trí ở mức chi tiết đã được chứng minh là cần thiết |
| Hiển thị gợi ý cá nhân hóa trên ứng dụng | Mục đích dự kiến, chưa có mô tả triển khai. Cần xác định căn cứ riêng theo Điều 9 hoặc Điều 19 trước khi kích hoạt. | Thông tin tối thiểu cho lần gợi ý, không tự mặc định cần lưu hồ sơ di chuyển dài hạn |

Thỏa thuận đặt xe không tự tạo căn cứ cho việc lưu lịch sử nhằm huấn luyện mô hình lâu dài. Repo Ngày 6 cũng chưa cung cấp bằng chứng khách đã đồng ý riêng cho huấn luyện.

## 4 · Cần thiết

- **Trường không cần thiết cho gợi ý:** họ tên, số điện thoại, email, hóa đơn kế toán và ghi âm tổng đài. Những dữ liệu này không có lý do xuất hiện trong tập huấn luyện theo mục tiêu đã mô tả.
- **Cách ít xâm phạm hơn:** trước hết thử gợi ý các điểm đến phổ biến ở mức vùng và thời điểm, dựa trên dữ liệu đã tổng hợp. Nếu bắt buộc cá nhân hóa, cần giảm độ chính xác vị trí, giới hạn thời gian lịch sử và tách mã định danh khỏi dữ liệu đặc trưng. Băm `khach_id` không làm dữ liệu tự động trở thành ẩn danh. Bài thử k-ẩn danh Ngày 6 đạt k = 3 nhưng l = 1, cho thấy vẫn có thể suy ra địa điểm nhạy cảm từ một nhóm nhỏ.
- **Yêu cầu phản đối Y05:** khách K144 đã phản đối dùng dữ liệu để huấn luyện và đến ngày 07/12/2026 yêu cầu chưa hoàn tất. CaseCo phải rà đường dữ liệu vào các bản chụp và ngừng sử dụng dữ liệu thuộc phạm vi phản đối khi yêu cầu hợp lệ. Nếu dữ liệu đã đi vào mô hình, cần đánh giá khả năng mô hình ghi nhớ và chọn cách loại bỏ ảnh hưởng có kiểm chứng. Không thể coi xóa bản ghi trong CSV là đã xóa khỏi trọng số mô hình.

**Quyền truy cập Ngày 5:** Dữ liệu lịch sử chuyến thuộc lớp `MAT`, còn tọa độ vị trí thuộc `HAN_CHE`. Nhà khoa học dữ liệu chỉ có quyền `TOKEN` với lớp `MAT` khi có ticket và đúng mục đích đã duyệt. Lớp `HAN_CHE` bị từ chối. Ma trận chưa cho phép huấn luyện gợi ý điểm đến, vì vậy cần bổ sung phê duyệt trước khi sử dụng.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---:|
| Huấn luyện bằng lịch sử chuyến cho mục đích chưa có căn cứ | 3 | 3 | Dừng mục đích huấn luyện đến khi có căn cứ riêng. Tách lựa chọn tham gia và ghi bằng chứng đồng ý hoặc phản đối. | Trưởng khối Vận hành | 3 |
| Có thể tái nhận dạng hành trình dù đã thay mã khách | 3 | 3 | Giảm độ chính xác vị trí và giới hạn lịch sử. Kiểm thử khả năng liên kết với các nguồn dữ liệu khác. | Trưởng khối Vận hành | 6 |
| Gợi ý làm lộ địa điểm nhạy cảm qua log hoặc kết quả hiển thị | 3 | 3 | Giảm nội dung log, hạn chế quyền xem và kiểm thử khả năng truy xuất lại hành trình. | Trưởng khối Vận hành | 6 |
| Không xử lý hết phản đối Y05 trong bản chụp và mô hình | 3 | 3 | Theo lineage để dừng nạp và xóa bản sao đúng phạm vi. Đánh giá nhu cầu huấn luyện lại hoặc loại bỏ ảnh hưởng trong mô hình. | Trưởng khối Vận hành | 6 |
| Gợi ý hiển thị sai người khi có người dùng chung thiết bị | 2 | 2 | Chỉ hiển thị trong phiên đăng nhập hợp lệ. Cung cấp lựa chọn tắt gợi ý và xóa lịch sử đề xuất. | Trưởng khối Vận hành | 2 |

Điểm sau xử lý là ước tính theo tình huống nếu biện pháp được triển khai và có bằng chứng, không phải số đo từ hệ thống thật. Owner nghiệp vụ đã được đối chiếu với RACI và bảng phân loại, nhưng quyền truy cập cho mục đích mới vẫn chưa được phê duyệt.

## 6 · Kết luận

- **Kết luận: DUNG** việc huấn luyện và cung cấp gợi ý cá nhân hóa dựa trên lịch sử từng khách trong phương án hiện tại. Hồ sơ chưa có căn cứ hợp pháp cho mục đích mới và chưa chứng minh xử lý xong phản đối Y05 trên toàn bộ bản sao. Có thể đánh giá lại sau khi bổ sung catalog, cách xin đồng ý hoặc căn cứ hợp lệ khác, quy trình xử lý quyền chủ thể và kiểm thử tái nhận dạng.
- **Soát chéo:** `Trưởng khối Vận hành` là Data Owner của `chuyen_di.lich_su_chuyen` theo bảng phân loại Ngày 5 và là người quyết định sử dụng dữ liệu chuyến đi nội bộ theo RACI Ngày 2. Tuy vậy, chưa có bản catalog chi tiết để xác nhận owner riêng cho tính năng gợi ý. Nếu chia sẻ dữ liệu ra bên ngoài, việc phê duyệt thuộc Chủ tịch hội đồng dữ liệu. DPO rà soát căn cứ và quyền chủ thể.
- **Người ký dự kiến:** Trưởng khối Vận hành, sau khi rà soát và phê duyệt mục đích mới. DPO thẩm định. Đây là bản nháp ngày 07/12/2026, chưa có chữ ký phê duyệt.
