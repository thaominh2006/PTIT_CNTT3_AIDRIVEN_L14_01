# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Đỗ Thảo Minh
- Lớp: HN-KS24-CNTT3

Mức AI: AI-0 (tự đọc, không hỏi AI). Bài này chỉ đọc và viết, không cần dựng repo.

**Trong thư mục này:** `pr-1-description.md` (việc tiệm nhờ, lời giao, lời báo của agent), `pr-1.diff` (diff của PR 1), `pr-1-files/` (ba tệp của PR 1 bản đầy đủ, mở trong trình soạn thảo để xem số dòng), `AGENTS.md` (quy ước của dự án), `main-files/src/utils/` (hàm tiện ích có sẵn trên `main`), `check-sheet.js` (công cụ kiểm hình thức phiếu).

## Phần A. Checklist năm mục

Cột "Kết luận" ghi đúng `Đạt` hoặc `Có góp ý`.
Dòng `Có góp ý`: cột "File:dòng" ghi dạng `src/routes/customers.js:24` (số dòng trong `pr-1-files/`); cột "Điều bị trái" chép câu của `AGENTS.md` hoặc của lời giao mà PR làm trái; cột "Sai gì" viết một câu.
Dòng `Đạt`: cột "Sai gì" ghi một câu vì sao đạt (ví dụ "chỉ thêm đúng route được giao"); hai cột giữa để `-`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | Chỉ thêm hàm xử lý, route GET /customers và một tệp test mới như được giao; route cũ và test cũ giữ nguyên. |
| Xử lý lỗi | Có góp ý | src/routes/customers.js:28 | không đổi lỗi thành mảng rỗng hay `null` | Câu truy vấn hỏng thì catch trả 200 kèm mảng rỗng, quầy tưởng chưa có khách nên tạo trùng, còn log không ghi gì. |
| Bảo mật | Có góp ý | src/routes/customers.js:24 | không nối chuỗi người gõ vào câu SQL | q và phone được nối thẳng vào câu SQL, nên gõ dấu nháy đơn là hỏng câu lệnh hoặc chèn được điều kiện để lấy hết danh sách khách. |
| Trùng lặp | Có góp ý | src/routes/customers.js:13 | trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | Viết mới normalizePhoneNumber() trong khi src/utils/phone.js đã có normalizePhone(), và bản mới còn thiếu bước đổi +84 thành 0. |
| Quy ước | Có góp ý | src/routes/customers.js:21 | Số điện thoại chuẩn hóa bằng `normalizePhone()` | Số khách gõ không đi qua normalizePhone(), nên gõ đủ số dạng +84 thì không ra khách dù khách có trong dữ liệu. |

## Phần B. Câu nào trong lời báo của agent cần kiểm

Chọn hai câu trong mục "Lời báo của agent" của `pr-1-description.md` mà em chưa tin. Mỗi câu ghi lệnh em sẽ chạy để kiểm (trong dấu backtick, ví dụ `node scripts/try-api.js GET "/customers?q=Lan"`) và điều em đoán sẽ thấy. Bài này không bắt chạy lệnh.

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q=O'Brien"` | Trả 200 và [] thay vì 500, vì lỗi cú pháp SQL bị catch nuốt; máy chủ không sập nhưng lỗi bị giấu. |
| Tìm theo tên hoặc số điện thoại, có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch). | `node scripts/try-api.js GET "/customers?q=%2B84900000103"` | Trả 200 và [] dù chị Hoa có số 0900000103, vì hàm mới không đổi +84 thành 0. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): No
- Lý do (một câu): Ô tìm khách bị chèn SQL làm lộ danh sách khách, lỗi truy vấn bị giấu thành "không có khách" và số +84 mà tiệm cần thì không tìm ra, nên phải sửa rồi review lại.

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js checklist-sheet.md`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã, mở `pr-1-files/` thấy đúng chỗ đó.
- [ ] Cột "Điều bị trái" là câu có thật trong `AGENTS.md` hoặc lời giao, không phải ý của em.
- [ ] Còn mục `Bảo mật` là `Có góp ý` thì kết luận không thể là `Yes`.