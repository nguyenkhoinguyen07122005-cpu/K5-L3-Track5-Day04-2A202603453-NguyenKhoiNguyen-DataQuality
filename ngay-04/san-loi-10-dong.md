# Phiếu săn lỗi · 10 dòng · Chu trình 1 · Nguyễn Khôi Nguyên (bài cá nhân)

> File: `du-lieu/chuyen_di_10_dong.csv`. Làm theo cặp trong 8 phút, rồi đổi phiếu với cặp bên cạnh để chấm chéo.
> Mỗi dòng ghi đúng một trong ba chữ: **Lỗi** (chắc chắn sai theo một quy tắc đã biết), **Nghi vấn** (bất thường, cần nghiệp vụ xác nhận), **Sạch**.
> Dòng Lỗi hoặc Nghi vấn ghi một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ. Bằng chứng là cột và giá trị cụ thể, không viết "trông lạ".
> Cột "Phe thấy đau nhất" ghi Marketing, Tài chính hoặc Data Science: lỗi này làm hỏng quyết định của ai.

| Dòng | Chuyến | Lỗi hay nghi vấn | Chiều | Bằng chứng | Phe thấy đau nhất |
|---|---|---|---|---|---|
| 1 | CX1001 | Sạch | | Đủ cột; `kenh = ung_dung`; kết thúc 08:31 sau lúc đặt 08:02; giá 64000; ghi nhận 08:32, trễ 1 phút | |
| 2 | CX1002 | Lỗi | Đầy đủ | `gia_cuoc_vnd` trống ở chuyến `trang_thai = hoan_thanh` | Tài chính |
| 3 | CX1003 | Lỗi | Hợp lệ | `kenh = 'Doi tac'` ngoài miền {`ung_dung`, `doi_tac`, `doanh_nghiep`}; doanh thu bị tách thành kênh riêng | Marketing |
| 4 | CX1004 | Lỗi | Nhất quán | `ket_thuc_luc = 2026-11-22 08:05` trước `dat_luc = 2026-11-22 08:20` | Data Science |
| 5 | CX1005 | Lỗi | Kịp thời | `ghi_nhan_luc = 2026-11-25 10:15`, trễ khoảng 73 giờ so với `ket_thuc_luc = 2026-11-22 09:01` | Tài chính |
| 6 | CX1005 | Lỗi | Duy nhất | `chuyen_id = CX1005` lặp lại dòng 5 (cùng tài xế, giờ, giá 112000); chuyến bị tính hai lần | Tài chính |
| 7 | CX1007 | Nghi vấn | Chính xác | `gia_cuoc_vnd = 47` ở chuyến 22 phút kênh `doi_tac`; nhiều khả năng ghi theo nghìn đồng (47.000), cần Tài chính và đối tác xác nhận | Tài chính |
| 8 | CX1008 | Lỗi | Duy nhất | `tai_xe_id = TX0023-B` không đúng mẫu `TX` + 4 số; trùng tài xế `TX0023` ở dòng 2 (một người hai mã) | Data Science |
| 9 | CX1009 | Lỗi | Hợp lệ | `ket_thuc_luc = 2026-12-22 09:05` ở tương lai, sau `ghi_nhan_luc = 2026-11-22 09:06` (gõ nhầm tháng) | Data Science |
| 10 | CX1010 | Lỗi | Hợp lệ | `gia_cuoc_vnd = -45000` âm, ngoài miền giá trị ≥ 0 | Tài chính |

**Cặp chấm chéo là:** không có cặp (bài cá nhân); phiếu được đối chiếu với đầu ra P1 của skill `caseco-dq-profile` (`ngay-04/bang-chung/P1.md`)
**Một dòng hai cặp ghi khác nhau, và nhóm chốt thế nào:** dòng 7 (giá 47): tiêu chí P1 coi là lỗi, phiếu và skill ghi Nghi vấn. Chốt Nghi vấn chiều Chính xác vì chưa có xác nhận của Tài chính rằng giá ghi theo nghìn đồng
