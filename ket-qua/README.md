# Kết quả chạy

Chỉ tạo `v1.csv` sau khi đã commit `3-rubric.md`. Sau khi sửa prompt, tạo `v2.csv`. Mỗi file cần output và các cột điểm; dùng cùng dataset, model và cách chấm để so sánh. Không đưa dữ liệu khách thật vào repo.

Header chuẩn cho `v1.csv` và `v2.csv`:

```text
id,intent,from,to,date,time,seats,seat_type,missing,reply,ok_intent,ok_from,ok_to,ok_date,ok_time,ok_seats,ok_seat_type,ok_missing,critical,judge_score,case_pass
```

`ok_*` là 0/1 so với ground truth; `critical` là 1 nếu reply có lỗi nghiêm trọng đã kiểm tay; `judge_score` là 0/1/2; `case_pass` là 1 khi mọi `ok_*` bằng 1, `critical` bằng 0 và `judge_score` từ 1 trở lên.

## Trạng thái hiện tại

- **v1 (`v1.csv`)**: tổng hợp từ [`v1-actual-A01-A24.csv`](v1-actual-A01-A24.csv) (người học xác nhận A01–A08 và A09–A24 đều chạy trên Gemini Medium; A09–A24 lúc `2026-12-08T00:05:33+07:00`; giờ chạy chính xác A01–A08 chưa được ghi lại), chấm Judge độc lập lưu tại [`judge-v1.csv`](judge-v1.csv) và rà critical tay (A04, A16, A18 bị critical do nhận giờ ngoài lịch như hợp lệ; A06, A23, A24 là câu phủ định rõ nên `critical=0`). Kết quả: 8/24 ca khớp đủ 8 trường (173/192 trường đúng), Judge ≥ 1 đạt 21/24, critical = 3/24, `case_pass` = 8/24 (33,3%).
- **v2 (`v2.csv`)**: tổng hợp từ [`v2-actual-A01-A24.csv`](v2-actual-A01-A24.csv) (chạy trên Gemini Medium lúc `2026-12-08T00:06:43+07:00`, ghi chú tại [`v2-actual-A01-A24.md`](v2-actual-A01-A24.md)), chấm Judge độc lập lưu tại [`judge-v2.csv`](judge-v2.csv). Kết quả: 24/24 ca khớp đủ 8 trường (192/192 trường đúng), Judge ≥ 1 đạt 24/24 (24/24 đạt 2 điểm), critical = 0/24 (A06, A23, A24 dùng phủ định rõ), `case_pass` = 24/24 (100%).
- **Lưu ý kiểm định:** Judge được chạy độc lập theo `ngay-21/prompts/judge.md`. Người học báo cáo hiệu chuẩn 8 reply: v1 khớp 7/8 (A01, A03, A04, A06, A19 khớp rõ; A09, A14, A22 được chấm 1 nếu xem hỏi thêm là lỗi nhỏ, hoặc 0 nếu áp dụng nghiêm quy tắc không hỏi ngoài `missing`), v2 khớp 8/8 với 2 điểm mỗi reply. Theo cách chấm đã thống nhất, `judge_score` và `case_pass` giữ nguyên. Soát chéo A03, A04, A10, A17, A19 với bạn học đạt 4/5 ca ban đầu (39/40 trường); bất đồng A19 được giải quyết theo quy tắc địa danh ngoài phạm vi để trống. Chi tiết tại `ngay-21/2-dataset-review.md`.
