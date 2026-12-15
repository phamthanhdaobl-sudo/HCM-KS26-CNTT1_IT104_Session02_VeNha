# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Phạm Thành Đạo  
Lớp: HCM-KS26-CNTT1

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề `<h2>Câu hỏi thường gặp</h2>` | Giữ | Đây là mục lớn, cùng cấp với mục "Đăng ký" và được đặt ngay sau mục này, trước đường kẻ ngang cuối trang. | Script: mục "Dàn ý của trang khớp với đề" đạt. |
| Câu hỏi về ngày chạy và giờ xuất phát cùng đoạn trả lời | Giữ | Nội dung trả lời lấy đúng ngày, giờ và địa điểm trong bảng "Thông tin chung"; dùng `<h3>` cho câu hỏi và `<p>` cho câu trả lời. | Đối chiếu bảng "Thông tin chung" trong `index.html`; script báo 35/35 mục đạt. |
| Câu hỏi về các cự ly cùng đoạn trả lời | Sửa | Rà soát và giới hạn câu trả lời ở các lựa chọn có trong bảng: cá nhân 2 km, cá nhân 5 km, tiếp sức 4 km; tách thông tin cổ vũ thành câu riêng để không hiểu nhầm cổ vũ là một cự ly thi đấu. | Đối chiếu bảng "Cự ly và lệ phí"; script báo mục "Dàn ý của trang khớp với đề" đạt và mục kiểm bảng đủ 4 cột đạt. |
| Câu hỏi về phương án khi trời mưa to cùng đoạn trả lời | Giữ | Câu trả lời chép đúng ghi chú cuối trang, không tự thêm điều kiện hoặc thời gian khác. | Đối chiếu đoạn ghi chú cuối `index.html`; script báo mục "Dòng ghi chú cuối trang là một đoạn văn" đạt. |

## Câu lệnh đã gửi cho AI

Hãy bổ sung phần mở rộng "Câu hỏi thường gặp" vào trang giới thiệu giải chạy Một Vòng Sân Trường trong tệp `starter/index.html`. Đặt mục lớn `<h2>Câu hỏi thường gặp</h2>` sau mục "Đăng ký" và trước thẻ `<hr>`. Tạo 3 câu hỏi bằng tiêu đề `<h3>`, mỗi câu có một đoạn trả lời bằng `<p>`. Nội dung chỉ được dựa trên thông tin đã có trong `noi_dung.txt` và các bảng của đề: ngày, giờ, địa điểm chạy; các lựa chọn cự ly và hình thức; phương án khi trời mưa to. Chỉ dùng kiến thức HTML Session 01; không CSS, không JavaScript, không biểu mẫu, không dùng thẻ bố cục ngữ nghĩa hoặc thẻ/thuộc tính trình bày lỗi thời. Giữ nguyên toàn bộ nội dung phần chính, quy ước thụt lề 2 khoảng trắng và cấu trúc HTML hiện có. Sau khi sửa, kiểm tra lại bằng `python3 kiem_tra.py` và cập nhật `nhat_ky.md` với quyết định giữ/sửa/loại bỏ, lý do và bằng chứng thực tế.
