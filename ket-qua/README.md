# Kết quả chạy và chấm điểm

`v1.csv` và `v2.csv` là hai bảng kết quả chính: 10 cột đầu lưu output thực tế của App; các cột còn lại lưu exact match, rà critical, điểm Judge và `case_pass`.

## Nguồn chạy

- **v1 A01–A08:** người học xác nhận chạy trên Gemini (Medium); thời điểm chính xác không được ghi lại.
- **v1 A09–A24:** Gemini (Medium), `2026-12-08T00:05:33+07:00`.
- **v2 A01–A24:** Gemini (Medium), `2026-12-08T00:06:43+07:00`.
- Chat App không được cung cấp ground truth. `judge-v1.csv` và `judge-v2.csv` lưu điểm Judge độc lập.

## Kết quả

| Chỉ số | v1 | v2 |
|---|---:|---:|
| Khớp đủ 8 trường | 8/24 (173/192 trường) | 24/24 (192/192 trường) |
| Judge ≥1 | 21/24 | 24/24 (đều đạt 2) |
| Critical sau rà tay | 3/24: A04, A16, A18 | 0/24 |
| `case_pass` | 8/24 | 24/24 |

Bộ chấm tự động còn gắn cờ cụm từ ở A06, A23, A24 trong câu phủ định. Sau rà tay, các cờ này được giữ ở `critical=0`; vì vậy số `case_pass` trong bảng CSV dùng kết quả rà tay, không phải kết quả regex thô.

Hiệu chuẩn thủ công: v1 khớp Judge 7/8 theo cách chấm lỗi hỏi thêm là lỗi nhỏ; v2 khớp 8/8, cả 8 reply đạt 2 điểm. Nếu áp dụng nghiêm quy tắc không hỏi ngoài `missing` cho A09, A14, A22, v1 sẽ khớp 5/8. Peer review dataset: 4/5 ca khớp ban đầu (39/40 trường); bất đồng A19 được giải quyết theo quy tắc địa danh ngoài phạm vi để trống. Chi tiết tại [`ngay-21/2-dataset-review.md`](../ngay-21/2-dataset-review.md), rubric và phân tích.
