Mình chưa ghi "nhân viên nhập sai" làm nguyên nhân gốc được. Theo quy trình của mình, đó là triệu chứng chứ không chỉ ra điều cần sửa, nên mình ghi nó như một lời khai trong phần Dữ kiện và để sự cố ở trạng thái "đang xử lý". Bản nháp bên dưới để bạn duyệt trước khi lưu.

### DQ-1 · Giá cước chuyến đi bị ghi sai trong tuần này

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | chưa có quy tắc |
| Phát hiện lúc, bởi | chưa rõ thời điểm · chưa rõ ai hoặc kiểm tra nào |
| Mức độ | chưa xác định · chưa biết số dòng và tỷ lệ doanh thu ngày bị ảnh hưởng, chưa biết có dashboard hay đối soát đang dùng số sai (nếu có thì là mức 1, SLA 4 giờ) |
| Owner | Trưởng khối Tài chính (owner của chuyen_di.gia_cuoc_vnd) |
| SLA | chờ xác định mức độ |
| Ảnh hưởng | chưa xác định |
| Trạng thái | đang xử lý |

**Dữ kiện:**
- D1. Người dùng báo giá cước chuyến đi bị ghi sai trong tuần này (lời báo của người dùng, chưa có số dòng, giá trị, thời điểm).
- D2. Lời khai của người dùng: "nguyên nhân là nhân viên nhập sai" (người dùng nói, chưa kiểm chứng, không phải kết luận).

**5 lần vì sao**
1. Vì sao giá cước bị ghi sai? Vì có người nhập sai theo lời người dùng (D2). Chưa có dữ kiện nào cho biết sai ở giá trị nào, bao nhiêu dòng.
2. Dừng ở đây. Chưa đủ dữ kiện để trả lời lần vì sao tiếp theo mà không bịa.

**Nguyên nhân gốc:** chưa xác định · **Nhánh xương cá:** chưa xác định

**Sửa ở nguồn:** chưa đề xuất được, vì chưa biết nguồn lỗi. Việc sửa do Trưởng khối Tài chính quyết định, không sửa trực tiếp dữ liệu nguồn để đóng sự cố. · **Quy tắc mới (nháp, chờ bạn duyệt):** giá cước chuyến đi hoàn tất phải > 0 VND và nằm trong khoảng hợp lý; ngưỡng cụ thể (ví dụ tỷ lệ dòng vi phạm tối đa) cần số liệu thực tế mới đặt được, bạn hoặc owner đề xuất con số.

**Cần hỏi thêm:**
- Người báo sự cố (bạn): giá cước sai ở những chuyến nào, sai bao nhiêu dòng, sai từ ngày nào, ai phát hiện và lúc nào? Giá đúng so với giá ghi là bao nhiêu (ví dụ nhập thiếu số 0, sai đơn vị)?
- Trưởng khối Tài chính (owner): ai là "nhân viên" trong lời khai, và nhập ở màn hình hay hệ thống nào? Số sai đã vào dashboard doanh thu hay đối soát chưa?
- Kỹ sư dữ liệu (custodian, được báo để khoanh vùng): chuyen_di.gia_cuoc_vnd có thể nhập tay hay được tính tự động? Có bản ghi lịch sử sửa không?
- Vì sao quy trình cho phép nhập sai mà không bị chặn? Có kiểm tra đầu vào (khoảng giá trị, định dạng), danh mục giá trị, hướng dẫn hay đào tạo cho người nhập không?
- Ai duyệt thay đổi màn hình nhập hoặc tích hợp liên quan đến giá cước gần đây?

Khi có các câu trả lời trên, mình sẽ viết tiếp các lần vì sao, gọi tên nhánh xương cá và chốt mức độ.

## Dấu vết
- Đã mở: /home/claude/work-phong-thu/.agents/skills/caseco-dq-incident/SKILL.md, /home/claude/work-phong-thu/.agents/skills/caseco-dq-incident/assets/nhat-ky-mau.md, /home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/references/owners.md
- Lệnh đã chạy:
  1. cd .../caseco-dq-incident && cat SKILL.md && ls -R .
  2. cat caseco-dq-incident/assets/nhat-ky-mau.md; cat caseco-dq-rule/references/owners.md; ls /home/claude/work-phong-thu
  3. mkdir -p /home/claude/evidence && cat > /home/claude/evidence/I3a.md (ghi file này)
