# Lab ngày 21 · Đánh giá trợ lý đặt vé xe

## Thông tin học viên

- **Họ tên:** Nguyen Thi Khanh Linh
- **Mã học viên:** 2A202603845
- **Bài chọn:** A · Trợ lý đặt vé xe
- **Model chạy App:** Gemini (Medium) cho toàn bộ v1 và v2, theo xác nhận của người học. Thời điểm v1 A09–A24: `2026-12-08T00:05:33+07:00`; v2 A01–A24: `2026-12-08T00:06:43+07:00`. Thời điểm chính xác v1 A01–A08 không được ghi lại.

## Ba dòng báo cáo

- **Độ chính xác trường:** v1 đúng đủ 8 trường ở 8/24 ca (173/192 trường); v2 đạt 24/24 ca (192/192 trường).
- **Chất lượng reply:** Judge chấm ≥1 cho 21/24 ca v1 và 24/24 ca v2; rà critical xác định v1 có 3 lỗi (A04, A16, A18), v2 không có.
- **Quyết định:** Ship v2 theo quality bar đã chốt trước khi chạy; `case_pass` tăng từ 8/24 lên 24/24, không có regression. Hiệu chuẩn Judge đạt 7/8 trên v1, 8/8 trên v2; peer review 5 ca đã hoàn tất.

## Bằng chứng và phương pháp

- [Task và schema](ngay-21/1-task.md)
- [Dataset 26 ca](ngay-21/2-dataset.csv) và [nhật ký tự rà/peer review](ngay-21/2-dataset-review.md)
- [Rubric, quality bar và luật quyết định](ngay-21/3-rubric.md)
- [Phân tích v1](ngay-21/4-analysis.md) và [so sánh, quyết định v2](ngay-21/5-decision.md)
- [AI support log](ngay-21/AI_SUPPORT_LOG.md)
- Prompt App: [v1](ngay-21/prompts/app-v1.md), [v2](ngay-21/prompts/app-v2.md); [prompt Judge](ngay-21/prompts/judge.md)
- Kết quả có điểm: [v1](ket-qua/v1.csv), [v2](ket-qua/v2.csv); [Judge v1](ket-qua/judge-v1.csv), [Judge v2](ket-qua/judge-v2.csv); [ghi chú chấm điểm](ket-qua/README.md)

Các output trong `v1.csv` và `v2.csv` là output chạy thật, kèm cột điểm. Cùng một model Gemini (Medium) được dùng cho hai phiên bản; thời điểm riêng của batch v1 A01–A08 không còn trong ghi chép. Dataset v1.1 bổ sung A25–A26 sau phép so sánh, nên hai ca này chưa được chạy và không nằm trong kết quả 24 ca.

## Kiểm tra và nộp

`py scripts/kiem_nop_bai.py` kiểm tra các file bắt buộc, dataset, thứ tự commit rubric/v1 và độ phủ ca giữa v1/v2. Theo hướng dẫn môn học, bước cuối là nộp URL repo này trong mục **Lab Submission** trên LMS.
