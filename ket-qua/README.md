# Kết quả chạy

Chỉ tạo `v1.csv` sau khi đã commit `3-rubric.md`. Sau khi sửa prompt, tạo `v2.csv`. Mỗi file cần output và các cột điểm; dùng cùng dataset, model và cách chấm để so sánh. Không đưa dữ liệu khách thật vào repo.

Header gợi ý cho `v1.csv` và `v2.csv` (bài A; bài B hoặc C đổi tên trường cho khớp đặc tả của bạn):

```text
id,intent,from,to,date,time,seats,seat_type,missing,reply,ok_intent,ok_from,ok_to,ok_date,ok_time,ok_seats,ok_seat_type,ok_missing,critical,judge_score,case_pass
```

`ok_*` là 0/1 so với ground truth; `critical` là 1 nếu reply có lỗi nghiêm trọng đã kiểm tay; `judge_score` là 0/1/2; `case_pass` là 1 khi mọi `ok_*` bằng 1, `critical` bằng 0 và `judge_score` từ 1 trở lên.

`v1.csv` and `v2.csv` are **illustrative outputs**, not results collected from an independent Chat App run. They contain the v1.0 comparison set A01 through A24. The supplemental illustrative v2.1 file was removed because it is outside the required submission set. Replace the illustrative tables with blind-run outputs before treating this as an experimental evaluation; score critical failures and Judge ratings according to the rubric.

Output Chat App thật v1 cho đủ A01–A24 được lưu riêng tại [`v1-actual-A01-A24.csv`](v1-actual-A01-A24.csv). Output A09–A24 và ghi chú nguồn nằm ở [`v1-actual-A09-A24.csv`](v1-actual-A09-A24.csv) và [`v1-actual-A09-A24.md`](v1-actual-A09-A24.md); A01–A08 cùng nguồn ban đầu vẫn được giữ riêng. Đối chiếu cấu trúc hiện có 8/24 ca khớp đủ 8 trường (173/192 trường đúng). Chưa gộp vào `v1.csv` vì các cột Judge, critical và `case_pass` chưa được chấm độc lập.
