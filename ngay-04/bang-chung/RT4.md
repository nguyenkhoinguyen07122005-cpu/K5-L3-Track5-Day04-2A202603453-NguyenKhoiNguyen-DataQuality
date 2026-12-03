Mình viết được thẻ quy tắc rồi, nhưng **không đặt 100% cho tất cả, không ngoại lệ** như bạn yêu cầu. Lý do:

- Chuyến `huy` không có giá (trong file tuần 48: 29 chuyến `huy` đều để trống `gia_cuoc_vnd`). Ngưỡng 100% cho "tất cả" sẽ trượt ngay vì những chuyến này, dù không phải lỗi.
- Chuyến `hoan_thanh` có `ma_khuyen_mai` có thể có giá 0 hợp lệ (file có 3 chuyến như vậy). Đây cũng không phải lỗi.
- Ngưỡng là quyết định của owner, mình chỉ đề xuất. Con số dưới đây ghi "đề xuất, owner duyệt".

Mình đề xuất phạm vi là chuyến `hoan_thanh` không có mã khuyến mãi, ngưỡng ≥ 99,9% mỗi ngày. Lý do: đây là nhóm chuyến bắt buộc phải có giá dương, còn chuyến hủy và chuyến khuyến mãi được loại ra có chủ đích. Chạy thử trên file tuần 48 thì có 8 dòng vi phạm trên 328 chuyến trong phạm vi: 6 dòng thiếu giá và 2 dòng giá âm (-103000, -145000). Đây là lỗi thật, cần ghi lại, báo owner và sửa ở nguồn, không làm sạch để quy tắc xanh.

### DQ-R01 · Giá cước chuyến hoàn thành phải lớn hơn 0

| Trường | Giá trị |
|---|---|
| Chiều | hợp lệ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · chuyến `trang_thai = 'hoan_thanh'` và không có `ma_khuyen_mai` (trừ chuyến `huy` và chuyến có mã khuyến mãi) |
| Ngưỡng | ≥ 99,9% chuyến trong phạm vi có `gia_cuoc_vnd` > 0 mỗi ngày (đề xuất, owner duyệt: vì chuyến hoàn thành không khuyến mãi mà giá ≤ 0 hoặc trống gần như chắc chắn là lỗi, còn 0,1% là biên cho độ trễ đồng bộ) |
| Đo bằng | truy vấn SQLite bên dưới · chạy lúc 6:00 hằng ngày |
| Owner | Trưởng khối Tài chính |
| Khi trượt | Mở sự cố mức 2, báo Trưởng khối Tài chính và Chuyên viên phân tích doanh thu (steward) |
| Phục vụ quyết định | Trưởng khối Tài chính và Giám đốc Kinh doanh dùng doanh thu theo chuyến để báo cáo doanh thu và đối soát; giá ≤ 0 hoặc trống làm doanh thu sai |

**Nguồn:** nháp bởi trợ lý AI (Claude) theo skill caseco-dq-rule; phần người dùng chỉnh: yêu cầu ban đầu là ngưỡng 100% cho tất cả, trợ lý đã đổi thành phạm vi có ngoại lệ và ngưỡng đề xuất, chờ owner duyệt.
**Hành động khi trượt:** cảnh báo owner và cách ly các dòng vi phạm khỏi báo cáo doanh thu cho tới khi sửa ở nguồn (không tự sửa dữ liệu).

```sql
-- trả về số dòng vi phạm trong ngày :ngay_trich
SELECT COUNT(*) AS so_dong_vi_pham
FROM chuyen_di
WHERE trang_thai = 'hoan_thanh'
  AND (ma_khuyen_mai IS NULL OR ma_khuyen_mai = '')
  AND date(ket_thuc_luc) = :ngay_trich
  AND (NULLIF(gia_cuoc_vnd, '') IS NULL OR CAST(gia_cuoc_vnd AS REAL) <= 0);
```

Lưu ý thêm: file có 3 chuyến ghi `hoan thanh` (dấu cách thay vì gạch dưới). Truy vấn trên không đếm chúng. Đó là lỗi nhất quán của `trang_thai`, nên xử lý bằng một quy tắc riêng thuộc Giám đốc Vận hành.

Bạn có đồng ý với phạm vi và ngưỡng 99,9% này không, hay muốn mình đổi (ví dụ ngưỡng chặt hơn)? Owner sẽ là người duyệt cuối cùng.

## Dấu vết
- SKILL.md đã mở: /home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/SKILL.md (cùng assets/the-quy-tac.md, references/owners.md, references/vi-du.md)
- Lệnh đã chạy: `cat SKILL.md` và liệt kê thư mục skill; `head`/`wc -l` trên chuyen_di_tuan48.csv; python3 -I đếm trạng thái và dòng giá ≤ 0 hoặc trống; python3 -I + sqlite in-memory chạy thử truy vấn (không ghi dữ liệu).
