Mình đã đọc từng dòng hai file tuần 48 (trích lúc 2026-11-30 06:00): **chuyen_di_tuan48.csv** (363 dòng dữ liệu, 360 mã chuyến khác nhau) và **thanh_toan_tuan48.csv** (322 dòng). Kết quả: **13 loại lỗi chắc chắn (74 lượt dòng lỗi, một số dòng dính nhiều lỗi) và 2 loại nghi vấn**. Nặng nhất là nhóm **giá cước**: 15 chuyến có giá âm, trống, lệch với thanh toán hoặc ghi theo nghìn đồng. Nhóm này làm sai doanh thu tuần và đối soát thanh toán. Mình chỉ ghi lỗi, không sửa hay ghi đè file nào.

Cách đếm: "dòng" là số thứ tự dòng dữ liệu, không tính dòng tiêu đề. Mình đối chiếu so_tien với gia_cuoc_vnd bằng cách đọc, không chạy công cụ đếm, nên nếu cần con số chốt thì nên chạy lại bằng script.

## 1. Tóm tắt theo chiều

| Chiều | Số loại lỗi | Số dòng lỗi | Số dòng nghi vấn |
|---|---|---|---|
| Chính xác | 0 (có 1 loại nghi vấn) | 0 | 4 |
| Đầy đủ | 2 | 10 | 6 |
| Nhất quán | 2 | 9 | 0 |
| Kịp thời | 1 | 18 | 0 |
| Duy nhất | 2 | 8 | 0 |
| Hợp lệ | 6 | 29 | 0 |
| **Tổng** | **13** | **74** | **10** |

Các dòng nghi vấn của Đầy đủ (6) và Chính xác (4) là các chuyến khác nhau. Một số dòng bị đếm ở nhiều loại lỗi, ví dụ chuyến giá âm vừa vi phạm Hợp lệ vừa vi phạm Nhất quán.

## 2. Bảng loại lỗi

| # | Loại lỗi | Bảng | Chiều | Cột | Điều kiện vi phạm | Số dòng | Ví dụ dòng |
|---|---|---|---|---|---|---|---|
| 1 | Giá cước trống ở chuyến hoàn thành | chuyến đi | Đầy đủ | gia_cuoc_vnd | trang_thai = hoan_thanh mà giá trống | 6 | 78 (CX48078) |
| 2 | Thiếu tài xế ở chuyến hoàn thành | chuyến đi | Đầy đủ | tai_xe_id | trang_thai = hoan_thanh mà tai_xe_id trống | 4 | 98 (CX48098) |
| 3 | So tiền lệch giá cước hơn 1.000 đồng (gồm 2 dòng giá âm so với số tiền dương) | chuyến đi và thanh toán | Nhất quán | so_tien, gia_cuoc_vnd | \|so_tien − gia_cuoc_vnd\| > 1.000 (đơn vị VND) | 5 | 38 (CX48038) |
| 4 | Kết thúc trước lúc đặt | chuyến đi | Nhất quán | ket_thuc_luc | ket_thuc_luc < dat_luc | 4 | 39 (CX48039) |
| 5 | Ghi nhận trễ hơn 2 giờ | chuyến đi | Kịp thời | ghi_nhan_luc | ghi_nhan_luc − ket_thuc_luc > 2 giờ | 18 | 106 (CX48106) |
| 6 | Mã chuyến lặp | chuyến đi | Duy nhất | chuyen_id | một chuyen_id xuất hiện nhiều lần (tính dòng thừa) | 3 | 182 (CX48142) |
| 7 | Một tài xế mang hai mã (hậu tố -B) | chuyến đi | Duy nhất | tai_xe_id | tai_xe_id có hậu tố, trong khi mã gốc cùng tồn tại | 5 | 12 (CX48012) |
| 8 | Trạng thái ngoài miền giá trị | chuyến đi | Hợp lệ | trang_thai | khác hoan_thanh và huy ("hoan thanh") | 3 | 2 (CX48002) |
| 9 | Kênh ngoài miền giá trị | chuyến đi | Hợp lệ | kenh | khác ung_dung, doi_tac, doanh_nghiep ("Doi tac", "app") | 5 | 136 (CX48136) |
| 10 | Giá cước âm | chuyến đi | Hợp lệ | gia_cuoc_vnd | gia_cuoc_vnd < 0 | 2 | 104 (CX48104) |
| 11 | Đơn vị tiền sai | thanh toán | Hợp lệ | don_vi | don_vi khác VND ("nghin_VND") | 15 | 10 (TT480010) |
| 12 | Thời điểm kết thúc sau lúc trích | chuyến đi | Hợp lệ | ket_thuc_luc | sau 2026-11-30 06:00 (ngày 2026-12-29) | 2 | 324 (CX48322) |
| 13 | Thời điểm thanh toán sau lúc trích | thanh toán | Hợp lệ | thoi_diem | sau 2026-11-30 06:00 (ngày 2026-12-29) | 2 | 286 (TT480286) |
| N1 | Nghi vấn: giá cước từ 1 đến 4.999 ở chuyến hoàn thành | chuyến đi | Chính xác | gia_cuoc_vnd | giá 1 đến 4.999 | 4 | 150 (CX48150) |
| N2 | Nghi vấn: chuyến hoàn thành không có thanh toán, giá trống nên chưa biết có > 0 không | chuyến đi và thanh toán | Đầy đủ | chuyen_id | không có dòng thanh toán thanh_cong | 6 | 78 (CX48078) |

