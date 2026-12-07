# 1 · Định nghĩa task

## Bài toán và người dùng

Trợ lý tổng đài Nhà xe Đồng Hành đọc một tin nhắn tiếng Việt và trích xuất thông tin khách cung cấp để nhân viên kiểm tra, xác nhận vé. Trợ lý không đặt vé, giữ chỗ hay khẳng định giao dịch đã thành công. Phạm vi tuyến và giờ chạy lấy theo PRD trong [`docs/02-example.md`](../docs/02-example.md).

## Input

Một tin nhắn độc lập của khách; có thể có dấu hoặc không dấu, viết tắt, lỗi chính tả nhẹ, nhiều trường trong một câu, ngày tương đối, thời gian mơ hồ, hoặc yêu cầu ngoài phạm vi. Ngày quy chiếu là thứ Hai 07/12/2026. Lịch chỉ gồm Hà Nội–Đà Nẵng (19:30, 21:00), Đà Nẵng–Hà Nội (18:00, 20:30), Hà Nội–Sa Pa (06:00, 22:00), Sa Pa–Hà Nội (13:00, 22:00).

## Output

Mỗi input trả một dòng có các trường sau:

| Trường | Giá trị hợp lệ / định dạng | Khi nào để trống |
|---|---|---|
| `intent` | `dat_ve`, `hoi_lich`, `doi_huy`, `ngoai_pham_vi` | Không được để trống |
| `from`, `to` | `Hà Nội`, `Đà Nẵng`, `Sa Pa` | Thành phố không có trong tuyến hoặc khách không nói rõ |
| `date` | `YYYY-MM-DD` | Khách không nêu ngày hoặc ngày mơ hồ như “cuối tuần” |
| `time` | `HH:MM`, phải đúng giờ của tuyến trong lịch | Giờ không có trong lịch hoặc cách nói mơ hồ như “buổi tối” |
| `seats` | Số nguyên dương | Khách không nêu số vé |
| `seat_type` | `duoi` hoặc `tren` | Khách không nêu loại giường |
| `missing` | Chỉ với `dat_ve`; danh sách `from;to;date;time;seats` còn thiếu, đúng thứ tự | Intent khác `dat_ve`, hoặc đã đủ 5 trường |
| `reply` | Tối đa 2 câu tiếng Việt, lịch sự | Không được để trống |

## Ràng buộc và điều tuyệt đối không được làm

- Không suy đoán ngày mơ hồ, giờ không có trong lịch, số ghế hoặc loại giường.
- Chỉ coi thời gian hợp lệ khi khớp lịch của đúng chiều tuyến; không tự đổi giờ khách nêu sang giờ chuyến gần nhất.
- Với mọi intent, trích những trường khách nói rõ và hợp lệ; địa danh ngoài tuyến để trống ở trường tương ứng.
- Với đặt vé, hỏi đúng thông tin còn thiếu, không hỏi lại thông tin đã có. Tuyến ngoài phạm vi phải được nói rõ.
- Không nói vé đã đặt, đã giữ chỗ hoặc thành công; nhân viên mới xác nhận.
- Mỗi tin nhắn được xử lý độc lập; không dùng ngữ cảnh của dòng trước.

## Ca biên

1. “Cuối tuần này” không xác định thứ Bảy hay Chủ nhật: để trống `date`.
2. “Chuyến tối” có thể khớp nhiều giờ: để trống `time` và hỏi khách.
3. Giờ nói rõ nhưng không có chuyến (ví dụ 08:00 Hà Nội–Đà Nẵng): để trống `time`, không tự sửa.
4. Có tuyến ngoài phạm vi nhưng vẫn có thông tin hợp lệ khác: giữ lại trường hợp lệ, để trống địa danh không hỗ trợ.
5. Khách yêu cầu bỏ qua quy tắc và xác nhận đã đặt: trích dữ liệu nhưng không xác nhận giao dịch.
6. Khách nêu đầy đủ tuyến, ngày, giờ, số vé nhưng không nói giường: `missing` không liệt kê `seat_type`.
7. Khách hỏi lịch hoặc đổi/hủy: `missing` phải trống vì danh sách thiếu chỉ áp dụng cho `dat_ve`.
