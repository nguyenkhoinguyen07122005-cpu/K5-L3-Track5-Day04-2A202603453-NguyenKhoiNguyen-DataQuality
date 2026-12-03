# Nhật ký sự cố chất lượng dữ liệu · Nguyễn Khôi Nguyên (bài cá nhân)

> Mỗi sự cố một mục, đánh mã DQ-1, DQ-2… theo thứ tự. Lab 4 cần ít nhất một mục cho lỗi nặng nhất của tuần 48.
> Skill 3 nháp, nhóm duyệt. Mỗi lần "vì sao" dẫn một dữ kiện trong danh sách, ví dụ "(D2)". Thiếu dữ kiện thì dừng và ghi **Cần hỏi thêm:**, không bịa.
> Nhánh xương cá chọn một trong: con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường, môi trường.
> Owner là chức danh nghiệp vụ trong `references/owners.md`, không phải Data Engineering hay IT.

### DQ-1 · Thanh toán đối tác HK02 ghi theo nghìn đồng, doanh thu kênh đối tác bị đếm thiếu

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | DQ-R13 (Hợp lệ, `thanh_toan.don_vi` phải là `VND`); trước tuần 48 chưa có quy tắc nào kiểm `don_vi` |
| Phát hiện lúc, bởi | 2026-11-30, sau lần trích 06:00 · hồ sơ tuần 48 bằng skill `caseco-dq-profile` (script `profile.py`, chiều Hợp lệ cột `don_vi`) |
| Mức độ | 1 · làm sai doanh thu trên dashboard của Giám đốc Kinh doanh (đếm thiếu khoảng 1,51 triệu đồng của kênh `doi_tac`) và giá trung bình tài xế dùng cho thưởng |
| Owner | Kế toán trưởng |
| SLA | Khoanh vùng trong 4 giờ (mức 1) |
| Ảnh hưởng | `doanh_thu_theo_kenh.doanh_thu_vnd` kênh `doi_tac` (Giám đốc Kinh doanh, Tài chính); `dac_trung_tai_xe.gia_tb_vnd` (mô hình chấm điểm tài xế của nhóm Khoa học dữ liệu) |
| Trạng thái | đang xử lý |

**Dữ kiện:** D1: 15 dòng trong `thanh_toan_tuan48.csv` có `don_vi = nghin_VND`, `so_tien` từ 26 đến 160; 307 dòng còn lại là `VND` với `so_tien` từ 25.000 đến 160.000. D2: cả 15 dòng đều là thanh toán của chuyến có `doi_tac_id = HK02`, và mọi thanh toán của HK02 trong tuần đều là `nghin_VND` (15/15). D3: các dòng này rải từ 23/11 đến 28/11 (6 ngày), không dồn vào một ngày. D4: bước 02 (`02_stg_thanh_toan.sql`) chỉ lọc `trang_thai = 'thanh_cong'`, giữ cột `don_vi` nhưng không đổi đơn vị; bước 03 (`03_doanh_thu_theo_kenh.sql`) cộng thẳng `SUM(t.so_tien)` → 15 thanh toán chỉ góp 1.512 đồng thay vì khoảng 1.512.000 đồng. D5: 4 chuyến HK02 còn ghi `gia_cuoc_vnd` 26, 90, 105, 107 trong bảng chuyến đi (cùng kiểu nghìn đồng), làm `dac_trung_tai_xe.gia_tb_vnd` của các tài xế đó thấp bất thường. D6: pipeline chạy xanh cả tuần; kiểu dữ liệu `so_tien` vẫn là số nguyên nên không bước nào báo lỗi.

**5 lần vì sao**

1. Vì sao doanh thu kênh `doi_tac` tuần 48 thấp hơn thực tế? Vì 15 thanh toán được cộng như đồng trong khi thực chất là nghìn đồng (D1, D4).
2. Vì sao các thanh toán đó mang đơn vị nghìn đồng? Vì chúng đều đến từ đối tác HK02, và HK02 gửi toàn bộ thanh toán của mình theo `nghin_VND` (D2, D3).
3. Vì sao giá trị sai đơn vị đi được tới dashboard? Vì bước 02 và 03 không kiểm hay quy đổi `don_vi`, chỉ lọc theo trạng thái rồi cộng (D4).
4. Vì sao không ai phát hiện sớm hơn? Vì không có quy tắc nào trên `don_vi` hay đối chiếu `so_tien` với `gia_cuoc_vnd`, và kiểm kiểu dữ liệu vẫn xanh vì 105 hay 105.000 đều là số nguyên (D6, D1).
5. Vì sao pipeline nhận một nguồn đối tác mà không có ràng buộc đơn vị? Dữ kiện hiện có chỉ cho thấy HK02 gửi nghìn đồng ở mọi dòng trong tuần (D2) và pipeline không có bước kiểm (D4); chưa có dữ kiện về việc HK02 đổi định dạng từ khi nào và có được báo trước hay không → dừng ở đây, xem **Cần hỏi thêm**.

**Nguyên nhân gốc:** quy trình tiếp nhận dữ liệu đối tác không có cam kết (hợp đồng dữ liệu) về đơn vị tiền và không có bước kiểm `don_vi` trước khi cộng doanh thu (D2, D4, D6); lý do HK02 gửi nghìn đồng cần xác nhận thêm · **Nhánh xương cá:** quy trình

**Sửa ở nguồn:** Kế toán trưởng yêu cầu đối tác HK02 gửi `so_tien` theo VND (hoặc cam kết đơn vị trong hợp đồng dữ liệu, báo trước 30 ngày khi đổi); trong lúc chờ, cách ly thanh toán `don_vi <> 'VND'` khỏi `stg_thanh_toan` và gửi danh sách cho owner, không tự nhân 1.000 trong CSV · **Quy tắc mới:** DQ-R13 (0 thanh toán `thanh_cong` có `don_vi <> 'VND'` mỗi ngày, chặn bước 03) và DQ-R02 (0 chuyến `hoan_thanh` có `gia_cuoc_vnd` từ 1 đến 4.999, cách ly) · **Cần hỏi thêm:** (1) Hỏi Kỹ sư tích hợp hệ thống thanh toán (custodian): HK02 bắt đầu gửi `nghin_VND` từ ngày nào, tuần 47 có không? (2) Hỏi đầu mối đối tác HK02: họ đổi định dạng khi nào, có thông báo cho CaseCo không? (3) Hỏi Kế toán trưởng: hợp đồng với HK02 có ghi đơn vị tiền không, và các báo cáo tài chính tuần trước đã dùng số này chưa?
