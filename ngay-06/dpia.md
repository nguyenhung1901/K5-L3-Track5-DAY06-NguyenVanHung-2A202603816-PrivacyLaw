# DPIA · FaceCheck và SafeScore · Bài thực hành cá nhân

> Dữ liệu và tổ chức CaseCo là giả lập. Đây là đánh giá trước triển khai; các biện pháp trong cột `bien_phap` là **điều kiện đề xuất**, không phải kiểm soát đã triển khai. Chấm điểm sau biện pháp là mức kỳ vọng nếu được thực hiện và kiểm chứng, không phải điểm rủi ro hiện tại.

## 1 · Mô tả

- Tính năng: FaceCheck nhận diện tài xế lúc đầu ca để chống cho mượn tài khoản; SafeScore dùng GPS, tốc độ và gia tốc để tính điểm an toàn theo tuần, ảnh hưởng ưu tiên nhận chuyến và xét thưởng/kỷ luật. Đặc tả bản 0.9 nêu bối cảnh Q3/2026, chưa ghi ngày chính thức kích hoạt và số lượng người dùng.
- Bên kiểm soát dữ liệu: CaseCo (giả lập). Bên xử lý: FaceCheck Pte. Ltd. (API xác thực tại Singapore) và nhà cung cấp sao lưu đám mây tại Singapore (chưa định danh). Bên thứ ba: SDK phân tích (chưa định danh, chưa xác minh vai trò và nơi lưu).
- Số tài xế bị ảnh hưởng: chưa có số liệu. Phải yêu cầu Vận hành tài xế cung cấp số tài xế kích hoạt, số ca/ngày và số bản ghi dự kiến trước phê duyệt.

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `ngay-06/muc-dich.csv`, luồng ở `ngay-06/luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu nhạy cảm trong luồng: `anh_khuon_mat`, `vector_khuon_mat` (sinh trắc cho xác thực); `anh_cccd` (ảnh giấy tờ tùy thân); `toa_do_gps` (dữ liệu vị trí); `danh_sach_ung_dung` (theo danh mục của đề là dữ liệu theo dõi hành vi trên không gian mạng). Danh bạ là dữ liệu cá nhân của tài xế và nhiều người thứ ba, dù danh mục mẫu xếp loại cơ bản.
- Cần tách mục đích chống mượn tài khoản, đo an toàn, thay ưu tiên xếp chuyến, thưởng/kỷ luật và FaceCheck cải thiện mô hình. Riêng SDK đang thu danh bạ và danh sách ứng dụng nhưng **chưa xác định được mục đích hợp pháp**. Không suy diễn một lần đồng ý bao trùm tất cả.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca: cần chứng minh biện pháp này hiệu quả hơn các lựa chọn ít xâm phạm. Bắt đầu bằng xác thực tăng cường theo rủi ro (thiết bị lạ, hành vi bất thường, khi có tranh chấp), không mặc định bắt buộc sinh trắc mỗi ca. Cho phép kênh xác minh thay thế có con người hỗ trợ. Khi chưa chứng minh tính cần thiết, không áp dụng quét bắt buộc.
- `anh_cccd`: ảnh đã thu từ khi tuyển; không có bằng chứng phải gửi lại bản đầy đủ tới FaceCheck cho mọi lượt xác minh. Đề xuất xác minh hồ sơ một lần tại CaseCo, so khớp tối thiểu trong các ca tiếp theo; tránh đẩy CCCD ra nước ngoài.
- GPS mỗi giây kể cả khi không có khách và gia tốc 50Hz: vượt quá mục tiêu điểm an toàn nếu không có kiểm chứng định lượng. Chỉ thu khi thực hiện chuyến, xác định tần suất tối thiểu qua thử nghiệm, ưu tiên tính sự kiện trên điện thoại, hạn chế gửi quỹ đạo thô.
- Trường thu thừa theo máy: `danh_ba_dien_thoai`, `danh_sach_ung_dung`. Phải tắt tính năng SDK thu hai trường này, kiểm thử gói mạng và xóa bản đã thu; không ghi chúng là trường cần cho mục đích chỉ để làm sạch cảnh báo.
- Điều khoản dùng ảnh cải thiện mô hình: **từ chối trong cấu hình hiện tại**. Yêu cầu sửa DPA cấm tái sử dụng ảnh/vector cho huấn luyện, kể cả dữ liệu được vendor tuyên bố là ẩn danh, cho đến khi chứng minh mức độ ẩn danh và có căn cứ hợp pháp riêng. Ẩn danh hóa không thể chỉ là bỏ tên.

## 4 · Chuyển ra nước ngoài

- Hai chặng đã xác nhận trong tài liệu: `app_tai_xe → facecheck_sg` (ảnh mặt và CCCD, Singapore); `kho_tai_xe → sao_luu_singapore` (bản sao dữ liệu, Singapore). Chặng thứ ba `app_tai_xe → sdk_phan_tich_chua_ro` **chỉ là đánh dấu thận trọng**: chưa biết SDK có truyền ra ngoài Việt Nam hay không, phải thu thập log lưu lượng, hợp đồng và bản đồ nơi lưu để kết luận.
- Luật 91/2025/QH15 Điều 20: trường hợp thuộc diện phải lập hồ sơ đánh giá tác động chuyển dữ liệu xuyên biên giới thì gửi một bản chính cho cơ quan chuyên trách bảo vệ dữ liệu cá nhân trong 60 ngày từ lần đầu chuyển; đối chiếu ngoại lệ khoản 6 với tư cách pháp lý của người được xử lý và loại dịch vụ cloud. Với DPIA xử lý, đối chiếu Điều 21 và Nghị định 356/2025/NĐ-CP Điều 18–19, mẫu hồ sơ tương ứng; lưu hợp đồng xử lý, trách nhiệm và kiểm soát nhà thầu phụ. Hạn 60 ngày không phải giấy phép cho triển khai khi chưa đáp ứng các điều kiện hợp pháp khác.
- Người chịu trách nhiệm hoàn thiện hồ sơ và gửi cơ quan chuyên trách: Giám đốc Tuân thủ dữ liệu; nhân sự bảo vệ dữ liệu kiểm tra tính đầy đủ, phòng Pháp chế xác minh ngoại lệ nếu có.

## 5 · Quyền của tài xế

- Trước khi bật tính năng: thông báo rõ các loại dữ liệu sinh trắc/vị trí, mục đích tách biệt, đối tác và quốc gia nhận dữ liệu, thời hạn lưu, tác động thu nhập/khóa tài khoản, quyền khiếu nại, quyền lựa chọn kênh xác thực thay thế, cách rút lại và giới hạn quyền khi có căn cứ luật định. Không dùng ô đồng ý bị ép để hợp pháp hóa xử lý.
- Khiếu nại khóa nhầm/điểm sai: tiếp nhận trong app hoặc bộ phận Hỗ trợ tài xế; Trưởng bộ phận An toàn vận hành kiểm tra log/sensor, Giám đốc Điều phối vận hành duyệt thay đổi mức ưu tiên, Giám đốc Vận hành tài xế phê chuẩn mở khóa/khôi phục quyền lợi. Không để một mô hình tự quyết quyết định có hậu quả nghiêm trọng mà không được xem lại.
- Thời hạn lưu đề xuất (chưa phải chính sách đã ban hành): ảnh đầu vào ở FaceCheck xóa ngay sau nhận kết quả; ảnh mặt ở CaseCo tối đa 24 giờ để xử lý tranh chấp ngắn hạn có chứng cứ; vector chỉ giữ nếu chứng minh cần và bảo vệ đủ, nếu không xóa sau lần đối chiếu; GPS thô chỉ trong thời gian cần xử lý khiếu nại có giới hạn cụ thể sau kiểm thử (đề nghị không quá 30 ngày), điểm tổng hợp theo lịch xử lý thưởng/kỷ luật được duyệt. Tất cả bản sao và sao lưu phải có TTL/chu kỳ hủy và biên bản xóa. Những thời hạn đề xuất này phải được owner/Pháp chế duyệt trước vận hành.
- Rút đồng ý hoặc phản đối: nhận trong app, tổng đài và email DPO, xác minh danh tính; phản hồi trong **2 ngày làm việc**. Theo Nghị định 356/2025/NĐ-CP Điều 5, xử lý rút đồng ý/phản đối trong **15 ngày**, hoặc **20 ngày** nếu cần bên xử lý/bên thứ ba cùng làm; yêu cầu xem/sửa/cung cấp **10 hoặc 15 ngày**, yêu cầu xóa **20 hoặc 30 ngày**. Thông báo FaceCheck và nhà sao lưu, theo dõi việc dừng sử dụng và xóa các bản sao; đánh giá ngoại lệ pháp lý riêng, không được từ chối máy móc.
- Khi lộ ảnh, vector hoặc GPS: CaseCo thông báo tài xế bị ảnh hưởng không quá **72 giờ** kể từ phát hiện đối với vi phạm dữ liệu sinh trắc/vị trí theo Nghị định 356 Điều 29; thông báo/báo cáo cơ quan chuyên trách theo Điều 28 (Mẫu số 08 khi thuộc trường hợp phải thông báo); lưu hồ sơ sự cố ít nhất **5 năm sau khi khắc phục**. Bên xử lý phải thông báo CaseCo ngay theo hợp đồng và cung cấp chứng cứ điều tra, không tự ý giấu sự cố.

## 6 · Kết luận

**Kết luận:** DUNG

- Đối với phiên bản 0.9 **dừng triển khai vận hành bắt buộc** cho tới khi: (1) xác định được căn cứ pháp lý và sự cần thiết cho xử lý sinh trắc; (2) loại bỏ quyền SDK truy cập danh bạ và danh sách ứng dụng; (3) cấm FaceCheck dùng ảnh để huấn luyện mô hình; (4) sửa cơ chế tự động khóa/hạ ưu tiên, có đánh giá và kháng nghị bởi con người; (5) giảm tần suất thu dữ liệu và ngừng thu ngoài chuyến; (6) thiết lập TTL cho ảnh, GPS và backup; (7) xác minh đầy đủ chặng chuyển dữ liệu, hồ sơ và hợp đồng; (8) đánh giá lại DPIA sau khi có bằng chứng kiểm thử.
- Rủi ro hiện tại vẫn có điểm 9 trong nhiều nhóm. Điểm rủi ro **sau** biện pháp trong `rui-ro.csv` chỉ là mục tiêu giả định khi biện pháp đã được triển khai và xác minh; điểm còn lại cao nhất dự kiến là **6/9**, chưa đủ để chấp nhận vô điều kiện. Nếu biện pháp chưa hoàn thành thì vẫn áp dụng điểm trước xử lý.
- Người ký theo vai trò (chưa giả mạo chữ ký cá nhân): Giám đốc Vận hành tài xế (owner); Giám đốc Tuân thủ dữ liệu (đồng rà soát); nhân sự bảo vệ dữ liệu cá nhân của CaseCo (kiểm tra). Ngày đánh giá bản nháp: 07/12/2026.

**Câu hỏi cho Pháp chế:** Hợp đồng với tài xế có đủ căn cứ để xử lý sinh trắc bắt buộc mỗi ca theo Điều 19 khoản 1 điểm d không, trong khi có phương án xác minh ít xâm phạm? FaceCheck có phải bên xử lý thuần túy nếu được tự dùng ảnh để cải thiện mô hình? Backup tại Singapore cho tài xế thuộc ngoại lệ Điều 20 khoản 6 điểm b trong trường hợp tài xế là đối tác, không phải người lao động không?
