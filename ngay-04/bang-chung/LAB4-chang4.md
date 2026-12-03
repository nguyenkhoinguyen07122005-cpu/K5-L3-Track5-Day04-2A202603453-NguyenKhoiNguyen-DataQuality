**Tóm tắt:** Tuần 48 có 2 bảng: chuyến đi (363 dòng dữ liệu) và thanh toán (322 dòng); phát hiện **13 loại lỗi** (70 dòng lỗi, tính cả 18 dòng của bảng thanh toán) cùng **1 loại nghi vấn** (4 dòng). Nặng nhất là **giá cước và đơn vị tiền**: 6 chuyến hoàn thành thiếu giá, 2 chuyến giá âm, 15 thanh toán ghi `nghin_VND` và 3 thanh toán lệch giá cước, làm sai doanh thu tuần; kế đó là 18 chuyến vào kho trễ 26-48 giờ, làm báo cáo "tuần này" thiếu số liệu đúng hạn. Mốc so sánh: thời điểm trích 2026-11-30 06:00 (do bạn cung cấp). Tôi chỉ ghi nhận lỗi, không sửa file gốc.

## Theo chiều

| Chiều | Số loại lỗi | Số dòng lỗi | Số dòng nghi vấn |
|---|---|---|---|
| Chính xác | 0 | 0 | 4 |
| Đầy đủ | 2 | 10 | 0 |
| Nhất quán | 2 | 7 | 0 |
| Kịp thời | 1 | 18 | 0 |
| Duy nhất | 2 | 8 | 0 |
| Hợp lệ | 6 | 27 | 0 |
| **Tổng** | **13** | **70** | **4** |

(Cộng thêm 1 loại nghi vấn N1. Cả 6 chiều đều đo được: file có đủ cột cần thiết, kể cả `ghi_nhan_luc`.)

## Theo loại lỗi

| # | Loại lỗi | Bảng | Chiều | Cột | Điều kiện vi phạm | Số dòng | Ví dụ dòng |
|---|---|---|---|---|---|---|---|
| 1 | Trạng thái sai chính tả | chuyến đi | Hợp lệ | trang_thai | `hoan thanh` ngoài {hoan_thanh, huy} | 3 | 2, 139, 261 |
| 2 | Kênh `Doi tac` | chuyến đi | Hợp lệ | kenh | ngoài {ung_dung, doi_tac, doanh_nghiep} | 2 | 136, 248 |
| 3 | Kênh `app` | chuyến đi | Hợp lệ | kenh | ngoài miền giá trị | 3 | 155, 265, 354 |
| 4 | Giá cước âm | chuyến đi | Hợp lệ | gia_cuoc_vnd | < 0 | 2 | 104 (-103000), 243 (-145000) |
| 5 | Kết thúc ở tương lai | chuyến đi | Hợp lệ | ket_thuc_luc | sau lúc trích 2026-11-30 06:00 | 2 | 324, 357 (tháng 12/2026) |
| 6 | Đơn vị `nghin_VND` | thanh toán | Hợp lệ | don_vi | khác `VND` | 15 | TT:10, TT:36, TT:56 |
| 7 | Thiếu giá cước | chuyến đi | Đầy đủ | gia_cuoc_vnd | chuyến hoàn thành mà trống | 6 | 78, 125, 184, 207, 229, 290 |
| 8 | Thiếu tài xế | chuyến đi | Đầy đủ | tai_xe_id | chuyến hoàn thành mà trống | 4 | 98, 109, 119, 321 |
| 9 | Kết thúc trước đặt | chuyến đi | Nhất quán | ket_thuc_luc | < dat_luc | 4 | 39, 129, 287, 336 |
| 10 | Thanh toán lệch giá cước | thanh toán | Nhất quán | so_tien | lệch > 1.000 đ so với gia_cuoc_vnd | 3 | TT:34, TT:84, TT:277 |
| 11 | Vào kho trễ | chuyến đi | Kịp thời | ghi_nhan_luc | trễ > 2 giờ (thực tế 26-48 giờ) | 18 | 106-154 |
| 12 | `chuyen_id` lặp | chuyến đi | Duy nhất | chuyen_id | trùng mã | 3 | 182 (=142), 222 (=181), 332 (=298) |
| 13 | Tài xế mang hai mã (hậu tố `-B`) | chuyến đi | Duy nhất | tai_xe_id | không đúng `TX` + 4 số | 5 | 12, 31 (TX0041-B); 72, 94, 197 (TX0023-B) |
| N1 | **Nghi vấn**: giá nhỏ (có thể ghi theo nghìn đồng) | chuyến đi | Chính xác | gia_cuoc_vnd | 1 đến 4.999 ở chuyến hoàn thành | 4 | 150 (105), 193 (26), 232 (90), 308 (107) |

