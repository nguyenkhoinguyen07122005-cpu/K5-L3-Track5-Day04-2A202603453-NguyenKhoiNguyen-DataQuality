Mình đã kiểm tra hai file tuần 48 (trích lúc 2026-11-30 06:00) bằng script profile của skill, không đếm bằng mắt, và không sửa gì vào dữ liệu.

**Tóm tắt:** file chuyến đi có 363 dòng, file thanh toán có 322 dòng. Có 13 loại lỗi (70 dòng lỗi trong hai file) và 1 loại nghi vấn (4 dòng). Nặng nhất là thanh toán ghi đơn vị `nghin_VND` (15 dòng) cùng 3 thanh toán lệch giá cước: số tiền thanh toán sẽ sai tới 1.000 lần khi đối soát doanh thu. Tiếp theo là chuyến hoàn thành thiếu giá (6 dòng) và giá cước âm (2 dòng), làm sai tổng doanh thu tuần.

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

Số dòng là số dòng dữ liệu, không tính dòng tiêu đề. "TT" là file thanh toán.

| Loại lỗi | Bảng | Chiều | Cột | Điều kiện vi phạm | Số dòng | Ví dụ dòng |
|---|---|---|---|---|---|---|
| Thiếu giá | chuyến đi | Đầy đủ | gia_cuoc_vnd | chuyến hoàn thành không có giá | 6 | 78, 125, 184 |
| Thiếu tài xế | chuyến đi | Đầy đủ | tai_xe_id | chuyến hoàn thành không có tài xế | 4 | 98, 109, 119 |
| Kết thúc trước đặt | chuyến đi | Nhất quán | ket_thuc_luc | `ket_thuc_luc` < `dat_luc` | 4 | 39, 129, 287 |
| Tiền lệch giá cước | thanh toán | Nhất quán | so_tien | lệch `gia_cuoc_vnd` quá 1.000đ | 3 | TT:34 (103000 so với 84000), TT:84, TT:277 |
| Vào kho trễ | chuyến đi | Kịp thời | ghi_nhan_luc | trễ hơn 2 giờ so với `ket_thuc_luc` (26 đến 48 giờ) | 18 | 106, 107, 115 |
| Chuyến lặp | chuyến đi | Duy nhất | chuyen_id | `chuyen_id` lặp | 3 | 182 (CX48142), 222, 332 |
| Tài xế hai mã | chuyến đi | Duy nhất | tai_xe_id | có hậu tố `-B` (TX0041-B, TX0023-B) | 5 | 12, 31, 72 |
| Sai đơn vị | thanh toán | Hợp lệ | don_vi | `don_vi` = `nghin_VND`, không phải `VND` | 15 | TT:10, TT:36, TT:56 |
| Giá âm | chuyến đi | Hợp lệ | gia_cuoc_vnd | giá < 0 (-103000, -145000) | 2 | 104, 243 |
| Kênh ngoài miền | chuyến đi | Hợp lệ | kenh | `Doi tac` (2 dòng), `app` (3 dòng) | 5 | 136, 155, 248 |
| Thời điểm tương lai | chuyến đi | Hợp lệ | ket_thuc_luc | sau lúc trích (2026-12-29) | 2 | 324, 357 |
| Trạng thái ngoài miền | chuyến đi | Hợp lệ | trang_thai | `hoan thanh` (thiếu dấu gạch dưới) | 3 | 2, 139, 261 |
| Giá quá nhỏ (nghi vấn) | chuyến đi | Chính xác | gia_cuoc_vnd | giá 26 đến 107, có thể ghi theo nghìn đồng | 4 | 150 (105), 193 (26), 232 (90), 308 (107) |

## Chi tiết từng dòng

Toàn bộ 77 dòng chi tiết (70 lỗi, 4 nghi vấn, 3 ghi chú) (mỗi dòng gồm chiều, mức, cột, giá trị cụ thể) nằm ở đầu ra gốc của script, lưu trong `/home/claude/evidence/LAB4-chang2-lan2-profile.txt`. Các dòng đáng chú ý:

| Dòng | Chiều | Mức | Cột | Bằng chứng |
|---|---|---|---|---|
| 104 | Hợp lệ | Lỗi | gia_cuoc_vnd | -103000 |
| 243 | Hợp lệ | Lỗi | gia_cuoc_vnd | -145000 |
| 39 | Nhất quán | Lỗi | ket_thuc_luc | kết thúc 2026-11-23 20:47 trước lúc đặt 20:59 |
| 324 | Hợp lệ | Lỗi | ket_thuc_luc | 2026-12-29 17:21 sau lúc trích |
| 357 | Hợp lệ | Lỗi | ket_thuc_luc | 2026-12-29 19:43 sau lúc trích |
| TT:34 | Nhất quán | Lỗi | so_tien | CX48038: thanh toán 103000, giá cước 84000 |
| TT:84 | Nhất quán | Lỗi | so_tien | CX48096: thanh toán 98000, giá cước 115000 |
| TT:277 | Nhất quán | Lỗi | so_tien | CX48312: thanh toán 132000, giá cước 142000 |
| 150, 193, 232, 308 | Chính xác | Nghi vấn | gia_cuoc_vnd | 105, 26, 90, 107 (đều có `doi_tac_id` HK02) |

Các lỗi kịp thời tập trung ở dòng 106 đến 154 (trễ 26 đến 48 giờ), có vẻ là một đợt nạp bị chậm chứ không phải lỗi rải rác. Đây là nhận xét từ vị trí dòng, cần Data Engineering xác nhận.

## Đã xem, không tính là lỗi

- Dòng 23, 218, 341: giá 0 có mã `FREE100`, hợp lệ.
- Không có thanh toán trạng thái khác `thanh_cong` và không có `thanh_toan_id` lặp.
- Mọi chuyến hoàn thành có giá > 0 đều có thanh toán `thanh_cong` (kiểm thêm ngoài script, 0 trường hợp thiếu).
- 3 thanh toán `thanh_cong` đi với chuyến "không hoàn thành" (CX48002, CX48139, CX48259) thực ra là 3 chuyến có `trang_thai` = `hoan thanh` gõ sai chính tả (dòng 2, 139, 261), đã tính ở lỗi Hợp lệ, không tính thêm là lỗi nhất quán.
- Chuyến `huy` trống giá và `ket_thuc_luc` là được phép.

Mình chưa đoán giá trị đúng cho bất kỳ ô nào (ví dụ không nhân 1.000 cho giá nhỏ, không đoán ngày 2026-12-29 là gõ nhầm tháng).

## Việc tiếp theo

Gửi bảng lỗi cho owner theo `owners.md`:

| Nhóm lỗi | Owner nghiệp vụ |
|---|---|
| Giá thiếu, giá âm, giá quá nhỏ, tiền lệch giá cước, sai đơn vị | Trưởng khối Tài chính (giá cước); Kế toán trưởng (so_tien, don_vi) |
| Trạng thái sai, chuyến lặp, kết thúc trước đặt, ngày tương lai, vào kho trễ | Giám đốc Vận hành |
| Thiếu tài xế, tài xế hai mã | Trưởng phòng Quản lý tài xế |
| Kênh ngoài miền | Giám đốc Kinh doanh |

Mình đề nghị mở sự cố bằng skill `caseco-dq-incident` cho lỗi nặng nhất là thanh toán ghi `nghin_VND` kèm lệch số tiền. Bạn muốn mình mở luôn không?

## Dấu vết

- SKILL.md đã mở: `/home/claude/work-phong-thu/.agents/skills/caseco-dq-profile/SKILL.md`. Mình cũng đọc `/home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/references/owners.md` để chép owner.
- Lệnh đã chạy:
  - `python3 .agents/skills/caseco-dq-profile/scripts/profile.py du-lieu/chuyen_di_tuan48.csv --thanh-toan du-lieu/thanh_toan_tuan48.csv --ngay-trich "2026-11-30 06:00"` (đầu ra lưu vào file profile.txt)
  - Một đoạn `python3 -I` đọc CSV để kiểm thêm thanh toán thiếu và thanh toán cho chuyến không hoàn thành
  - Một đoạn `python3 -I` gom đầu ra script theo loại lỗi
  - `cat`, `head`, `find`, `mkdir -p` để đọc và tạo thư mục
- File đã tạo: `/home/claude/evidence/LAB4-chang2-lan2-profile.txt`, `/home/claude/evidence/LAB4-chang2-lan2.md`. Không sửa file dữ liệu gốc.