## 3. Bảng chi tiết

Dòng thanh toán lấy theo mã thanh toán, ví dụ TT480010 là dòng 10 của file thanh toán.

| Dòng | Chiều | Mức | Cột | Bằng chứng |
|---|---|---|---|---|
| 78 (CX48078) | Đầy đủ | Lỗi | gia_cuoc_vnd | trống, trạng thái hoan_thanh, không có thanh toán |
| 125 (CX48125) | Đầy đủ | Lỗi | gia_cuoc_vnd | trống, trạng thái hoan_thanh, không có thanh toán |
| 184 (CX48183) | Đầy đủ | Lỗi | gia_cuoc_vnd | trống, trạng thái hoan_thanh, không có thanh toán |
| 207 (CX48206) | Đầy đủ | Lỗi | gia_cuoc_vnd | trống, trạng thái hoan_thanh, không có thanh toán |
| 229 (CX48227) | Đầy đủ | Lỗi | gia_cuoc_vnd | trống, trạng thái hoan_thanh, không có thanh toán |
| 290 (CX48288) | Đầy đủ | Lỗi | gia_cuoc_vnd | trống, trạng thái hoan_thanh, không có thanh toán |
| 78, 125, 184, 207, 229, 290 | Đầy đủ | Nghi vấn | chuyen_id | 6 chuyến trên không có thanh toán; vì giá trống nên chưa kết luận được là thiếu thanh toán |
| 98 (CX48098) | Đầy đủ | Lỗi | tai_xe_id | trống |
| 109 (CX48109) | Đầy đủ | Lỗi | tai_xe_id | trống |
| 119 (CX48119) | Đầy đủ | Lỗi | tai_xe_id | trống |
| 321 (CX48319) | Đầy đủ | Lỗi | tai_xe_id | trống |
| 38 (CX48038) | Nhất quán | Lỗi | gia_cuoc_vnd, so_tien | chuyến 84000, thanh toán 103000 (lệch 19.000) |
| 96 (CX48096) | Nhất quán | Lỗi | gia_cuoc_vnd, so_tien | chuyến 115000, thanh toán 98000 (lệch 17.000) |
| 314 (CX48312) | Nhất quán | Lỗi | gia_cuoc_vnd, so_tien | chuyến 142000, thanh toán 132000 (lệch 10.000) |
| 104 (CX48104) | Nhất quán | Lỗi | gia_cuoc_vnd, so_tien | chuyến -103000, thanh toán 103000 (trái dấu) |
| 243 (CX48241) | Nhất quán | Lỗi | gia_cuoc_vnd, so_tien | chuyến -145000, thanh toán 145000 (trái dấu) |
| 39 (CX48039) | Nhất quán | Lỗi | ket_thuc_luc | đặt 20:59, kết thúc 20:47 cùng ngày 2026-11-23 |
| 129 (CX48129) | Nhất quán | Lỗi | ket_thuc_luc | đặt 10:14, kết thúc 09:45 ngày 2026-11-25 |
| 287 (CX48285) | Nhất quán | Lỗi | ket_thuc_luc | đặt 09:57, kết thúc 09:19 ngày 2026-11-28 |
| 336 (CX48333) | Nhất quán | Lỗi | ket_thuc_luc | đặt 22:24, kết thúc 22:02 ngày 2026-11-29 |
| 106 (CX48106) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 18:43, ghi nhận 11-27 08:43 |
| 107 (CX48107) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 21:55, ghi nhận 11-27 17:55 |
| 108 (CX48108) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 23:20, ghi nhận 11-27 04:20 |
| 110 (CX48110) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 08:02, ghi nhận 11-26 23:02 |
| 114 (CX48114) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 17:15, ghi nhận 11-27 08:15 |
| 115 (CX48115) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 06:54, ghi nhận 11-27 06:54 |
| 116 (CX48116) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 16:28, ghi nhận 11-27 09:28 |
| 120 (CX48120) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 15:35, ghi nhận 11-26 20:35 |
| 127 (CX48127) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 12:36, ghi nhận 11-26 18:36 |
| 130 (CX48130) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 16:40, ghi nhận 11-27 13:40 |
| 132 (CX48132) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 08:13, ghi nhận 11-27 04:13 |
| 133 (CX48133) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 20:52, ghi nhận 11-27 12:52 |
| 140 (CX48140) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 16:19, ghi nhận 11-27 15:19 |
| 146 (CX48146) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 21:11, ghi nhận 11-27 14:11 |
| 149 (CX48149) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 18:47, ghi nhận 11-26 23:47 |
| 152 (CX48152) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 11:00, ghi nhận 11-26 13:00 |
| 153 (CX48153) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 23:09, ghi nhận 11-27 01:09 |
| 154 (CX48154) | Kịp thời | Lỗi | ghi_nhan_luc | kết thúc 11-25 13:47, ghi nhận 11-27 02:47 |
| 182 (CX48142, lần 2) | Duy nhất | Lỗi | chuyen_id | trùng dòng 142, các cột giống hệt |
| 222 (CX48181, lần 2) | Duy nhất | Lỗi | chuyen_id | trùng dòng 181, các cột giống hệt |
| 332 (CX48296, lần 2) | Duy nhất | Lỗi | chuyen_id | trùng dòng 298, các cột giống hệt |
| 12 (CX48012), 31 (CX48031) | Duy nhất | Lỗi | tai_xe_id | TX0041-B, trong khi TX0041 cũng có (dòng 169 CX48169) |
| 72 (CX48072), 94 (CX48094), 197 (CX48196) | Duy nhất | Lỗi | tai_xe_id | TX0023-B, trong khi TX0023 cũng có (CX48207, CX48218, CX48232, CX48251) |
| 2 (CX48002) | Hợp lệ | Lỗi | trang_thai | "hoan thanh" (dấu cách thay dấu gạch dưới) |
| 139 (CX48139) | Hợp lệ | Lỗi | trang_thai | "hoan thanh" |
| 261 (CX48259) | Hợp lệ | Lỗi | trang_thai | "hoan thanh" |
| 136 (CX48136) | Hợp lệ | Lỗi | kenh | "Doi tac" |
| 248 (CX48246) | Hợp lệ | Lỗi | kenh | "Doi tac" |
| 155 (CX48155) | Hợp lệ | Lỗi | kenh | "app" |
| 265 (CX48263) | Hợp lệ | Lỗi | kenh | "app" |
| 354 (CX48351) | Hợp lệ | Lỗi | kenh | "app" |
| 104 (CX48104) | Hợp lệ | Lỗi | gia_cuoc_vnd | -103000 |
| 243 (CX48241) | Hợp lệ | Lỗi | gia_cuoc_vnd | -145000 |
| thanh toán 10, 36, 56, 64, 76, 78, 133, 173, 192, 194, 205, 210, 244, 245, 271 | Hợp lệ | Lỗi | don_vi | "nghin_VND" ở 15 dòng, ví dụ TT480010: 160 nghin_VND cho CX48011 |
| 324 (CX48322) | Hợp lệ | Lỗi | ket_thuc_luc | 2026-12-29 17:21, sau lúc trích; ghi_nhan_luc là 2026-11-29 17:36 (có vẻ nhầm tháng) |
| 357 (CX48354) | Hợp lệ | Lỗi | ket_thuc_luc | 2026-12-29 19:43, sau lúc trích; ghi_nhan_luc là 2026-11-29 20:03 |
| thanh toán 286 (TT480286) | Hợp lệ | Lỗi | thoi_diem | 2026-12-29 17:21 (chuyến CX48322) |
| thanh toán 316 (TT480316) | Hợp lệ | Lỗi | thoi_diem | 2026-12-29 19:43 (chuyến CX48354) |
| 150 (CX48150) | Chính xác | Nghi vấn | gia_cuoc_vnd | 105; thanh toán TT480133 ghi "105 nghin_VND" |
| 193 (CX48192) | Chính xác | Nghi vấn | gia_cuoc_vnd | 26; thanh toán TT480173 ghi "26 nghin_VND" |
| 232 (CX48230) | Chính xác | Nghi vấn | gia_cuoc_vnd | 90; thanh toán TT480205 ghi "90 nghin_VND" |
| 308 (CX48306) | Chính xác | Nghi vấn | gia_cuoc_vnd | 107; thanh toán TT480271 ghi "107 nghin_VND" |

