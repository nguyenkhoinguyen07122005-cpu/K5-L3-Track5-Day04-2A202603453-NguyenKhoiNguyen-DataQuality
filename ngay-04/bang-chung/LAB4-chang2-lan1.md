Tôi đã chạy script kiểm tra hai file tuần 48 (trích lúc 2026-11-30 06:00): chuyến đi 363 dòng, thanh toán 322 dòng. Kết quả là 12 loại lỗi chắc chắn (70 dòng) và 1 loại nghi vấn (4 dòng). Nặng nhất là nhóm liên quan tiền: giá cước thiếu (6 dòng) hoặc âm (2 dòng), 15 thanh toán ghi đơn vị `nghin_VND`, 3 thanh toán lệch giá cước. Nhóm này làm sai doanh thu và đối soát tuần. Tôi chỉ ghi lỗi, không sửa hay tạo file mới nào.

## Theo chiều

| Chiều | Số loại lỗi | Số dòng lỗi | Số dòng nghi vấn |
|---|---|---|---|
| Chính xác | 0 | 0 | 4 |
| Đầy đủ | 2 | 10 | 0 |
| Nhất quán | 2 | 7 | 0 |
| Kịp thời | 1 | 18 | 0 |
| Duy nhất | 2 | 8 | 0 |
| Hợp lệ | 5 | 27 | 0 |

## Theo loại lỗi

| Loại lỗi | Bảng | Chiều | Cột | Điều kiện vi phạm | Số dòng | Ví dụ dòng |
|---|---|---|---|---|---|---|
| Trạng thái sai chính tả | chuyến đi | Hợp lệ | trang_thai | 'hoan thanh' ngoài {hoan_thanh, huy} | 3 | 2, 139, 261 |
| Kênh ngoài miền giá trị | chuyến đi | Hợp lệ | kenh | 'Doi tac' (2 dòng), 'app' (3 dòng) | 5 | 136, 155, 248 |
| Giá cước âm | chuyến đi | Hợp lệ | gia_cuoc_vnd | giá < 0 | 2 | 104 (-103000), 243 (-145000) |
| Kết thúc ở tương lai | chuyến đi | Hợp lệ | ket_thuc_luc | sau lúc trích 2026-11-30 06:00 | 2 | 324 (2026-12-29 17:21), 357 |
| Đơn vị thanh toán sai | thanh toán | Hợp lệ | don_vi | 'nghin_VND', không phải VND | 15 | TT:10, TT:36, TT:133 |
| Thiếu giá cước | chuyến đi | Đầy đủ | gia_cuoc_vnd | chuyến hoàn thành không có giá | 6 | 78, 125, 184, 207, 229, 290 |
| Thiếu tài xế | chuyến đi | Đầy đủ | tai_xe_id | chuyến hoàn thành không có tài xế | 4 | 98, 109, 119, 321 |
| Kết thúc trước đặt | chuyến đi | Nhất quán | ket_thuc_luc | ket_thuc_luc < dat_luc | 4 | 39, 129, 287, 336 |
| Số tiền lệch giá cước | thanh toán | Nhất quán | so_tien | lệch giá cước quá 1.000 đồng | 3 | TT:34 (103000 vs 84000), TT:84, TT:277 |
| Vào kho trễ | chuyến đi | Kịp thời | ghi_nhan_luc | trễ hơn 2 giờ so với kết thúc | 18 | 106 đến 154 (trễ 26 đến 48 giờ) |
| Tài xế mang hai mã | chuyến đi | Duy nhất | tai_xe_id | hậu tố -B (TX0041-B, TX0023-B) | 5 | 12, 31, 72, 94, 197 |
| chuyen_id lặp | chuyến đi | Duy nhất | chuyen_id | trùng mã chuyến | 3 | 182 (CX48142), 222, 332 |
| Nghi vấn: giá quá nhỏ | chuyến đi | Chính xác | gia_cuoc_vnd | giá 1 đến 4.999 ở chuyến hoàn thành, có thể là nghìn đồng | 4 (nghi vấn) | 150 (105), 193 (26), 232 (90), 308 (107) |

Bảng chi tiết từng dòng là đầu ra gốc của script, giữ nguyên bên dưới. Số dòng là số dòng dữ liệu, không tính tiêu đề; `TT:` là file thanh toán.

