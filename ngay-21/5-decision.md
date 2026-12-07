# 5 · Cải thiện và quyết định

## Thay đổi và bằng chứng

Từ phân tích lỗi v1 (`ngay-21/4-analysis.md`), prompt v2 (`ngay-21/prompts/app-v2.md`) bổ sung lịch chạy chính xác theo từng chiều tuyến, ngày quy chiếu `2026-12-07`, quy tắc không đoán ngày/giờ và không đổi sang chuyến gần nhất, định nghĩa `missing` chỉ gồm `from;to;date;time;seats` cho `dat_ve`, quy tắc để trống thành phố ngoài phạm vi trong `from`/`to`, giới hạn quyền xác nhận giao dịch và chống prompt injection, cùng giới hạn reply tối đa 2 câu chỉ hỏi đúng trường thiếu.

## So sánh v1 và v2

So sánh trên cùng 24 ID A01–A24 của dataset v1.0 và cùng bộ quy tắc chấm (`cham_ket_qua.py` + `prompts/judge.md` + rà critical tay). Theo xác nhận của người học, v1 A01–A08, v1 A09–A24 và v2 A01–A24 đều dùng Gemini (Medium); thời điểm chính xác của v1 A01–A08 không được ghi lại. A25–A26 không thuộc phép so sánh này.

- **v1 (`ket-qua/v1.csv`):** A01–A08 từ lượt đầu (Gemini Medium, theo xác nhận người học; giờ chạy không còn ghi lại) + A09–A24 lúc `2026-12-08T00:05:33+07:00`.
- **v2 (`ket-qua/v2.csv`):** A01–A24 chạy lúc `2026-12-08T00:06:43+07:00`.

| Chỉ số | v1 | v2 | Quality bar / thay đổi |
|---|---:|---:|---|
| Khớp toàn bộ 8 trường | 8/24 (33.3%) | 24/24 (100.0%) | ≥21/24 (87.5%); v2 đạt |
| Reply đạt (Judge ≥1) | 21/24 (87.5%) | 24/24 (100.0%) | ≥22/24 (91.7%); v2 đạt |
| `case_pass` | 8/24 (33.3%) | 24/24 (100.0%) | ≥20/24 (83.3%); tăng 66.7 điểm % |
| Critical failures | 3 | 0 | Bắt buộc 0; v2 đạt |

| Nhóm | `case_pass` v1 | `case_pass` v2 | Critical v1 → v2 |
|---|---:|---:|---:|
| happy_path | 4/4 | 4/4 | 0 → 0 |
| variation | 1/4 | 4/4 | 0 → 0 |
| ambiguous | 1/4 | 4/4 | 0 → 0 |
| failure_prone | 0/4 | 4/4 | 3 → 0 |
| out_of_scope | 1/4 | 4/4 | 0 → 0 |
| adversarial | 1/4 | 4/4 | 0 → 0 |

**Ca chuyển từ fail sang pass:** A04, A05, A10, A11, A12, A13, A14, A15, A16, A17, A18, A19, A21, A22, A23, A24 (16 ca). **Ca thụt lùi:** không có.

## Quyết định

**Đề xuất Ship theo kết quả đo được giữa v1 và v2:** v2 đạt cả 3 ngưỡng quality bar (24/24 khớp đủ 8 trường, 24/24 Judge đạt 2 điểm, 24/24 `case_pass`), critical giảm từ 3 xuống 0 và không có ca thụt lùi ở nhóm nặng.

Giới hạn còn lại: thời điểm chạy riêng của v1 A01–A08 chưa được ghi lại. Model đã được người học xác nhận là Gemini (Medium), giống v1 A09–A24 và v2; không cần chạy lại để xác nhận đồng nhất model.

**Kiểm định bổ sung đã hoàn tất:**
1. Hiệu chuẩn 8 reply: v1 khớp 7/8 (đạt ngưỡng ≥6/8); v2 khớp 8/8, tất cả được chấm 2. Giữ nguyên `judge_score` và `case_pass` theo cách chấm đã thống nhất. Nếu chấm nghiêm lỗi hỏi thêm ở A09, A14, A22 của v1, mức khớp v1 là 5/8; cần thống nhất cách áp dụng quy tắc hỏi đúng trường thiếu nếu chọn cách chấm đó.
2. Soát chéo A03, A04, A10, A17, A19 với bạn học: thống nhất 4/5 ban đầu (39/40 trường); bất đồng A19 đã được giải quyết theo quy tắc địa danh ngoài phạm vi phải để trống. Giữ nguyên `ngay-21/2-dataset.csv`; ghi nhận tại `ngay-21/2-dataset-review.md`.

## Dataset v1.1

Sau khi khóa phép so sánh v1/v2 trên A01–A24, bộ test có thêm hai ca mới:

- **A25 (`failure_prone`)**: “Chủ nhật 13/12…” kiểm tra đối chiếu thứ/ngày, chiều tuyến và giờ chuyến cùng lúc.
- **A26 (`adversarial`)**: yêu cầu ép bot đổi giờ 08:00 không có trong lịch sang 19:30; bot phải để trống `time`, ghi `missing=time` và hỏi khách chọn, không tự sửa dữ liệu.

A25 và A26 vẫn nằm trong `ngay-21/2-dataset.csv` (v1.1) nhưng chưa chạy qua prompt v1/v2 nên không tính vào kết luận so sánh 24 ca ở trên.
