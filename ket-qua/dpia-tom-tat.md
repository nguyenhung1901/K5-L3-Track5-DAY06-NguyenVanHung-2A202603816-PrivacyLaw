# Tóm tắt DPIA (máy sinh)

```mermaid
flowchart LR
    n0["tai_xe"] -->|"tai_xe_id, anh_khuon_mat, thoi_diem_quet ⚠"| n1["app_tai_xe"]
    n2["kho_ho_so_tai_xe"] -->|"anh_cccd ⚠"| n1["app_tai_xe"]
    n1["app_tai_xe"] ==>|"anh_khuon_mat, anh_cccd ⚠"| n3["facecheck_sg"]
    n3["facecheck_sg"] -->|"vector_khuon_mat, ket_qua_khop ⚠"| n4["kho_tai_xe"]
    n1["app_tai_xe"] -->|"anh_khuon_mat, thoi_diem_quet, tai_xe_id ⚠"| n4["kho_tai_xe"]
    n4["kho_tai_xe"] -->|"tai_xe_id, ket_qua_khop"| n5["dich_vu_khoa_tai_khoan"]
    n1["app_tai_xe"] -->|"tai_xe_id, toa_do_gps, toc_do, gia_toc ⚠"| n4["kho_tai_xe"]
    n4["kho_tai_xe"] -->|"tai_xe_id, toa_do_gps, toc_do, gia_toc ⚠"| n6["mo_hinh_safescore"]
    n6["mo_hinh_safescore"] -->|"tai_xe_id, diem_an_toan"| n4["kho_tai_xe"]
    n4["kho_tai_xe"] -->|"tai_xe_id, diem_an_toan, muc_uu_tien"| n7["he_thong_xep_chuyen"]
    n4["kho_tai_xe"] -->|"tai_xe_id, diem_an_toan"| n8["bo_phan_thuong_ky_luat"]
    n4["kho_tai_xe"] ==>|"anh_khuon_mat, vector_khuon_mat, ket_qua_khop, thoi_diem_que ⚠"| n9["sao_luu_singapore"]
    n1["app_tai_xe"] ==>|"danh_ba_dien_thoai, danh_sach_ung_dung ⚠"| n10["sdk_phan_tich_chua_ro"]
```

Mũi tên đậm: ra nước ngoài · ⚠: có dữ liệu nhạy cảm

- Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
- Ra nước ngoài: app_tai_xe → facecheck_sg (2 trường, nhạy cảm: anh_khuon_mat, anh_cccd)
- Ra nước ngoài: kho_tai_xe → sao_luu_singapore (9 trường, nhạy cảm: anh_khuon_mat, vector_khuon_mat, toa_do_gps)
- Ra nước ngoài: app_tai_xe → sdk_phan_tich_chua_ro (2 trường, nhạy cảm: danh_sach_ung_dung)
-   → cần hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20)
- Thu thập nhưng không mục đích nào cần (tối thiểu hóa): danh_ba_dien_thoai, danh_sach_ung_dung
