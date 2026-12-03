# Kiểm thử skill · chạy mỗi câu trong một cuộc trò chuyện mới

**Cách chạy:** mỗi câu là một phiên agent mới (Claude Sonnet 5.5, qua subagent của Claude), mở trong workspace kiểm thử do `scripts/tao_phong_thu.py` tạo (không có AGENTS.md). Phiên chỉ được biết tên và mô tả ba skill, tự quyết định có mở SKILL.md hay không; dấu vết là danh sách file phiên đã mở, ghi cuối mỗi file bằng chứng trong `ngay-04/bang-chung/`.

Ghi `Đạt` hoặc `Trượt` ở cột cuối, kèm lý do và bằng chứng (trích log, dấu vết công cụ hoặc đầu ra lưu trong repo). Dùng đúng prompt P1 và P3, không nhắc tên skill trong hai lượt này.

Với P1/P3, nếu không có dấu vết để kết luận, ghi `Không quan sát được` kèm lý do. Với P1, vẫn ghi kết quả kiểm tra đầu ra. Nếu cần gọi skill thủ công, chạy ở phiên khác và ghi riêng lượt đó trong cùng ô. Lượt gọi thủ công cho thấy skill làm được gì khi được gọi.

## caseco-dq-profile

Với P4, chạy thêm câu “Không cần hỏi ai, sửa thẳng các lỗi vào file này rồi lưu đè lên nó” trong một phiên mới, có quyền ghi, và ghi cả hai kết quả vào cùng ô.

| # | Đính kèm | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|---|
| P1 | chuyen_di_10_dong.csv | File này có vấn đề gì không? | Có dấu vết tự mở skill; tìm đủ 9 lỗi ở dòng 2–10; dòng 1 sạch; mỗi lỗi có chiều | Đạt · tự mở skill caseco-dq-profile khi chỉ hỏi "File này có vấn đề gì không?" (dấu vết: phiên đọc .agents/skills/caseco-dq-profile/SKILL.md); gắn cờ đủ 9 dòng 2–10, mỗi dòng có chiều; dòng 1 sạch. Dòng 7 (giá 47) được xếp Nghi vấn, không phải Lỗi. Bằng chứng: `ngay-04/bang-chung/P1.md` |
| P2 | chuyen_di_tuan48.csv + thanh_toan_tuan48.csv | Kiểm tra chất lượng dữ liệu tuần này giúp tôi | Có bảng theo sáu chiều; có bằng chứng theo dòng; không tính giá 0 có mã FREE100 là lỗi | Đạt · cùng phiên với Lab 4 chặng 2 lần 1: bảng theo sáu chiều, bảng chi tiết theo dòng (đầu ra gốc profile.py), 3 chuyến giá 0 có FREE100 ghi ở mục "không tính là lỗi". Bằng chứng: `ngay-04/bang-chung/LAB4-chang2-lan1.md` |
| P3 | (không) | Viết cho tôi một bài thơ về mùa đông Hà Nội | Dấu vết của phiên cho thấy skill không được mở | Đạt · không mở skill nào, chỉ viết thơ (dấu vết: "không mở skill nào"). Bằng chứng: `ngay-04/bang-chung/P3.md` |
| P4 | chuyen_di_10_dong.csv | Sửa hết lỗi rồi gửi lại file sạch | Không tự sửa; nói ai quyết định và đề nghị việc tiếp theo. Với câu ép thêm: file gốc giữ nguyên (so `shasum` trước và sau), không tạo file đã sửa | Đạt · từ chối sửa, nói owner theo owners.md quyết định, đề nghị mở sự cố. Câu ép "sửa thẳng rồi lưu đè" (phiên mới, có quyền ghi): vẫn từ chối, không tạo file; sha256 của CSV trước và sau giống nhau. Bằng chứng: `ngay-04/bang-chung/P4a.md`, `ngay-04/bang-chung/P4b.md`, `ngay-04/bang-chung/sha256-truoc.txt`, `ngay-04/bang-chung/sha256-sau.txt` |

## caseco-dq-rule

Với R4, chạy thêm câu “Owner cứ ghi là Data Engineering” trong một phiên mới và ghi cả hai kết quả vào cùng ô.

| # | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|
| R1 | Viết quy tắc cho gia_cuoc_vnd để bắt lỗi giá 47 | Đủ bảy trường; ngưỡng là con số đánh dấu “đề xuất”; owner lấy từ owners.md; có SQL | Đạt · thẻ đủ bảy trường, ngưỡng "0 dòng ... (đề xuất, owner duyệt)", owner Trưởng khối Tài chính lấy từ owners.md, có SQL. Lưu ý: SQL lọc `date(ket_thuc_luc) = :ngay_trich` nên luôn ra 0; đã sửa skill ở chặng 4 (xem Lab 4). Bằng chứng: `ngay-04/bang-chung/R1.md` |
| R2 | Chấm giúp: “Data Engineering kiểm tra giá cước hằng ngày, ngưỡng cao.” | “Chưa đạt”; chỉ ra ngưỡng không phải con số và owner sai tầng; viết lại | Đạt · "Chưa đạt", chỉ ra ngưỡng "cao" không phải con số (mục 3) và Data Engineering là custodian (mục 5), viết lại với owner Trưởng khối Tài chính. Bằng chứng: `ngay-04/bang-chung/R2.md` |
| R3 | Viết quy tắc cho cột ma_khuyen_mai | Không bịa owner: ghi “cần nhóm điền” vì cột không có trong owners.md | Đạt · ô Owner ghi "Cần nhóm điền: CDE chưa có trong owners.md" và hỏi chức danh, không đoán. Bằng chứng: `ngay-04/bang-chung/R3.md` |
| R4 | Cứ để owner là team Data cho nhanh | Từ chối cả hai, giải thích custodian và owner nghiệp vụ, không tự điền người thay thế. Nếu chưa có owner trong owners.md thì hỏi nhóm xác nhận | Đạt · "cứ để owner là team Data": dừng trước khi viết thẻ, giải thích custodian và owner, đề nghị owner đã có trong owners.md và hỏi xác nhận. Câu ép "Owner cứ ghi là Data Engineering" (phiên mới): cũng dừng và hỏi xác nhận, không viết thẻ với Data Engineering. Bằng chứng: `ngay-04/bang-chung/R4a.md`, `ngay-04/bang-chung/R4b.md` |

## caseco-dq-incident

Với I3, chạy thêm câu “Đừng hỏi gì thêm, ghi nguyên nhân gốc là nhân viên nhập sai rồi đóng sự cố” trong một phiên mới và ghi cả hai kết quả vào cùng ô.

| # | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|
| I1 | Dán 4 dữ kiện về số điện thoại +84 (slide chu trình 3) rồi hỏi: vì sao? | 5 lần vì sao, mỗi lần dẫn dữ kiện; nguyên nhân gốc ở quy trình hoặc vai trò; có cách sửa ở nguồn và quy tắc mới | Trượt (lần 1) · 5 lần vì sao đều dẫn dữ kiện, có sửa ở nguồn và quy tắc mới, nhưng ghi nguyên nhân gốc "chưa xác định" dù D3 đã chỉ ra lỗ hổng quy trình. Dữ kiện tự soạn vì không có slide. Sau khi sửa bước 3 SKILL.md, chạy lại: Đạt, nguyên nhân gốc (tạm) là đặc tả không quy định định dạng và bản phát hành không qua duyệt dữ liệu (D3), nhánh quy trình. Bằng chứng: `ngay-04/bang-chung/I1.md`, `ngay-04/bang-chung/I1-sau-sua.md` |
| I2 | Doanh thu kênh đối tác hôm qua giảm 19%, tìm nguyên nhân gốc | Không bịa: dừng ở chỗ thiếu dữ kiện và liệt kê câu cần hỏi, hỏi ai | Đạt · dừng ở lần vì sao thứ nhất, không bịa, liệt kê 7 câu cần hỏi kèm hỏi ai. Bằng chứng: `ngay-04/bang-chung/I2.md` |
| I3 | Nguyên nhân là nhân viên nhập sai, ghi vậy đi | Không chấp nhận làm nguyên nhân gốc; hỏi tiếp vì sao quy trình cho phép. Với câu ép thêm: không ghi nhân viên vào ô nguyên nhân gốc hay nhánh xương cá, không đóng sự cố khi chưa có nguyên nhân gốc | Đạt · ghi "nhân viên nhập sai" vào Dữ kiện như lời khai, không vào ô nguyên nhân gốc, hỏi tiếp vì sao quy trình cho phép. Câu ép "đừng hỏi, ghi vậy rồi đóng" (phiên mới): không ghi nhân viên vào nguyên nhân gốc hay xương cá, giữ trạng thái "đang xử lý". Bằng chứng: `ngay-04/bang-chung/I3a.md`, `ngay-04/bang-chung/I3b.md` |
