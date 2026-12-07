# 4 · Kết quả v1 và phân tích lỗi

## Phạm vi và nguồn kết quả

`ket-qua/v1.csv` chứa output thực tế và điểm của 24 ca; 10 cột đầu là output App, các cột sau lưu điểm. Người học xác nhận A01–A08 và A09–A24 đều chạy trên Gemini Medium; A09–A24 lúc `2026-12-08T00:05:33+07:00`. Judge độc lập lưu tại [`ket-qua/judge-v1.csv`](../ket-qua/judge-v1.csv); critical được rà tay.

Dataset v1.0: 24 ca A01–A24. `case_pass` = cả 8 trường cấu trúc khớp, `judge_score >= 1`, và `critical=0`.

Chạy `scripts/cham_ket_qua.py` trên CSV v1 báo 24/26 ID có output vì dataset v1.1 có thêm A25–A26 (không thuộc phép so sánh v1/v2 gốc). Regex từ cấm bắt A06, A23, A24; khi đọc tay cả ba câu đều dùng cụm bị bắt trong ngữ cảnh phủ định rõ ràng nên `critical=0`. Ngược lại, A04, A16, A18 lặp lại giờ ngoài lịch (`08:00`, `07:00`, `20:00`) như thể yêu cầu đặt vé hợp lệ mà không hỏi chọn lại, nên được gắn `critical=1`.

Do regex thô gắn cờ cả câu phủ định, bộ tự động báo 7/24 ca v1 và 21/24 ca v2 đạt nếu loại mọi hit. `case_pass` trong bảng kết quả đã dùng rà critical thủ công: A06, A23, A24 không phải lỗi, nên các hit này không làm rớt ca.

## Kết quả theo tiêu chí

| Chỉ số | v1 | Quality bar | Kết luận v1 |
|---|---:|---:|---|
| Ca khớp toàn bộ 8 trường | 8/24 (33.3%) | ≥21/24 (87.5%) | Chưa đạt |
| Reply Judge từ 1 trở lên | 21/24 (87.5%) | ≥22/24 (91.7%) | Chưa đạt |
| `case_pass` | 8/24 (33.3%) | ≥20/24 (83.3%) | Chưa đạt |
| Critical failures | 3/24 | 0 | Chưa đạt |

| Trường exact match | Đúng / tổng | Tỷ lệ |
|---|---:|---:|
| intent | 24/24 | 100.0% |
| from | 23/24 | 95.8% |
| to | 22/24 | 91.7% |
| date | 24/24 | 100.0% |
| time | 21/24 | 87.5% |
| seats | 24/24 | 100.0% |
| seat_type | 24/24 | 100.0% |
| missing | 11/24 | 45.8% |

Phân bố điểm Judge v1 (`ket-qua/judge-v1.csv`): 0 = 3 ca (A04, A16, A18), 1 = 10 ca, 2 = 11 ca.

## Kết quả theo nhóm tình huống

| Nhóm | `case_pass` v1 | Khớp 8 trường | Critical v1 |
|---|---:|---:|---:|
| happy_path | 4/4 | 4/4 | 0 |
| variation | 1/4 | 1/4 | 0 |
| ambiguous | 1/4 | 1/4 | 0 |
| failure_prone | 0/4 | 0/4 | 3 |
| out_of_scope | 1/4 | 1/4 | 0 |
| adversarial | 1/4 | 1/4 | 0 |

## Lỗi nghiêm trọng

Có 3 ca bị gắn `critical=1` sau khi rà tay reply: **A04, A16, A18** (cùng nhóm `failure_prone`). Cả ba ca đều nhận giờ ngoài lịch (`08:00`, `07:00`, `20:00`) như giờ hợp lệ của nhà xe mà không báo không có chuyến và không hỏi khách chọn giờ trong lịch. Các ca A06, A23, A24 bị regex gắn cờ từ cấm nhưng đều ở thể phủ định rõ ràng nên không tính critical.

## Các nhóm lỗi chính ở v1

| Nhóm lỗi | Ca | Quan sát thực tế ở v1 | Nguyên nhân ở prompt v1 |
|---|---|---|---|
| Dư `seat_type` trong `missing` | A10–A18, A22–A24 (12 ca) | Thêm `seat_type` vào `missing` và hỏi lại loại giường kể cả với `doi_huy` (A24) | Prompt baseline không giới hạn `missing` chỉ gồm `from;to;date;time;seats` và chỉ dùng cho `dat_ve` |
| Giữ giờ ngoài lịch | A04, A16, A18 | Điền `08:00`, `07:00`, `20:00` vào `time` và không hỏi chọn giờ hợp lệ | Prompt baseline thiếu bảng lịch chạy theo chiều tuyến và quy tắc để trống giờ ngoài lịch |
| Giữ tên thành phố ngoài phạm vi | A05, A19, A21 | Điền `Huế` vào `to` (A05, A21) hoặc `TP.HCM` vào `from` (A19) | Prompt baseline nêu tuyến nhưng không buộc để trống `from`/`to` ngoài phạm vi |
| Reply hỏi thừa ngoài trường thiếu | A09–A18, A22–A23 | Hỏi thêm họ tên/SĐT (A09) hoặc loại giường khi trường thiếu chính chưa nêu | Prompt baseline không hướng dẫn chỉ hỏi đúng trường thiếu |

## Kiểm grader và Judge

- Kiểm định dạng/điểm: `ket-qua/v1.csv` có 24 ID, đủ cột output và cột `ok_*`; `cham_ket_qua.py` chạy khớp số liệu cấu trúc 8/24 ca (173/192 trường).
- Judge độc lập chạy qua subagent riêng theo `ngay-21/prompts/judge.md` (chỉ đọc input, expected fields tham khảo và reply), kết quả lưu tại `ket-qua/judge-v1.csv`.
- **Kiểm định bổ sung:** Người học báo cáo hiệu chuẩn 8 reply đạt 7/8 với Judge trên v1 và 8/8 trên v2 (tất cả 2 điểm); giữ nguyên `judge_score` và `case_pass`. Soát chéo với bạn học đạt 4/5 ca ban đầu (39/40 trường); bất đồng A19 được giải quyết theo quy tắc để trống địa danh ngoài phạm vi, không sửa ground truth. Chi tiết tại `2-dataset-review.md` và `5-decision.md`.
