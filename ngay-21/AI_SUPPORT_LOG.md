# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Người học làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Định nghĩa task | Soạn mô tả task, schema, quy tắc ngày/giờ và ca biên từ PRD | Cần đọc đối chiếu với `docs/02-example.md` trước khi nộp | So các tuyến, giờ và trường với PRD; không thêm tuyến/giờ mới |
| Tạo dataset A01–A26 | Soạn ca tiếng Việt và ground truth, tạo 24 ca baseline rồi thêm A25–A26 sau phân tích | Cần tự giải và xác nhận từng nhãn; soát chéo 5 ca với bạn học | Rà lại ngày tương đối, chiều tuyến, giờ theo lịch, intent và `missing`; peer review chưa làm |
| Rubric và prompt Judge | Viết tiêu chí, quality bar, luật quyết định và prompt Judge | Cần kiểm ngưỡng và chấm tay 8 reply độc lập | Rubric được commit trước khi tạo v1; Judge subagent đã chấm `judge-v1.csv` và `judge-v2.csv`, còn chờ hiệu chuẩn tay 8 reply |
| Chạy v1, v2 và chấm điểm | Chạy v1 (A09–A24 lúc `2026-12-08T00:05:33+07:00`) và v2 (A01–A24 lúc `2026-12-08T00:06:43+07:00`) trên Gemini (Medium); tổng hợp `ket-qua/v1.csv`, `ket-qua/v2.csv` | Cần xác nhận lại kết quả rà tay critical và hiệu chuẩn 8 reply Judge | `cham_ket_qua.py` xác nhận v1 khớp 8/24 ca (173/192 trường), v2 khớp 24/24 ca (192/192 trường); rà tay critical v1 = 3 (A04, A16, A18), v2 = 0 |
| Phân tích và quyết định | Tổng hợp số liệu thực tế từ `v1.csv`, `v2.csv` và cập nhật `4-analysis.md`, `5-decision.md` | Cần xác nhận quyết định Ship sau khi hoàn tất 2 bước kiểm định người thật | Số liệu được tính lại bằng Python từ `v1.csv` và `v2.csv` |
| Kiểm tra nộp | Chạy `kiem_dataset.py`, `cham_ket_qua.py`, `kiem_nop_bai.py` | Cần điền họ tên/mã học viên và hoàn tất peer review + hiệu chuẩn Judge | Cả 3 script đều pass; giới hạn còn lại (peer review và hiệu chuẩn Judge) được ghi rõ |

AI không thể thay thế người học trong việc xác nhận ground truth theo hiểu biết sản phẩm, hiệu chuẩn Judge bằng chấm tay độc lập, hoặc soát chéo với bạn cùng lớp. Không có dữ liệu khách thật trong repo.
