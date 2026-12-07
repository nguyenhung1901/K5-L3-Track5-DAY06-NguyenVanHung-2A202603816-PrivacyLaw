# Lab 6 · Ghi kết quả · Bài thực hành cá nhân

> Dữ liệu CaseCo giả lập. Kết quả tính tại ngày **07/12/2026** với `python scripts/kiem_yeu_cau.py --ngay 2026-12-07`; nếu chạy ngày khác, trạng thái yêu cầu chưa hoàn tất có thể đổi. Cơ sở pháp lý và điểm rủi ro là nhận định cần hội đồng/giảng viên đánh giá, không phải kết luận chính thức.

## Chu trình 1 · Cơ sở pháp lý

- Việc cần cân nhắc nhiều nhất: **H7**. Số chuyến đã gộp theo quận có thể dùng điều phối nếu thực sự không còn xác định được cá nhân, nhưng dữ liệu gốc phải được xử lý hợp pháp trước khi tổng hợp. Cần kiểm tra mức gộp có tái nhận dạng được khi liên kết với tập khác không.
- Cùng dữ liệu liên quan lịch sử và vị trí chuyến xe nhưng mục đích khác nên kết luận khác: **H1** dùng vị trí để thực hiện thỏa thuận ghép xe, tính cước (`DUOC` có điều kiện); **H5** bán lịch sử chuyến cho bảo hiểm (`KHONG`, không có ngoại lệ mua bán được nêu). Thỏa thuận đặt xe không tự cho phép dùng dữ liệu để bán hoặc tiếp thị.
- Màn hình đồng ý duy nhất hợp lệ là **B**. Màn hình **C** thiếu tự nguyện vì từ chối FaceCheck làm tài xế không nhận được chuyến; việc rút đồng ý qua Cài đặt cũng chưa chứng minh dễ tương đương lúc cho.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in khi chạy 07/12/2026 | Nhận định cá nhân |
|---|---|---|---|
| Y02 (xóa) | 05/12/2026 (30 ngày) | `phản hồi trễ 3 ngày` | Đồng ý: đã hoàn thành xóa ngày 04/12 trước hạn nhưng phản hồi ngày 12/11, trễ hạn 09/11; phải lưu bằng chứng xóa các bản sao và lý do giữ chứng từ. |
| Y05 (phản đối dùng để huấn luyện) | 12/12/2026 (15 ngày) | `phản hồi trễ 1 ngày; CHƯA XONG · còn 5 ngày` | Đồng ý với cách tính trên bản đồ hiện tại; phải chặn lấy dữ liệu K144 vào tập huấn luyện, kiểm tra ảnh hưởng với mô hình đã đào tạo và ghi nhận xử lý. |
| Y06 (rút đồng ý tiếp thị) | 23/12/2026 (20 ngày) | `CHƯA PHẢN HỒI; CHƯA XONG · còn 16 ngày` | Chưa quá hạn phản hồi tính hết 07/12 nhưng cần trả lời ngay; đồng bộ trạng thái dừng tiếp thị tới SMS và quảng cáo. |
| Y08 (xóa) | 30/12/2026 (30 ngày) | `CHƯA XONG · còn 23 ngày` | Chưa quá hạn thực hiện; phải truy các bản sao và loại trừ đúng dữ liệu kế toán bắt buộc lưu. |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có là **`file_excel_doi_tac`**: nhân viên xuất Excel từ kho phân tích để gửi đối tác bảo hiểm tháng 9/2026. Đã thêm một dòng trong `ban-do-muc-dich.csv` với mục đích `KHAC`, cơ sở `KHONG_CO`; cần dừng chia sẻ và xử lý xóa ngoài hệ thống.
- Với yêu cầu **Y02**, theo bản đồ có **9 nơi cần xử lý**: `app_dat_xe`, `crm_cskh`, `cong_cu_sms`, `kho_phan_tich`, `danh_sach_quang_cao`, `ghi_am_tong_dai`, `tap_huan_luyen_goi_y`, `sao_luu`, `file_excel_doi_tac`. Có **1 nơi giữ vì luật**: `he_thong_ke_toan` chỉ đối với chứng từ bắt buộc lưu theo Luật Kế toán 88/2015/QH13 Điều 41 khoản 5; Nghị định 174/2016/NĐ-CP Điều 12–13. Không tiếp tục dùng dữ liệu đã giữ cho quảng cáo hay huấn luyện.

## Chu trình 3 · k-ẩn danh

- Quy tắc bảng 12 dòng: tuổi gom khoảng 10 năm (`20–29`, `30–39`); quận và giới tính giữ nguyên. Máy in: **4 nhóm, k = 3, l = 1**, bỏ **0/12 dòng (0%)**; đạt mục tiêu k ≥ 3, l ≥ 1 theo JSON.
- Nhóm vẫn lộ là **`30–39 · Quận 3 · Nữ`**: cả 3 bản ghi có cùng điểm đến `Bệnh viện Ung bướu`. Nếu biết một người thuộc nhóm đó, vẫn có thể suy ra điểm đến. 3-ẩn danh không đồng nghĩa chống lộ thuộc tính; cần l-đa dạng hoặc giảm chi tiết nếu công bố thực tế.
- Mở rộng 300 dòng: chưa thực hiện vì không phải yêu cầu bắt buộc của bộ bài cơ sở; không tự điền số liệu không đo được.

## Lab 6 · DPIA

- Công cụ ghi **3 chặng được phân loại `NUOC_NGOAI`**: **2 chặng xác nhận** (FaceCheck API Singapore, backup Singapore) và **1 chặng SDK chưa xác minh**, tạm đánh dấu nước ngoài để rà soát. Có **2 trường thu thừa**: `danh_ba_dien_thoai`, `danh_sach_ung_dung`.
- Điểm rủi ro còn lại cao nhất **6/9** theo mức giả định *sau khi* thực hiện các biện pháp trong bảng; rủi ro hiện tại có điểm đến **9/9**. Kết luận `DUNG`: chưa được triển khai phiên bản 0.9 như hiện tại.
- Câu hỏi cần gửi Pháp chế: khi việc từ chối FaceCheck khiến tài xế mất khả năng nhận chuyến, thỏa thuận tài xế có thể là căn cứ xử lý sinh trắc bắt buộc hay phải cung cấp hình thức xác thực thay thế? Trách nhiệm FaceCheck thay đổi thế nào nếu sử dụng dữ liệu của tài xế để cải thiện mô hình của riêng họ?

**Nguồn hỗ trợ kết luận pháp lý:** ChatGPT hỗ trợ rà các điều kiện đồng ý A–D, thời hạn của Y02, Y05, Y06, Y08 và các căn cứ trong DPIA. Người làm bài đối chiếu lại với các tình huống trong `du-lieu/`, văn bản pháp luật được nêu và kết quả từ các script. Những căn cứ chưa chắc chắn được ghi thành câu hỏi cho Pháp chế.

**Nguồn hỗ trợ đánh giá rủi ro:** ChatGPT đối chiếu với đặc tả FaceCheck, SafeScore và SDK. Điểm sau xử lý chỉ là giả định khi biện pháp được triển khai và kiểm chứng, không phản ánh rủi ro đã giảm trong thực tế.

**Kết luận:** Ba chu trình đã có bảng đối chiếu và kết quả công cụ; DPIA yêu cầu dừng cấu hình hiện tại đến khi chứng minh cơ sở pháp lý và triển khai biện pháp. Các dòng cảnh báo `KHONG_CO` trong DPIA là chủ ý, phản ánh mục đích chưa được hợp pháp hóa, không nên đổi mã chỉ để máy in ít cảnh báo hơn.