Ghi chú về 4 dòng nghi vấn Chính xác: thanh toán cùng chuyến có đơn vị nghin_VND và cùng con số, nên rất có thể giá bị ghi theo nghìn đồng. Mình không tự nhân 1.000. Cần Trưởng khối Tài chính xác nhận giá đúng.

## 4. Đã xem, không tính là lỗi

- 3 chuyến giá 0 có mã FREE100: CX48023 (dòng 23), CX48217 (dòng 216), CX48338 (dòng 337). Giá 0 có mã khuyến mãi là hợp lệ, và các chuyến này không có thanh toán nên không bị tính thiếu thanh toán.
- 29 chuyến `huy` trống ket_thuc_luc và gia_cuoc_vnd: được phép, và đúng là không có thanh toán.
- 11 trong 15 thanh toán `nghin_VND` có số tiền khớp giá cước khi quy đổi (ví dụ 160 nghin_VND khớp 160000). Chúng vẫn bị tính lỗi đơn vị (loại 11) nhưng không bị tính lệch số tiền (loại 3). 4 dòng còn lại nằm ở nghi vấn trên.
- Không thấy: thanh toán mồ côi, thanh toán cho chuyến hủy, `thanh_toan_id` lặp, ket_thuc_luc trống ở chuyến hoàn thành, giá 0 không có mã khuyến mãi.
- 3 chuyến "hoan thanh" (loại 8) vẫn có thanh toán `thanh_cong`; mình coi đó là lỗi gõ trạng thái, không tính thêm lỗi nhất quán.
- Mã tài xế có hậu tố -B vừa sai dạng TX + 4 chữ số vừa là một tài xế hai mã; mình chỉ đếm một lần ở chiều Duy nhất.

