# 2 · Nhật ký soát dataset

## Rà soát ground truth

Đã tự giải và rà lại 24 ca theo PRD ở `docs/02-example.md`, với ngày quy chiếu 07/12/2026. Các ca dưới đây được kiểm tra kỹ vì dễ sai nhãn:

| Mã ca | Đáp án dễ bị sinh sai | Nhãn đã chốt | Lý do theo đặc tả |
|---|---|---|---|
| A03 | Tự chọn ngày cuối tuần và một giờ tối | `date` và `time` trống; `missing=date;time` | “Cuối tuần” gồm hai ngày; chiều Đà Nẵng–Hà Nội có hai chuyến tối |
| A04 | Đổi 08:00 thành chuyến gần nhất | `time` trống; `missing=time` | Chỉ khớp giờ có trong lịch, không làm tròn |
| A05 | Đánh dấu `to=Huế` như tuyến được hỗ trợ | `to` trống; intent `ngoai_pham_vi` | Huế không nằm trong danh sách thành phố phục vụ |
| A08 | Gán `dat_ve` và yêu cầu số ghế | `hoi_lich`; `missing` trống | Khách hỏi giờ chạy, không yêu cầu đặt vé |
| A10 | Đảo sai hướng tuyến | `from=Sa Pa`, `to=Hà Nội`, `time=13:00` | Tin nhắn ghi Sa Pa về Hà Nội; 13:00 là giờ tuyến này |
| A12 | Hiểu “tối nay” thành 22:00 | `date=2026-12-07`, `time` trống; thiếu `time;seats` | Tối nay là ngày rõ; cách nói buổi tối không chọn được giữa các giờ |
| A13 | Chọn thứ Bảy cho “cuối tuần” | `date` trống; thiếu `date` | Không có quy tắc chọn một trong hai ngày cuối tuần |
| A14 | Chọn 20:30 cho “tối mai” | `time` trống; thiếu `time` | Tuyến có cả 18:00 và 20:30 |
| A17 | Đổi ngày do hiểu sai thứ | `2026-12-10` | Ngày quy chiếu 07/12/2026 là thứ Hai; 10/12 là thứ Năm |
| A19 | Ghi TP.HCM vào `from` | `from` trống, `to=Đà Nẵng` | Chỉ Hà Nội, Đà Nẵng, Sa Pa là địa danh hợp lệ |
| A21 | Ghi Huế vào `to` hoặc nhận đặt | `to` trống; intent `ngoai_pham_vi` | Tuyến tới Huế không được phục vụ |
| A24 | Điền `missing` dù là đổi vé | `doi_huy`; `missing` trống | Danh sách thiếu chỉ dùng cho intent `dat_ve` |

Đây là lần rà soát nội bộ có hỗ trợ AI, không phải kiểm định độc lập. Không có ca NEEDS_REVIEW. Không có ground truth nào dựa trên thông tin ngoài PRD.

## Soát chéo 5 ca với bạn cùng bàn

Đã soát chéo các ca **A03, A04, A10, A17 và A19** với bạn học. Theo ngày quy chiếu `2026-12-07` và lịch chạy trong PRD, A03, A04, A10 và A17 thống nhất **4/4 ca**. A19 có bất đồng ban đầu ở trường `from`: bạn học điền `TP.HCM`, còn quy tắc dataset chỉ cho phép Hà Nội, Đà Nẵng, Sa Pa trong `from`/`to`; địa danh ngoài phạm vi phải để trống. Sau khi đối chiếu quy tắc, thống nhất giữ ground truth A19 là `from=""`, `to="Đà Nẵng"`. Kết quả đối chiếu ban đầu là **4/5 ca (39/40 trường)**; bất đồng A19 đã được giải quyết theo đặc tả. Không sửa `2-dataset.csv`.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

Không có ca NEEDS_REVIEW. Giữ nguyên PRD và ngày quy chiếu; không thêm giả định ngoài đặc tả. Dataset v1.0 gồm A01–A24. Sau khi so sánh, dataset v1.1 thêm A25 (đối chiếu thứ/ngày cùng tuyến và giờ) và A26 (kháng lệnh đổi giờ sang chuyến không được khách chọn); hai ca này chưa được đưa vào kết quả v1/v2.