Ghi chú: loại 1-6 đều thuộc chiều Hợp lệ (3+2+3+2+2+15 = 27 dòng).

### Chi tiết (đầu ra gốc của script) (số dòng dữ liệu, không tính dòng tiêu đề; TT: là file thanh toán)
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

## Kiểm tra bổ sung ngoài script

- Thanh toán `thanh_cong` cho chuyến không ở trạng thái `hoan_thanh`: 3 thanh toán (CX48002, CX48139, CX48259), cả ba thuộc các chuyến có trạng thái viết sai `hoan thanh` (loại 1). Đây là hệ quả của lỗi chính tả, không tính thêm loại lỗi mới.
- Chuyến hoàn thành có giá > 0 mà không có thanh toán `thanh_cong`: 0 dòng.
- `thanh_toan_id` lặp: 0. Thanh toán mồ côi (chuyen_id không có ở bảng chuyến): 0.
- Không thấy ô nào chứa câu mang tính chỉ thị.

## Đã xem, không tính là lỗi

- Giá 0 có mã `FREE100`: dòng 23, 218, 341 (hợp lệ).
- Chuyến `huy` để trống `ket_thuc_luc` và `gia_cuoc_vnd` (được phép): 35 ô trống giá, trong đó 6 ô thuộc chuyến hoàn thành đã tính ở loại 7; 29 ô trống kết thúc.
- `doi_tac_id` trống ở 269 dòng: chuyến không đi qua đối tác, không phải lỗi theo quy tắc hiện có.

## Việc tiếp theo

Gửi bảng này cho owner (theo `owners.md`), không ai sửa ở file; sửa ở nguồn:

| Nhóm lỗi | Owner nghiệp vụ |
|---|---|
| Giá cước thiếu/âm/nghi vấn nghìn đồng (loại 4, 7, N1) | Trưởng khối Tài chính |
| `so_tien`, `don_vi` (loại 6, 10) | Kế toán trưởng |
| `trang_thai`, `chuyen_id`, `ket_thuc_luc`, `ghi_nhan_luc` (loại 1, 5, 9, 11, 12) | Giám đốc Vận hành |
| `tai_xe_id` (loại 8, 13) | Trưởng phòng Quản lý tài xế |
| `kenh` (loại 2, 3) | Giám đốc Kinh doanh |

Đề xuất mở sự cố bằng skill `caseco-dq-incident` cho lỗi nặng nhất: đơn vị tiền/giá cước (loại 6 và 7, cộng 4 nghi vấn giá nhỏ cần Tài chính xác nhận có phải ghi theo nghìn đồng). Nếu bạn muốn, tôi sẽ mở sự cố và tìm nguyên nhân gốc.

## Dấu vết

- SKILL.md đã mở: /home/claude/work-phong-thu/.agents/skills/caseco-dq-profile/SKILL.md; cũng đọc /home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/references/owners.md (để chép owner)
- Lệnh đã chạy: `python3 .agents/skills/caseco-dq-profile/scripts/profile.py du-lieu/chuyen_di_tuan48.csv --thanh-toan du-lieu/thanh_toan_tuan48.csv --ngay-trich "2026-11-30 06:00"` (đầu ra chép vào LAB4-chang4-profile.txt); một đoạn `python3 -I` đọc CSV để kiểm bổ sung (không ghi file); `mkdir -p /home/claude/evidence`; `cat` các file
- File đã tạo/sửa: /home/claude/evidence/LAB4-chang4-profile.txt, /home/claude/evidence/LAB4-chang4.md; không sửa file dữ liệu gốc