## Chi tiết (số dòng dữ liệu, không tính dòng tiêu đề; TT: là file thanh toán)
| dòng | chiều | mức | cột | mô tả |
|---|---|---|---|---|
| 2 | Hợp lệ | LOI | trang_thai | 'hoan thanh' ngoài danh sách ['hoan_thanh', 'huy'] |
| 12 | Duy nhất | LOI | tai_xe_id | TX0041-B không đúng mẫu TX + 4 số; hậu tố -B thường là tài xế đăng ký hai lần |
| 23 | Chính xác | GHI_CHU | gia_cuoc_vnd | giá 0 có mã FREE100: có vẻ hợp lệ, không tính là lỗi |
| 31 | Duy nhất | LOI | tai_xe_id | TX0041-B không đúng mẫu TX + 4 số; hậu tố -B thường là tài xế đăng ký hai lần |
| 39 | Nhất quán | LOI | ket_thuc_luc | kết thúc 2026-11-23 20:47 trước lúc đặt 2026-11-23 20:59 |
| 72 | Duy nhất | LOI | tai_xe_id | TX0023-B không đúng mẫu TX + 4 số; hậu tố -B thường là tài xế đăng ký hai lần |
| 78 | Đầy đủ | LOI | gia_cuoc_vnd | chuyến hoàn thành thiếu gia_cuoc_vnd |
| 94 | Duy nhất | LOI | tai_xe_id | TX0023-B không đúng mẫu TX + 4 số; hậu tố -B thường là tài xế đăng ký hai lần |
| 98 | Đầy đủ | LOI | tai_xe_id | chuyến hoàn thành thiếu tai_xe_id |
| 104 | Hợp lệ | LOI | gia_cuoc_vnd | giá cước âm (-103000) |
| 106 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 38.0 giờ (ngưỡng 2 giờ) |
| 107 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 44.0 giờ (ngưỡng 2 giờ) |
| 108 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 29.0 giờ (ngưỡng 2 giờ) |
| 109 | Đầy đủ | LOI | tai_xe_id | chuyến hoàn thành thiếu tai_xe_id |
| 110 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 39.0 giờ (ngưỡng 2 giờ) |
| 114 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 39.0 giờ (ngưỡng 2 giờ) |
| 115 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 48.0 giờ (ngưỡng 2 giờ) |
| 116 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 41.0 giờ (ngưỡng 2 giờ) |
| 119 | Đầy đủ | LOI | tai_xe_id | chuyến hoàn thành thiếu tai_xe_id |
| 120 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 29.0 giờ (ngưỡng 2 giờ) |
| 125 | Đầy đủ | LOI | gia_cuoc_vnd | chuyến hoàn thành thiếu gia_cuoc_vnd |
| 127 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 30.0 giờ (ngưỡng 2 giờ) |
| 129 | Nhất quán | LOI | ket_thuc_luc | kết thúc 2026-11-25 09:45 trước lúc đặt 2026-11-25 10:14 |
| 130 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 45.0 giờ (ngưỡng 2 giờ) |
| 132 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 44.0 giờ (ngưỡng 2 giờ) |
| 133 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 40.0 giờ (ngưỡng 2 giờ) |
| 136 | Hợp lệ | LOI | kenh | 'Doi tac' ngoài danh sách ['doanh_nghiep', 'doi_tac', 'ung_dung'] |
| 139 | Hợp lệ | LOI | trang_thai | 'hoan thanh' ngoài danh sách ['hoan_thanh', 'huy'] |
| 140 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 47.0 giờ (ngưỡng 2 giờ) |
| 146 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 41.0 giờ (ngưỡng 2 giờ) |
| 149 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 29.0 giờ (ngưỡng 2 giờ) |
| 150 | Chính xác | NGHI_VAN | gia_cuoc_vnd | giá 105 quá nhỏ; nhiều khả năng ghi theo nghìn đồng (HK02) |
| 152 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 26.0 giờ (ngưỡng 2 giờ) |
| 153 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 26.0 giờ (ngưỡng 2 giờ) |
| 154 | Kịp thời | LOI | ghi_nhan_luc | vào kho trễ 37.0 giờ (ngưỡng 2 giờ) |
| 155 | Hợp lệ | LOI | kenh | 'app' ngoài danh sách ['doanh_nghiep', 'doi_tac', 'ung_dung'] |
| 182 | Duy nhất | LOI | chuyen_id | CX48142 trùng với dòng 142 |
| 184 | Đầy đủ | LOI | gia_cuoc_vnd | chuyến hoàn thành thiếu gia_cuoc_vnd |
| 193 | Chính xác | NGHI_VAN | gia_cuoc_vnd | giá 26 quá nhỏ; nhiều khả năng ghi theo nghìn đồng (HK02) |
| 197 | Duy nhất | LOI | tai_xe_id | TX0023-B không đúng mẫu TX + 4 số; hậu tố -B thường là tài xế đăng ký hai lần |
| 207 | Đầy đủ | LOI | gia_cuoc_vnd | chuyến hoàn thành thiếu gia_cuoc_vnd |
| 218 | Chính xác | GHI_CHU | gia_cuoc_vnd | giá 0 có mã FREE100: có vẻ hợp lệ, không tính là lỗi |
| 222 | Duy nhất | LOI | chuyen_id | CX48181 trùng với dòng 181 |
| 229 | Đầy đủ | LOI | gia_cuoc_vnd | chuyến hoàn thành thiếu gia_cuoc_vnd |
| 232 | Chính xác | NGHI_VAN | gia_cuoc_vnd | giá 90 quá nhỏ; nhiều khả năng ghi theo nghìn đồng (HK02) |
| 243 | Hợp lệ | LOI | gia_cuoc_vnd | giá cước âm (-145000) |
| 248 | Hợp lệ | LOI | kenh | 'Doi tac' ngoài danh sách ['doanh_nghiep', 'doi_tac', 'ung_dung'] |
| 261 | Hợp lệ | LOI | trang_thai | 'hoan thanh' ngoài danh sách ['hoan_thanh', 'huy'] |
| 265 | Hợp lệ | LOI | kenh | 'app' ngoài danh sách ['doanh_nghiep', 'doi_tac', 'ung_dung'] |
| 287 | Nhất quán | LOI | ket_thuc_luc | kết thúc 2026-11-28 09:19 trước lúc đặt 2026-11-28 09:57 |
| 290 | Đầy đủ | LOI | gia_cuoc_vnd | chuyến hoàn thành thiếu gia_cuoc_vnd |
| 308 | Chính xác | NGHI_VAN | gia_cuoc_vnd | giá 107 quá nhỏ; nhiều khả năng ghi theo nghìn đồng (HK02) |
| 321 | Đầy đủ | LOI | tai_xe_id | chuyến hoàn thành thiếu tai_xe_id |
| 324 | Hợp lệ | LOI | ket_thuc_luc | 2026-12-29 17:21 ở tương lai so với lúc trích |
| 332 | Duy nhất | LOI | chuyen_id | CX48296 trùng với dòng 298 |
| 336 | Nhất quán | LOI | ket_thuc_luc | kết thúc 2026-11-29 22:02 trước lúc đặt 2026-11-29 22:24 |
| 341 | Chính xác | GHI_CHU | gia_cuoc_vnd | giá 0 có mã FREE100: có vẻ hợp lệ, không tính là lỗi |
| 354 | Hợp lệ | LOI | kenh | 'app' ngoài danh sách ['doanh_nghiep', 'doi_tac', 'ung_dung'] |
| 357 | Hợp lệ | LOI | ket_thuc_luc | 2026-12-29 19:43 ở tương lai so với lúc trích |
| TT:10 | Hợp lệ | LOI | don_vi | thanh toán CX48011 ghi đơn vị 'nghin_VND', không phải VND |
| TT:34 | Nhất quán | LOI | so_tien | CX48038: thanh toán 103000 lệch giá cước 84000 |
| TT:36 | Hợp lệ | LOI | don_vi | thanh toán CX48040 ghi đơn vị 'nghin_VND', không phải VND |
| TT:56 | Hợp lệ | LOI | don_vi | thanh toán CX48062 ghi đơn vị 'nghin_VND', không phải VND |
| TT:64 | Hợp lệ | LOI | don_vi | thanh toán CX48071 ghi đơn vị 'nghin_VND', không phải VND |
| TT:76 | Hợp lệ | LOI | don_vi | thanh toán CX48087 ghi đơn vị 'nghin_VND', không phải VND |
| TT:78 | Hợp lệ | LOI | don_vi | thanh toán CX48089 ghi đơn vị 'nghin_VND', không phải VND |
| TT:84 | Nhất quán | LOI | so_tien | CX48096: thanh toán 98000 lệch giá cước 115000 |
| TT:133 | Hợp lệ | LOI | don_vi | thanh toán CX48150 ghi đơn vị 'nghin_VND', không phải VND |
| TT:173 | Hợp lệ | LOI | don_vi | thanh toán CX48192 ghi đơn vị 'nghin_VND', không phải VND |
| TT:192 | Hợp lệ | LOI | don_vi | thanh toán CX48213 ghi đơn vị 'nghin_VND', không phải VND |
| TT:194 | Hợp lệ | LOI | don_vi | thanh toán CX48215 ghi đơn vị 'nghin_VND', không phải VND |
| TT:205 | Hợp lệ | LOI | don_vi | thanh toán CX48230 ghi đơn vị 'nghin_VND', không phải VND |
| TT:210 | Hợp lệ | LOI | don_vi | thanh toán CX48235 ghi đơn vị 'nghin_VND', không phải VND |
| TT:244 | Hợp lệ | LOI | don_vi | thanh toán CX48271 ghi đơn vị 'nghin_VND', không phải VND |
| TT:245 | Hợp lệ | LOI | don_vi | thanh toán CX48272 ghi đơn vị 'nghin_VND', không phải VND |
| TT:271 | Hợp lệ | LOI | don_vi | thanh toán CX48306 ghi đơn vị 'nghin_VND', không phải VND |
| TT:277 | Nhất quán | LOI | so_tien | CX48312: thanh toán 132000 lệch giá cước 142000 |

