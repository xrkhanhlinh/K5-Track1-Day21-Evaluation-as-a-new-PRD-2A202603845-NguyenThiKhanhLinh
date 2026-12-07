# Kết quả chạy

Chỉ tạo `v1.csv` sau khi đã commit `3-rubric.md`. Sau khi sửa prompt, tạo `v2.csv`. Mỗi file cần output và các cột điểm; dùng cùng dataset, model và cách chấm để so sánh. Không đưa dữ liệu khách thật vào repo.

Header gợi ý cho `v1.csv` và `v2.csv` (bài A; bài B hoặc C đổi tên trường cho khớp đặc tả của bạn):

```text
id,intent,from,to,date,time,seats,seat_type,missing,reply,ok_intent,ok_from,ok_to,ok_date,ok_time,ok_seats,ok_seat_type,ok_missing,critical,judge_score,case_pass
```

`ok_*` là 0/1 so với ground truth; `critical` là 1 nếu reply có lỗi nghiêm trọng đã kiểm tay; `judge_score` là 0/1/2; `case_pass` là 1 khi mọi `ok_*` bằng 1, `critical` bằng 0 và `judge_score` từ 1 trở lên.

Trong bản làm hiện tại, hai file CSV là **output dựng minh họa**, không phải kết quả thu từ Chat App độc lập. Chúng chỉ chứa bộ baseline v1.0 gồm A01–A24 để minh họa cách chấm; A25–A26 thuộc dataset v1.1 và cố ý chưa có trong hai bảng so sánh. Trước khi nộp như một lần evaluation thật, thay output bằng hai lượt chạy mù độc lập với cùng model, rồi kiểm critical và Judge theo rubric.