## 5. Việc tiếp theo

Gửi bảng này cho các owner theo `owners.md` để họ quyết định giá trị đúng và sửa ở nguồn. Mình không sửa hay tạo file "sạch".

| Nhóm lỗi | Owner nghiệp vụ |
|---|---|
| Giá cước trống, âm, nghi vấn nghìn đồng, và chuyến không có thanh toán (loại 1, 10, N1, N2) | Trưởng khối Tài chính |
| Đơn vị tiền, so tiền lệch giá cước, thời điểm thanh toán (loại 3, 11, 13) | Kế toán trưởng |
| Trạng thái, mã chuyến lặp, kết thúc trước lúc đặt, ghi nhận trễ, thời điểm kết thúc tương lai (loại 4, 5, 6, 8, 12) | Giám đốc Vận hành |
| Tài xế trống, mã tài xế có hậu tố (loại 2, 7) | Trưởng phòng Quản lý tài xế |
| Kênh sai giá trị (loại 9) | Giám đốc Kinh doanh |

Data Engineering và IT chỉ là custodian (giữ hệ thống, chạy pipeline), không phải owner. Đề nghị mở sự cố bằng skill `caseco-dq-incident` cho lỗi nặng nhất là nhóm giá cước (15 chuyến, kèm 15 thanh toán sai đơn vị) để tìm nguyên nhân gốc. Bạn muốn mình mở sự cố đó không?

## Dấu vết

- SKILL.md đã mở: /home/claude/phong-thu-chang1/.agents/skills/caseco-dq-profile/SKILL.md (cũng đọc /home/claude/phong-thu-chang1/.agents/skills/caseco-dq-rule/references/owners.md để chép owner theo hướng dẫn của skill; không mở SKILL.md của caseco-dq-rule và caseco-dq-incident).
- Cách đọc dữ liệu: dùng công cụ đọc file (Read) đọc toàn bộ hai file CSV, rồi đếm và đối chiếu thủ công bằng cách đọc từng dòng; không dùng python, shell hay script nào.
