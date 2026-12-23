# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo (vnu.jar chạy trên máy) |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi (css-validator.jar chạy trên máy) |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng 336 px (gồm đệm và viền); đệm 20 px mỗi cạnh; viền 1 px; nội dung rộng 294 px |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | 378 px (336 + 40 đệm + 2 viền); có cuộn ngang (trang rộng 398 px trên khung 390 px) |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép ngoài trên 13 px và mép ngoài phải 13 px (12 px + 1 px viền) |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn định vị theo trang: cách mép trên trang 12 px, mép phải 12 px; lúc mới mở bị phần đầu trang che |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Phần đầu trang vẫn ở mép trên (top = 0); không thẻ nào đè lên |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | 	Nhãn: 6,57:1; giá bán: 6,57:1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn: Quicksand; câu mô tả: Noto Sans |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | 390 px: không cuộn ngang; 1280 px: không cuộn ngang |