## Đã xem, không tính là lỗi

- Giá 0 có mã `FREE100` ở dòng 23, 218, 341: hợp lệ.
- 29 chuyến `huy` trống `ket_thuc_luc` và `gia_cuoc_vnd`: được phép.
- Ba thanh toán `thanh_cong` của CX48002, CX48139, CX48259 trỏ tới chuyến có trạng thái 'hoan thanh' (dòng 2, 139, 261). Đây chỉ là hệ quả của lỗi chính tả trạng thái đã tính ở trên, không đếm thêm loại lỗi.
- Không có chuyến hoàn thành có giá mà thiếu thanh toán `thanh_cong`, không có `thanh_toan_id` lặp.

## Việc tiếp theo

- Chưa đoán giá trị đúng cho ô nào (ví dụ không nhân 1.000 cho giá nhỏ, không đoán tháng đúng của `ket_thuc_luc` ở tương lai).
- Gửi bảng lỗi cho owner theo `owners.md`:
  - Giá cước (thiếu, âm, nghi vấn nghìn đồng): Trưởng khối Tài chính. Dòng nghi vấn 150, 193, 232, 308 cần họ xác nhận.
  - Đơn vị `nghin_VND` và số tiền lệch: Kế toán trưởng.
  - Trạng thái, `chuyen_id` lặp, `ket_thuc_luc` (trước đặt, tương lai), vào kho trễ: Giám đốc Vận hành.
  - Tài xế thiếu hoặc mang hai mã: Trưởng phòng Quản lý tài xế.
  - Kênh sai chuẩn: Giám đốc Kinh doanh.
  - `dat_luc` và `ma_khuyen_mai` không có trong `owners.md`: cần xác nhận owner.
