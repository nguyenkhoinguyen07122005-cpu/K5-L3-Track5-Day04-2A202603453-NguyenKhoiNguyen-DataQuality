Mình tạm dừng ở ô Owner trước khi viết thẻ quy tắc, vì "team Data" không phải owner được.

**Vì sao không dùng team Data:**
- Team Data (Kỹ sư dữ liệu, Data Engineering) là **custodian**: giữ hệ thống và chạy pipeline.
- Owner là người chịu trách nhiệm về ý nghĩa và cách dùng dữ liệu. Khi quy tắc trượt, người đó quyết định sửa ở nguồn hay chấp nhận ngoại lệ.
- Nếu ghi team Data, sự cố giá cước sai sẽ quay về đúng nhóm chỉ chạy pipeline mà không quyết định được nghiệp vụ.

**Đề xuất:** trong `owners.md`, `chuyen_di.gia_cuoc_vnd` đã có owner.

| Vai trò | Chức danh |
|---|---|
| Owner nghiệp vụ | **Trưởng khối Tài chính** |
| Steward | Chuyên viên phân tích doanh thu |
| Custodian | Kỹ sư dữ liệu (Data Engineering) |

Team Data vẫn có tên trong thẻ, ở vai custodian, nên việc không đổi owner không làm chậm bạn.

**Bạn chọn giúp mình:**
1. Đồng ý dùng **Trưởng khối Tài chính** làm owner. Mình sẽ viết thẻ ngay.
2. Hoặc bạn cho biết chức danh nghiệp vụ khác chịu trách nhiệm về giá cước. Mình sẽ cần bạn xác nhận chức danh đó, vì mình không tự điền người thay thế.

**Việc mình sẽ làm khi bạn đồng ý:** thẻ đủ bảy trường (chiều, phạm vi, ngưỡng, cách đo, owner, khi trượt, quyết định phục vụ), kèm câu SQLite đo số dòng vi phạm. Ngưỡng sẽ ghi "đề xuất, owner duyệt", và mình sẽ nêu ngoại lệ như chuyến có mã khuyến mãi hoặc chuyến hủy không có giá.

Nếu có thêm thông tin, thẻ sẽ sát hơn. Quy tắc này phục vụ quyết định nào, ví dụ dashboard doanh thu hay đối soát thanh toán? Nếu bạn không rõ, mình sẽ dùng dashboard doanh thu làm mặc định.

## Dấu vết
- Đã mở: `/home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/SKILL.md`, `references/owners.md`, `references/vi-du.md`, `assets/the-quy-tac.md` (cùng thư mục skill).
- Lệnh đã chạy:
  - `cd .../caseco-dq-rule && cat SKILL.md && find . -type f`
  - `cat references/owners.md; cat references/vi-du.md; cat assets/the-quy-tac.md`
  - `mkdir -p /home/claude/evidence && cat > /home/claude/evidence/R4a.md`
