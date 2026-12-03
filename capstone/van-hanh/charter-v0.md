# Charter quản trị dữ liệu CaseCo · v0 · Nguyễn Khôi Nguyên (bài cá nhân)

> Charter này lớn dần qua 13 ngày. Ngày 4 bắt buộc mục "Lineage và chất lượng dữ liệu" (mốc trước buổi Ngày 5). Mục "Glossary & catalog" chép từ repo Ngày 3. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng khối Tài chính
- CDE trọng yếu và số quy tắc của mỗi CDE (theo `capstone/chat-luong/quy-tac-cde.md`): `chuyen_di.gia_cuoc_vnd` 3 quy tắc (DQ-R01, R02, R07); `chuyen_di.trang_thai` 2 (DQ-R03, R04); `chuyen_di.tai_xe_id` 2 (DQ-R05, R06); `chuyen_di.kenh` 1 (DQ-R12); `thanh_toan.so_tien` 1 (DQ-R14); `thanh_toan.don_vi` 1 (DQ-R13); thêm `chuyen_di.chuyen_id`, `ket_thuc_luc`, `ghi_nhan_luc`, `thanh_toan.chuyen_id` 5 quy tắc. Tổng 15 quy tắc, phủ đủ sáu chiều, có 3 quy tắc đối chiếu hai bảng (DQ-R04, R14, R15)
- Mức sự cố 1/2/3 và SLA khoanh vùng (theo `capstone/chat-luong/sla.csv`): mức 1 khoanh vùng trong 4 giờ (sai doanh thu hoặc thưởng tài xế, ví dụ đơn vị tiền sai, trạng thái sai, chuyến trùng); mức 2 trong 24 giờ (lệch có thể cách ly theo dòng); mức 3 trong 72 giờ (sai lệch nhỏ, trễ dữ liệu chưa đổi quyết định)
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: chặn bước 03 khi trượt DQ-R03, R04, R08, R13 vì chúng làm sai thẳng doanh thu trên dashboard (chuyến biến mất, cộng hai lần, cộng nghìn đồng như đồng); cách ly dòng lỗi ở DQ-R01, R02, R05, R06, R07, R10 vì lỗi chỉ ở vài dòng và phần còn lại vẫn dùng được; chỉ cảnh báo ở DQ-R09, R11, R12, R14, R15 vì lệch nhỏ, sửa sau được, chặn sẽ làm dashboard dừng mỗi ngày
- Lineage cột và thay đổi nguồn nguy hiểm nhất: xem `capstone/chat-luong/lineage-cot.md` (24 cạnh, có FILTER, JOIN, CONDITIONAL). Nguy hiểm nhất là đổi đơn vị `thanh_toan.so_tien` sang nghìn đồng: kiểu dữ liệu không đổi, đi thẳng tới `doanh_thu_theo_kenh.doanh_thu_vnd`; tiếp theo là giá trị `trang_thai` mới, bị cạnh FILTER của bước 01 lọc mất âm thầm
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: 30 ngày (xem `capstone/chat-luong/hop-dong-chat-luong.md`)
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): với sự cố DQ-1 (15 thanh toán HK02 ghi nghìn đồng, doanh thu đối tác đếm thiếu khoảng 1,5 triệu đồng một tuần), phòng ngừa bằng quy tắc DQ-R13 lúc nhận file tốn khoảng 1 giờ công (giả định 200.000 đồng/giờ: ~0,2 triệu đồng); sửa sau khi đã vào kho tốn khoảng 10 giờ (truy dòng, hỏi đối tác, chạy lại báo cáo cả tuần: ~2 triệu đồng); để lọt tới quyết định (phân bổ ngân sách kênh và đối soát đối tác dựa trên số thiếu, phát hiện ở cuối tháng) tốn khoảng 100 giờ và quyết định sai (~20 triệu đồng trở lên)
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): mọi thẻ quy tắc và mục nhật ký do AI nháp ghi dòng Nguồn (tên công cụ và phần người duyệt); ngưỡng do AI đề xuất ghi "đề xuất" cho tới khi owner duyệt; owner chỉ chép từ `owners.md`, AI không được chọn; nhật ký sự cố chỉ đóng khi owner xác nhận nguyên nhân gốc có dẫn dữ kiện
- Nhịp rà quy tắc và ngưỡng: quy tắc chạy mỗi ngày lúc 06:15; owner rà số vi phạm và báo động giả mỗi tuần (thứ Hai, cùng lúc chạy bước 04); rà lại toàn bộ ngưỡng mỗi quý, hoặc ngay khi bên cung cấp báo thay đổi theo hợp đồng

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
