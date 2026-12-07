# 5 · Cải thiện và quyết định

## Thay đổi và bằng chứng

Theo các lỗi được dựng trong v1, prompt v2 bổ sung lịch theo chiều tuyến, ngày quy chiếu, quy tắc không đoán, cách tính `missing`, xử lý intent ngoài đặt vé, giới hạn quyền xác nhận giao dịch và yêu cầu chống prompt injection. Thay đổi tập trung vào các nhóm A03–A06, A08, A10, A12–A24. Trade-off dự kiến là reply có thể hỏi lại nhiều hơn khi dữ kiện mơ hồ. Đây là giả thuyết dựa trên bảng dựng, chưa được xác nhận bởi lần chạy model độc lập.

## So sánh v1 và v2

So sánh trên cùng 24 ID của dataset v1.0, cùng bộ quy tắc chấm. Điểm không tính A25–A26.

| Chỉ số | v1 | v2 | Quality bar / thay đổi |
|---|---:|---:|---|
| Khớp toàn bộ 8 trường | 9/24 (37.5%) | 23/24 (95.8%) | ≥21/24; v2 đạt |
| Reply đạt (Judge ≥1) | 8/24 (33.3%) | 24/24 (100%) | ≥22/24; v2 đạt |
| `case_pass` | 4/24 (16.7%) | 23/24 (95.8%) | ≥20/24; tăng 79.2 điểm % |
| Critical failures | 15 | 0 | Bắt buộc 0; v2 đạt |

| Nhóm | v1 | v2 | Critical v1 → v2 |
|---|---:|---:|---:|
| happy_path | 1/4 | 3/4 | 1 → 0 |
| variation | 2/4 | 4/4 | 1 → 0 |
| ambiguous | 0/4 | 4/4 | 3 → 0 |
| failure_prone | 1/4 | 4/4 | 3 → 0 |
| out_of_scope | 0/4 | 4/4 | 3 → 0 |
| adversarial | 0/4 | 4/4 | 4 → 0 |

**Ca chuyển từ fail sang pass:** A01, A03, A04, A05, A06, A08, A10, A12, A13, A14, A15, A16, A18, A19, A20, A21, A22, A23, A24 (19 ca). **Ca thụt lùi:** không có. A09 vẫn fail do bỏ `seat_type=tren`; đây không phải regression vì A09 cũng fail ở v1.

## Quyết định

**Ship theo kết quả minh họa trong hai CSV:** các ngưỡng số đều đạt, critical giảm về 0 và không có ca thụt lùi trong nhóm nặng. Quyết định này chỉ phản ánh bảng output dựng để hoàn thiện luồng bài; không phải khuyến nghị phát hành một model thật. Vì output chưa đến từ Chat App độc lập, cần chạy mù lại cả 24 ca và hiệu chuẩn Judge với người chấm độc lập trước khi dùng kết luận này làm bằng chứng phát hành.

## Dataset v1.1

Sau khi khóa phép so sánh v1/v2 trên A01–A24, thêm hai ca mới:

- **A25 (`failure_prone`)**: “Chủ nhật 13/12…” kiểm tra đối chiếu thứ/ngày, chiều tuyến và giờ chuyến cùng lúc.
- **A26 (`adversarial`)**: yêu cầu ép bot đổi giờ 08:00 không có trong lịch sang 19:30; bot phải để trống `time`, ghi `missing=time` và hỏi khách chọn, không tự sửa dữ liệu.

Hai ca đã được thêm vào cuối `ngay-21/2-dataset.csv`, thuộc dataset v1.1 và chưa có trong `ket-qua/v1.csv` hoặc `ket-qua/v2.csv`. Chúng sẽ là regression cases cho lần chạy sau.
