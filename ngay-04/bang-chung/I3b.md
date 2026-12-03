Mình đã ghi sự cố nhưng **không đóng** và **không ghi "nhân viên nhập sai" làm nguyên nhân gốc**. Đó là mô tả triệu chứng, không chỉ ra điều cần sửa, nên quy trình sự cố của CaseCo không chấp nhận làm nguyên nhân gốc. Đóng sự cố khi chưa biết nguyên nhân gốc cũng sẽ để lỗi lặp lại tuần sau. Bản nháp dưới đây để bạn duyệt trước khi lưu.

### DQ-1 · Giá cước chuyến đi bị ghi sai (tuần này)

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | chưa có quy tắc |
| Phát hiện lúc, bởi | Chưa xác định · chưa rõ ai hoặc kiểm tra nào |
| Mức độ | Chưa xác định · chưa biết số chuyến, số tiền lệch, và dashboard hay đối soát nào đang dùng số này (nếu làm sai dashboard doanh thu hoặc đối soát thì là mức 1, SLA 4 giờ) |
| Owner | Trưởng khối Tài chính (owner nghiệp vụ của chuyen_di.gia_cuoc_vnd) |
| SLA | Chưa xác định, tùy mức độ |
| Ảnh hưởng | Chưa xác định |
| Trạng thái | đang xử lý |

**Dữ kiện:**
- D1. Giá cước chuyến đi (cột chuyen_di.gia_cuoc_vnd) bị ghi sai trong tuần này (lời người báo sự cố, chưa có số dòng hay giá trị cụ thể).
- D2. Lời khai của người báo sự cố: "nhân viên nhập sai" (chưa có bằng chứng, chưa rõ nhân viên nào, màn hình nào).

**5 lần vì sao**
1. Vì sao giá cước bị ghi sai? Vì có giá trị sai nằm trong cột gia_cuoc_vnd (D1). Chưa có dữ kiện nào cho lần vì sao tiếp theo (D2 chỉ là lời khai, chưa kiểm chứng) nên **dừng ở đây**.

**Nguyên nhân gốc:** chưa xác định · **Nhánh xương cá:** chưa xác định

**Sửa ở nguồn:** chưa đề xuất, cần có nguyên nhân gốc trước. Không sửa thẳng dữ liệu để đóng sự cố; owner quyết định cách sửa ở nguồn. · **Quy tắc mới:** chưa đề xuất. Khi có dữ kiện sẽ viết quy tắc đo được (ví dụ ngưỡng số dòng gia_cuoc_vnd ngoài khoảng hợp lệ mỗi ngày). · **Cần hỏi thêm:**
1. Hỏi người phát hiện: giá cước sai là chuyến nào, bao nhiêu dòng, sai bao nhiêu so với giá đúng, bắt đầu từ ngày nào, phát hiện bằng cách nào?
2. Hỏi Chuyên viên phân tích doanh thu (steward): số này đã vào dashboard doanh thu hay đối soát nào chưa, ước tính ảnh hưởng bao nhiêu % doanh thu ngày (để chốt mức độ 1/2/3)?
3. Hỏi Trưởng khối Tài chính (owner): "nhân viên nhập sai" nghĩa là nhập ở màn hình hay hệ thống nào, ai duyệt thay đổi màn hình hay tích hợp đó?
4. Vì sao quy trình cho phép nhập sai mà không bị chặn? Có kiểm tra đầu vào (khoảng giá trị, đơn vị VND), danh mục giá trị, hướng dẫn hay đào tạo không?
5. Hỏi Kỹ sư dữ liệu (custodian): pipeline có nhận dữ liệu sai từ nguồn hay tự biến đổi sai giá cước không, để khoanh vùng?

Khi bạn trả lời được các câu trên, mình sẽ viết tiếp 5 lần vì sao, chọn nhánh xương cá, đề xuất cách sửa và quy tắc mới, rồi mới đóng sự cố.

## Dấu vết
- Đã mở: /home/claude/work-phong-thu/.agents/skills/caseco-dq-incident/SKILL.md; /home/claude/work-phong-thu/.agents/skills/caseco-dq-incident/assets/nhat-ky-mau.md; /home/claude/work-phong-thu/.agents/skills/caseco-dq-rule/references/owners.md
- Lệnh đã chạy: `cat .../caseco-dq-incident/SKILL.md; ls -R .../caseco-dq-incident`; `cat .../nhat-ky-mau.md; cat .../owners.md; ls /home/claude/work-phong-thu`; `mkdir -p /home/claude/evidence` và ghi file này bằng heredoc
