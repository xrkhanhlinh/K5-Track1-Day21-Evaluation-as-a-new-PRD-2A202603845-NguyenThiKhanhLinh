# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Người học làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Định nghĩa task | Soạn mô tả task, schema, quy tắc ngày/giờ và ca biên từ PRD | Cần đọc đối chiếu với `docs/02-example.md` trước khi nộp | So các tuyến, giờ và trường với PRD; không thêm tuyến/giờ mới |
| Tạo dataset A01–A26 | Soạn ca tiếng Việt và ground truth, tạo 24 ca baseline rồi thêm A25–A26 sau phân tích | Cần tự giải và xác nhận từng nhãn; soát chéo 5 ca với bạn học | Rà lại ngày tương đối, chiều tuyến, giờ theo lịch, intent và `missing`; peer review chưa làm |
| Rubric và prompt Judge | Viết tiêu chí, quality bar, luật quyết định và prompt Judge | Cần kiểm ngưỡng và chấm tay 8 reply độc lập | Rubric được commit trước khi tạo v1; kiểm Judge độc lập chưa làm |
| Illustrative and actual output tables | AI generated illustrative tables; the learner supplied actual blind Chat App output for v1 A01–A24 | Actual v1 structural comparison is complete; v2 still needs a full blind run on A01–A24. Neither run should show ground truth to the App | Actual v1 is stored in `ket-qua/v1-actual-A01-A24.csv`; model/version and exact run time were not recorded. `v1.csv` and `v2.csv` remain illustrative pending independent Judge and critical review |
| Phân tích và quyết định | Tổng hợp số liệu trong CSV và điền phân tích/Ship theo luật định trước | Cần xác nhận bằng output thực tế trước khi dùng quyết định | Các tổng số được tính lại bằng Python; nguồn mô phỏng được ghi rõ trong README, analysis và decision |
| Kiểm tra nộp | Chạy các script tự kiểm hiện có | Cần điền họ tên/mã học viên và hoàn tất các bước cần người khác | `kiem_dataset.py`, `cham_ket_qua.py`, `kiem_nop_bai.py` được chạy; giới hạn peer review/Judge/Chat App được ghi rõ |

AI không thể thay thế người học trong việc xác nhận ground truth theo hiểu biết sản phẩm, chạy Chat App mù đáp án, kiểm Judge độc lập, hoặc soát chéo với bạn cùng lớp. Không có dữ liệu khách thật trong repo.
