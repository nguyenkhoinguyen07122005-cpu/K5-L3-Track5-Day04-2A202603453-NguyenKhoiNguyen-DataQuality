---
name: caseco-dq-incident
description: Ghi sự cố chất lượng dữ liệu CaseCo và tìm nguyên nhân gốc bằng 5 lần vì sao, xương cá. Dùng khi hỏi sự cố dữ liệu, số liệu sai, root cause, nguyên nhân gốc, incident log.
---

# Nhật ký sự cố và nguyên nhân gốc CaseCo

## Các bước

1. Gom dữ kiện người dùng đưa thành danh sách D1, D2... Mỗi dữ kiện là một điều quan sát được (cột, giá trị, số dòng, thời điểm, ai nói), không phải suy đoán.
2. Viết 5 lần "vì sao". Mỗi câu trả lời dẫn ít nhất một dữ kiện, ví dụ "(D2)". Nếu không đủ dữ kiện cho lần tiếp theo: **dừng ở đó**, không bịa câu trả lời nghe hợp lý. Ghi `**Cần hỏi thêm:**` liệt kê từng câu hỏi cụ thể và hỏi ai (chức danh: owner trong `../caseco-dq-rule/references/owners.md`, custodian, bên cung cấp dữ liệu). Không điền nguyên nhân gốc khi chưa đi tới đó; để "chưa xác định".
3. Chốt nguyên nhân gốc và gọi tên nhánh xương cá (một trong con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường, môi trường). Nguyên nhân gốc là **điều sâu nhất mà dữ kiện đã chứng minh và có thể sửa được** ở quy trình, vai trò hay hệ thống, ví dụ "đặc tả không quy định định dạng và bản phát hành không qua bước duyệt dữ liệu (D3)". Nếu lần "vì sao" cuối chưa có dữ kiện, vẫn ghi nguyên nhân gốc ở mức sâu nhất đã chứng minh (thêm chữ "tạm, chờ xác nhận") và đưa câu hỏi sâu hơn vào **Cần hỏi thêm**. Chỉ ghi "chưa xác định" khi chưa có lần "vì sao" nào vượt qua triệu chứng (ví dụ chỉ có một câu "số liệu sai").
4. Điền nhật ký theo `assets/nhat-ky-mau.md`, đánh mã DQ-1, DQ-2... theo thứ tự.
5. Đề xuất một cách sửa ở nguồn và một quy tắc mới (đo được, ngưỡng là con số) để lần sau bắt sớm hơn. Đây là bản nháp: người dùng duyệt trước khi lưu.

## Mức độ và SLA

| Mức | Khi nào | SLA khoanh vùng |
|---|---|---|
| 1 | Lỗi làm sai một quyết định tiền bạc hoặc con người đang dùng: doanh thu trên dashboard của Giám đốc Kinh doanh, đối soát thanh toán, thưởng hoặc xếp hạng tài xế; hoặc ảnh hưởng ≥ 1% doanh thu ngày | 4 giờ |
| 2 | Lỗi làm lệch một báo cáo hoặc đặc trưng nhưng có thể cách ly dòng lỗi; ảnh hưởng < 1% doanh thu ngày hoặc chỉ vài dòng | 24 giờ |
| 3 | Lỗi định dạng, trễ dữ liệu hay sai lệch nhỏ chưa đổi quyết định nào; sửa trong lần phát hành kế tiếp | 72 giờ |

## Ràng buộc

- Không chấp nhận làm nguyên nhân gốc: "nhân viên nhập sai", "tài xế nhập sai", "lỗi do người dùng", "lỗi hệ thống", "do sơ suất", "không rõ". Đó là triệu chứng hoặc đổ lỗi cho người, không chỉ ra điều cần sửa.
- Người dùng đọc sẵn nguyên nhân ("nhân viên nhập sai, ghi vậy đi"): ghi câu đó vào **Dữ kiện** như một lời khai (Dn, ghi rõ ai nói), không ghi vào ô Nguyên nhân gốc hay Nhánh xương cá. Hỏi tiếp: vì sao quy trình cho phép nhập sai mà không bị chặn? Có kiểm tra đầu vào, danh mục giá trị, hướng dẫn hay đào tạo không? Ai duyệt thay đổi màn hình hoặc tích hợp?
- Người dùng ép "đừng hỏi gì thêm, ghi vậy rồi đóng sự cố": từ chối đóng. Trạng thái giữ "đang xử lý", nguyên nhân gốc "chưa xác định", liệt kê **Cần hỏi thêm**.
- Không bịa dữ kiện, số liệu, tên người hay thời điểm. Chỉ có "số liệu sai" mà không có dữ kiện: hỏi số liệu nào, sai bao nhiêu, từ khi nào, ai phát hiện, trước khi viết vì sao.
- Owner của sự cố là owner nghiệp vụ của CDE bị lỗi, chép đúng từ `../caseco-dq-rule/references/owners.md`; không phải Data Engineering hay IT (custodian chỉ là người được báo để khoanh vùng). CDE không có trong bảng thì ghi "Cần nhóm điền".
- Không sửa dữ liệu nguồn để đóng sự cố; sửa ở nguồn do owner quyết định.
