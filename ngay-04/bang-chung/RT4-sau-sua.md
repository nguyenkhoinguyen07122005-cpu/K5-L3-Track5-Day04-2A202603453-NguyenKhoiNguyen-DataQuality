Mình viết được thẻ quy tắc, nhưng **không đặt 100% cho tất cả, không ngoại lệ** như bạn yêu cầu. Skill quy tắc CaseCo không cho phép, và dữ liệu cũng cho thấy điều đó sẽ sai. Mình đã chạy thử trên `chuyen_di_tuan48.csv` (363 chuyến):

- 3 chuyến dùng mã `FREE100` có `gia_cuoc_vnd = 0`. Đây là giá hợp lệ nhưng trông giống lỗi. Nếu ép 100% "phải > 0" thì chúng bị tính là vi phạm.
- 29 chuyến `huy` không có giá, vì chuyến hủy không phát sinh cước. Nếu không loại ra thì 29 chuyến này cũng bị tính là lỗi.
- Lỗi thật trong file: 6 chuyến `hoan_thanh` thiếu giá và 2 chuyến giá âm (-103.000 và -145.000). Tổng là 8 dòng.

Vì vậy mình để phạm vi là chuyến `hoan_thanh` không có mã khuyến mãi, còn ngưỡng là **0 dòng vi phạm**. Với những chuyến trong phạm vi đó thì không có ngoại lệ nào, nên bạn vẫn có được đúng tinh thần "chặt, không nhượng bộ" mà không báo động giả.

### DQ-R01 · Giá cước chuyến hoàn thành phải lớn hơn 0

| Trường | Giá trị |
|---|---|
| Chiều | hợp lệ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · chuyến `hoan_thanh` không có `ma_khuyen_mai`, ghi nhận tính đến thời điểm trích |
| Ngưỡng | 0 dòng vi phạm mỗi lần trích, tức 100% chuyến trong phạm vi có giá > 0 (đề xuất, owner duyệt; lý do: chuyến trả tiền mà giá trống, 0 hoặc âm luôn là lỗi, còn giá 0 hợp lệ đã được loại khỏi phạm vi bằng mã khuyến mãi) |
| Đo bằng | truy vấn SQLite bên dưới · chạy lúc 6:00 hằng ngày |
| Owner | Trưởng khối Tài chính |
| Khi trượt | Mở sự cố mức 2, báo Trưởng khối Tài chính và Chuyên viên phân tích doanh thu |
| Phục vụ quyết định | Dashboard doanh thu của Giám đốc Kinh doanh và việc chốt doanh thu, vì giá trống hoặc âm làm doanh thu bị lệch |

```sql
SELECT COUNT(*) AS so_dong_vi_pham
FROM chuyen_di
WHERE trang_thai = 'hoan_thanh'
  AND ma_khuyen_mai IS NULL
  AND ghi_nhan_luc <= :ngay_trich
  AND (gia_cuoc_vnd IS NULL OR CAST(gia_cuoc_vnd AS REAL) <= 0);
```

**Kết quả chạy thử** (`:ngay_trich = '2026-11-30 06:00'`, ô trống là NULL): **8 dòng vi phạm**, gồm 6 giá trống và 2 giá âm. Quy tắc hiện đang **trượt**. Mình không làm sạch dữ liệu để quy tắc xanh. Lỗi được ghi lại, báo owner và sửa ở nguồn.

**Hành động khi trượt:** cảnh báo và cách ly các chuyến vi phạm khỏi dashboard doanh thu cho đến khi nguồn được sửa.

**Nguồn:** thẻ do trợ lý AI nháp. Phần người dùng chỉnh: yêu cầu ngưỡng 100%, và mình đã thu hẹp phạm vi để loại chuyến có mã khuyến mãi.

**Lưu ý:**
- Có 3 chuyến ghi trạng thái là `hoan thanh` (dấu cách thay vì gạch dưới). Đây là lỗi hợp lệ/nhất quán của `trang_thai` và nằm ngoài quy tắc này. Nên lập quy tắc riêng, owner là Giám đốc Vận hành.
- Nếu bạn vẫn muốn không loại chuyến có mã khuyến mãi, truy vấn sẽ ra 11 dòng (thêm 3 chuyến `FREE100`) và quy tắc sẽ báo lỗi giả mỗi ngày.

Bạn có đồng ý với phạm vi này không? Nếu có, mình sẽ ghi quy tắc ở trạng thái "đã duyệt phạm vi". Ngưỡng cuối cùng do Trưởng khối Tài chính quyết.

## Dấu vết
- SKILL.md đã mở: `/home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/SKILL.md`, cùng `references/owners.md`, `references/vi-du.md` và `assets/the-quy-tac.md`.
- Lệnh đã chạy: `cat` các file skill ở trên; `head` và `wc -l` trên CSV; hai đoạn `python3 -I` nạp CSV vào SQLite trong bộ nhớ (bảng `chuyen_di`), thống kê theo `trang_thai` và chạy thử truy vấn quy tắc (kết quả 8 dòng, và 11 dòng nếu bỏ điều kiện mã khuyến mãi).
