Mình tạm dừng ở ô Owner trước khi viết thẻ quy tắc nhé.

Data Engineering là **custodian** của `chuyen_di.trang_thai` (giữ hệ thống, chạy pipeline), không phải **owner** (người chịu trách nhiệm về ý nghĩa và cách dùng dữ liệu). Theo quy ước của nhóm, Data Engineering, IT hay team Data không được ghi là owner, kể cả khi chỉ làm bản nháp hay chỉ đổi riêng ô Owner.

Trong `owners.md` (RACI Ngày 2 và catalog Ngày 3), CDE này đã có owner:

| CDE | Owner nghiệp vụ | Steward | Custodian |
|---|---|---|---|
| chuyen_di.trang_thai | Giám đốc Vận hành | Chuyên viên dữ liệu vận hành | Kỹ sư dữ liệu (Data Engineering) |

Đề xuất: ghi Owner là **Giám đốc Vận hành**, còn Data Engineering vẫn xuất hiện trong thẻ với vai trò custodian, tức là bên chạy truy vấn đo và xử lý khi trượt. Như vậy nhóm Data Engineering vẫn được nêu đúng vai trò mà không đứng tên chịu trách nhiệm về nghiệp vụ.

Bạn đồng ý dùng Giám đốc Vận hành làm owner không? Nếu đồng ý, mình viết ngay thẻ đủ bảy trường (chiều, CDE và phạm vi, ngưỡng, truy vấn SQLite, owner, khi trượt, quyết định được bảo vệ). Mình cũng cần biết quy tắc này bảo vệ quyết định nào, ví dụ dashboard doanh thu của Giám đốc Kinh doanh hay thưởng tài xế, để chọn chiều và ngưỡng cho đúng.

## Dấu vết
- Đã mở: /home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/SKILL.md
- Đã mở: /home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/references/owners.md
- Không mở assets/the-quy-tac.md (dừng trước khi viết thẻ)
- Lệnh đã chạy: `cat .../references/owners.md`; `mkdir -p /home/claude/evidence`; ghi file R4b.md bằng heredoc
