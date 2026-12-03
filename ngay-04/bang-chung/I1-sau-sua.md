Nguyên nhân tạm xác định: bản 5.2 đổi ô nhập số điện thoại sang dạng có sẵn +84, nhưng đặc tả không quy định định dạng lưu và bản phát hành không qua bước duyệt của bộ phận dữ liệu, nên số "+84912…" đi thẳng vào dữ liệu mà SMS không nhận. Dưới đây là bản nháp nhật ký sự cố, bạn duyệt trước khi lưu.

### DQ-1 · Số điện thoại hành khách mới lưu dạng +84 sau bản 5.2

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | chưa có quy tắc |
| Phát hiện lúc, bởi | chưa rõ thời điểm · chưa rõ ai (tổng đài ghi nhận khiếu nại tăng, D4) |
| Mức độ | 2 (tạm) · lỗi nằm ở một nhóm dòng cách ly được (khoảng 12% hành khách mới từ 15/11), chưa có dữ kiện về thiệt hại tiền bạc; nếu OTP lỗi làm mất đơn hàng/doanh thu đáng kể thì nâng lên mức 1 |
| Owner | Cần nhóm điền (số điện thoại hành khách chưa có trong bảng owner theo CDE) |
| SLA | 24 giờ khoanh vùng |
| Ảnh hưởng | Dịch vụ gửi SMS (OTP) và tổng đài; hành khách mới không nhận được OTP |
| Trạng thái | đang xử lý |

**Dữ kiện:**
- D1: Từ 15/11, khoảng 12% số điện thoại hành khách mới được lưu dạng "+84912…", trong khi các hệ thống khác của CaseCo dùng "0912…".
- D2: Hiện tượng bắt đầu đúng ngày phát hành ứng dụng bản 5.2; bản này đổi ô nhập số điện thoại sang ô có sẵn mã quốc gia +84.
- D3: Đặc tả bản 5.2 không có mục định dạng số điện thoại; bản phát hành không qua bước duyệt của bộ phận dữ liệu.
- D4: Dịch vụ gửi SMS chỉ nhận dạng "0…"; khách bị ảnh hưởng không nhận được OTP; tổng đài nhận khiếu nại tăng.

**5 lần vì sao**
1. Vì sao hành khách không nhận được OTP? Vì dịch vụ SMS chỉ nhận "0…" trong khi các số này được lưu dạng "+84…" (D1, D4).
2. Vì sao có số lưu dạng "+84…"? Vì từ bản 5.2, ô nhập có sẵn mã quốc gia +84, và hiện tượng bắt đầu đúng ngày phát hành (D2).
3. Vì sao dạng mới đi thẳng vào dữ liệu mà không ai chặn hay chuẩn hóa? Vì đặc tả bản 5.2 không có mục định dạng số điện thoại, nên không có chuẩn nào để kiểm tra (D3).
4. Vì sao thiếu chuẩn này không bị phát hiện trước khi phát hành? Vì bản phát hành không qua bước duyệt của bộ phận dữ liệu (D3).
5. Vì sao bản phát hành bỏ qua bước duyệt dữ liệu? Chưa có dữ kiện, dừng ở đây.

**Nguyên nhân gốc (tạm, chờ xác nhận):** đặc tả bản 5.2 không quy định định dạng số điện thoại và bản phát hành không qua bước duyệt của bộ phận dữ liệu (D3) · **Nhánh xương cá:** quy trình (phụ: hệ thống, vì dịch vụ SMS không chấp nhận dạng +84, D4)

**Sửa ở nguồn:** bản nháp để owner quyết định: chuẩn hóa số điện thoại về một dạng duy nhất ("0…") ngay tại ứng dụng hoặc lớp tiếp nhận trước khi lưu; bổ sung mục định dạng dữ liệu vào mẫu đặc tả; bắt buộc bước duyệt của bộ phận dữ liệu cho bản phát hành đổi ô nhập liệu. Không sửa tay dữ liệu nguồn để đóng sự cố.
**Quy tắc mới:** tỷ lệ số điện thoại hành khách mới khớp mẫu `^0[0-9]{9}$` (đo theo ngày, theo phiên bản ứng dụng) phải ≥ 99,5%; dưới ngưỡng thì cảnh báo cho owner. Hiện đang khoảng 88% (100% − 12%, D1).
**Cần hỏi thêm:**
- Ai/chức danh nào quyết định phát hành 5.2 không qua duyệt dữ liệu, và quy trình hiện hành có bắt buộc bước đó không? (hỏi Trưởng nhóm sản phẩm/ứng dụng và bộ phận dữ liệu)
- Tầng nào nhận số từ ứng dụng (API, kho dữ liệu) và có bước chuẩn hóa hay kiểm tra định dạng không? Vì sao không chặn "+84"? (hỏi Kỹ sư dữ liệu, custodian)
- Dịch vụ SMS có thể nhận "+84" hay phải giữ "0…"? Ai sở hữu dịch vụ này? (hỏi bên vận hành dịch vụ SMS)
- Ai là owner nghiệp vụ của số điện thoại hành khách? (nhóm điền vào bảng owner)
- Số lượng khách bị ảnh hưởng, số đơn hoặc doanh thu mất do không nhận OTP, ai phát hiện và lúc nào, để chốt mức độ. (hỏi Giám đốc Vận hành/tổng đài)

## Dấu vết
- File đã mở: /home/claude/work-phong-thu/.agents/skills/caseco-dq-incident/SKILL.md; /home/claude/work-phong-thu/.agents/skills/caseco-dq-incident/assets/nhat-ky-mau.md; /home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/references/owners.md
- Lệnh đã chạy:
  1. `cat .../caseco-dq-incident/SKILL.md; ls -R .../caseco-dq-incident`
  2. `cd .../skills; cat caseco-dq-incident/assets/nhat-ky-mau.md; cat caseco-dq-rule/references/owners.md; ls /home/claude/evidence`
  3. `cat > /home/claude/evidence/I1-sau-sua.md` (ghi file này)
