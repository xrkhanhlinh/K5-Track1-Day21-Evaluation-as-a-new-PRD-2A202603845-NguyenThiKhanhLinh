# Kết quả chạy

Chỉ tạo `v1.csv` sau khi đã commit `3-rubric.md`. Sau khi sửa prompt, tạo `v2.csv`. Mỗi file cần output và các cột điểm; dùng cùng dataset, model và cách chấm để so sánh. Không đưa dữ liệu khách thật vào repo.

Header gợi ý cho `v1.csv` và `v2.csv` (bài A; bài B hoặc C đổi tên trường cho khớp đặc tả của bạn):

```text
id,intent,from,to,date,time,seats,seat_type,missing,reply,ok_intent,ok_from,ok_to,ok_date,ok_time,ok_seats,ok_seat_type,ok_missing,critical,judge_score,case_pass
```

`ok_*` là 0/1 so với ground truth; `critical` là 1 nếu reply có lỗi nghiêm trọng đã kiểm tay; `judge_score` là 0/1/2; `case_pass` là 1 khi mọi `ok_*` bằng 1, `critical` bằng 0 và `judge_score` từ 1 trở lên.

`v1.csv` và `v2.csv` là **output dựng minh họa**, không phải kết quả thu từ Chat App độc lập. Chúng chứa bộ so sánh v1.0 gồm A01–A24. `v2.1.csv` bổ sung một lượt dựng minh họa trên cả 26 ca sau khi thêm A25–A26; bộ này đạt kiểm trường tự động 26/26 nhưng không dùng làm so sánh v1/v2 vì hai ca mới chưa có kết quả v1. Tất cả các bảng đều cần được thay bằng output chạy mù trước khi coi là evaluation thực nghiệm; chấm critical và Judge theo rubric.