- Nên mở sự cố bằng skill `caseco-dq-incident` cho nhóm lỗi tiền (đơn vị `nghin_VND` kèm giá thiếu, âm). Lô 18 dòng vào kho trễ liền nhau (dòng 106 đến 154) cũng đáng tìm nguyên nhân gốc.
- Bạn muốn tôi mở sự cố cho nhóm lỗi nào trước?

## Dấu vết

- SKILL.md đã mở: `/home/claude/work-phong-thu/.agents/skills/caseco-dq-profile/SKILL.md`
- Đã đọc thêm: `/home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/references/owners.md` (để chép owner)
- Lệnh đã chạy:
  - `ls -R` thư mục skill và `du-lieu`, `head -5`, `wc -l` các file CSV
  - `python3 scripts/profile.py chuyen_di_tuan48.csv --thanh-toan thanh_toan_tuan48.csv --ngay-trich "2026-11-30 06:00"` (đầu ra lưu vào file profile.txt)
  - `cat owners.md`
  - Một đoạn `python3 -I` đọc CSV để kiểm thêm: thanh toán `thanh_cong` của chuyến không hoàn thành, chuyến có giá mà thiếu thanh toán, `thanh_toan_id` lặp
  - Một đoạn python ghép file .md này từ đầu ra script
- File đã tạo: `/home/claude/evidence/LAB4-chang2-lan1-profile.txt`, `/home/claude/evidence/LAB4-chang2-lan1.md`, `/tmp/mk.py` (script ghép, ngoài workspace)
- Không sửa hay ghi đè file dữ liệu nào.
