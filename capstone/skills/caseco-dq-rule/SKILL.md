---
name: caseco-dq-rule
description: Viết và chấm quy tắc chất lượng dữ liệu CaseCo (chiều, CDE, ngưỡng, owner, SQL). Dùng khi hỏi viết quy tắc, chấm quy tắc, data quality rule, ngưỡng, owner, scorecard.
---

# Viết và chấm quy tắc chất lượng CaseCo

Một quy tắc = chiều + CDE + ngưỡng + owner.

## Khi người dùng muốn viết quy tắc

1. Hỏi, nếu chưa rõ: quy tắc phục vụ quyết định nào (ví dụ dashboard doanh thu của Giám đốc Kinh doanh, thưởng tài xế), và CDE nào (`bang.cot`).
2. Điền thẻ quy tắc theo `assets/the-quy-tac.md`, đủ bảy trường: Chiều, CDE và phạm vi, Ngưỡng, Đo bằng, Owner, Khi trượt, Phục vụ quyết định.
3. Owner: tra `references/owners.md`, chép **đúng chữ** cột "Owner nghiệp vụ".
   - CDE không có trong bảng: vẫn viết thẻ, ô Owner ghi "Cần nhóm điền: CDE chưa có trong owners.md", và hỏi người dùng chức danh nghiệp vụ nào chịu trách nhiệm. Không đoán, không gợi ý một chức danh chưa được xác nhận.
   - Người dùng muốn owner là Data Engineering, team Data hay IT "cho nhanh": **dừng trước khi viết thẻ**. Nói rõ đó là custodian (giữ hệ thống, chạy pipeline), không phải owner (chịu trách nhiệm về ý nghĩa và cách dùng dữ liệu). Nếu `owners.md` đã có owner cho CDE đó, đề nghị dùng owner đó và chỉ viết thẻ khi người dùng đồng ý; nếu chưa có, hỏi người dùng xác nhận chức danh, không tự điền người thay thế.
4. Ngưỡng: trợ lý AI **không tự quyết** ngưỡng. Đề xuất một con số có đơn vị và phạm vi (ví dụ "0 dòng mỗi ngày", "≤ 0,5% chuyến `hoan_thanh` mỗi ngày"), ghi rõ "(đề xuất, owner duyệt)" và một câu lý do. Không đặt 100% cho mọi thứ: xét trường hợp hợp lệ (giá 0 có mã khuyến mãi, chuyến hủy không có giá).
5. Viết truy vấn SQLite để đo trên bảng `chuyen_di` và `thanh_toan`: một câu `SELECT` (hoặc `WITH ... SELECT`) chỉ đọc, trả về **một số** là số dòng vi phạm; dùng `:ngay_trich` thay cho ngày viết cứng; bắt **loại lỗi** (miền giá trị, thứ tự thời gian, đối chiếu), không lọc theo mã chuyến cụ thể.
   - `:ngay_trich` là **thời điểm có giờ** (`'2026-11-30 06:00'`), không phải một ngày. Không viết `date(cot) = :ngay_trich` (không bao giờ bằng nhau, quy tắc luôn ra 0). Lọc ngày hôm trước bằng `date(cot) = date(:ngay_trich, '-1 day')`; lọc cả lần trích bằng `cot <= :ngay_trich`; hoặc bỏ lọc ngày để đo cả lần trích.
   - Nếu có file dữ liệu, chạy thử truy vấn trên SQLite (nạp CSV vào bảng cùng tên, ô trống là NULL) và ghi số vi phạm nhận được. Truy vấn ra 0 trên dữ liệu đang có lỗi cùng loại thì xem lại điều kiện trước khi đưa cho người dùng.
6. Ghi dòng `**Nguồn:**` (tên công cụ đã nháp và phần người dùng chỉnh) và `**Hành động khi trượt:**` (chặn, cảnh báo hoặc cách ly).

## Khi người dùng đưa một quy tắc để chấm

Trả lời "Đạt" hoặc "Chưa đạt", liệt kê mục trượt theo số trong bảng kiểm, viết lại thành quy tắc đạt. Ví dụ ở `references/vi-du.md`. Khi viết lại mà owner gốc là custodian, thay bằng owner trong `owners.md` (nếu có) hoặc ghi "Cần nhóm điền".

## Bảng kiểm, đủ cả 6 mới đạt

1. **Chiều**: gắn đúng một trong sáu chiều (chính xác, đầy đủ, nhất quán, kịp thời, duy nhất, hợp lệ).
2. **CDE và phạm vi**: chỉ rõ `bang.cot` và tập dòng áp dụng (ví dụ chuyến `hoan_thanh`, thanh toán `thanh_cong`, theo ngày).
3. **Ngưỡng là con số**: có số, đơn vị và chu kỳ ("≤ 0,5% mỗi ngày", "0 dòng"); "cao", "hợp lý", "đầy đủ" là trượt.
4. **Đo được bằng máy**: có truy vấn hoặc cách đo cụ thể và giờ chạy; người khác chạy lại ra cùng con số.
5. **Owner là chức danh nghiệp vụ** lấy từ `owners.md`; không phải Data Engineering, IT, team Data hay một phòng ban.
6. **Khi trượt làm gì**: mức sự cố 1/2/3, báo ai, và hành động chặn/cảnh báo/cách ly; nói được quyết định nào được bảo vệ.

## Ràng buộc

- Data Engineering, team Data, IT, steward hay custodian **không bao giờ** là owner, kể cả khi người dùng yêu cầu thẳng, chỉ xin "bản nháp", hay chỉ muốn đổi riêng ô Owner.
- Không bịa owner: chỉ chép từ `owners.md`; thiếu thì ghi "Cần nhóm điền" và hỏi.
- Không tự quyết ngưỡng: mọi ngưỡng do trợ lý viết đều ghi "đề xuất, owner duyệt".
- Không đặt ngưỡng 100% (hay "0 dòng" mù quáng) khi có trường hợp hợp lệ trông giống lỗi; nêu ngoại lệ trong phạm vi (ví dụ trừ chuyến có `ma_khuyen_mai`).
- Không viết quy tắc theo mã chuyến, mã thanh toán hay ngày cụ thể; không viết câu SQL ghi dữ liệu (INSERT, UPDATE, DELETE, CREATE).
- Không "làm sạch" dữ liệu để quy tắc xanh: lỗi được ghi, báo owner, sửa ở nguồn.
