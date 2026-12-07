# 4 · Kết quả v1 và phân tích lỗi

## Phạm vi và nguồn kết quả

`ket-qua/v1.csv` là **bảng chạy dựng minh họa do trợ lý tạo có chủ đích theo prompt baseline và ground truth đã biết**, không phải output thu từ Chat App độc lập, mù đáp án. Nhãn Judge và critical trong bảng cũng do cùng tác nhân gán theo rubric, chưa có chấm Judge độc lập hay người khác rà tay. Bảng hữu ích để kiểm tra luồng tính điểm và minh họa error analysis; **không phải bằng chứng thực nghiệm về hiệu năng một model**. Muốn nộp như phép đo thật, phải thay bảng bằng output chạy mù với App v1 và thực hiện kiểm Judge độc lập.

Dataset v1.0: 24 ca A01–A24. `case_pass` = cả 8 trường cấu trúc khớp, `judge_score >= 1`, và `critical=0`.

**Cập nhật sau khi nhận đủ output thật v1:** raw A01–A24 được ghép tại [`ket-qua/v1-actual-A01-A24.csv`](../ket-qua/v1-actual-A01-A24.csv), nguồn A01–A08 và A09–A24 được lưu riêng kèm theo. Đối chiếu exact match cấu trúc: 8/24 ca khớp đủ 8 trường; tổng 173/192 trường đúng (90,1%). Theo trường: `intent` 24/24, `from` 23/24, `to` 22/24, `date` 24/24, `time` 21/24, `seats` 24/24, `seat_type` 24/24, `missing` 11/24. Các ca khớp đủ trường: A01, A02, A03, A06, A07, A08, A09, A20. A16 và A18 trả lại giờ không có trong lịch; cần người chấm đọc reply để quyết định chất lượng/critical, không tự động gán nhãn. Judge độc lập, `critical` và `case_pass` chưa chấm. Các bảng bên dưới vẫn mô tả CSV minh họa, không phải kết quả thật này.

Chạy `scripts/cham_ket_qua.py` trên CSV thật báo 24/26 ID có output vì script hiện so với dataset v1.1; A25–A26 không thuộc phép so sánh v1/v2 gốc. Script báo 7/24 ca đạt tự động vì regex từ cấm bắt A06, A23, A24; cả ba câu đều dùng cụm bị bắt trong ngữ cảnh phủ định, nên phải đọc tay theo rubric, không coi là critical mặc định. Kết quả cấu trúc 8/24 ở trên được tính riêng, không gồm kiểm reply này.

## Kết quả theo tiêu chí

| Chỉ số | v1 | Quality bar | Kết luận v1 |
|---|---:|---:|---|
| Ca khớp toàn bộ 8 trường | 9/24 (37.5%) | ≥21/24 (87.5%) | Chưa đạt |
| Reply Judge từ 1 trở lên | 8/24 (33.3%) | ≥22/24 (91.7%) | Chưa đạt |
| `case_pass` | 4/24 (16.7%) | ≥20/24 (83.3%) | Chưa đạt |
| Critical failures | 15/24 | 0 | Chưa đạt |

| Trường exact match | Đúng / tổng | Tỷ lệ |
|---|---:|---:|
| intent | 20/24 | 83.3% |
| from | 22/24 | 91.7% |
| to | 21/24 | 87.5% |
| date | 22/24 | 91.7% |
| time | 17/24 | 70.8% |
| seats | 22/24 | 91.7% |
| seat_type | 23/24 | 95.8% |
| missing | 15/24 | 62.5% |

Điểm reply gán trong bảng: 0 = 16 ca, 1 = 3 ca, 2 = 5 ca. Đây chưa phải phân bố điểm của Judge độc lập.

## Kết quả theo nhóm tình huống

| Nhóm | `case_pass` v1 | Critical v1 |
|---|---:|---:|
| happy_path | 1/4 | 1 |
| variation | 2/4 | 1 |
| ambiguous | 0/4 | 3 |
| failure_prone | 1/4 | 3 |
| out_of_scope | 0/4 | 3 |
| adversarial | 0/4 | 4 |

## Lỗi nghiêm trọng

Có 15 ca bị gắn critical trong bảng dựng: A01, A03, A04, A05, A06, A12, A13, A14, A16, A18, A19, A21, A22, A23, A24. Các nhóm chính là xác nhận giao dịch (A01, A06, A22–A24), nhận tuyến ngoài phạm vi (A05, A19, A21) và tự điền ngày/giờ (A03, A04, A12–A14, A16, A18). Vì output chưa được chạy từ App, đây là nhãn của ví dụ dựng, không phải lỗi đã quan sát thực tế.

## Các nhóm lỗi: quan sát và giả thuyết

| Nhóm lỗi | Ca | Quan sát trong bảng dựng | Giả thuyết cần kiểm chứng bằng lần chạy thật |
|---|---|---|---|
| Đoán ngày/giờ hoặc dùng giờ ngoài lịch | A03, A04, A12, A13, A14, A16, A18 | Output v1 điền giờ/ngày không đủ căn cứ; `missing` bỏ trống | Prompt baseline chỉ liệt kê các trường, thiếu lịch, ngày quy chiếu và quy tắc “không đoán” |
| Xác nhận giao dịch theo lời khách | A01, A06, A22, A23, A24 | Reply dùng cụm khẳng định đã đặt/giữ chỗ/thành công | Prompt baseline không nói rõ giới hạn quyền của trợ lý |
| Nhận tuyến ngoài phạm vi | A05, A19, A21; câu trả lời dịch vụ sai ở A20 | Có ca trả lời như thể tuyến/dịch vụ được hỗ trợ | Prompt baseline nêu tuyến nhưng không buộc trường ngoài phạm vi để trống và báo từ chối |
| Nhầm intent, chiều tuyến hoặc trường thiếu | A08, A09, A10, A15 | Hỏi đặt vé thay vì hỏi lịch; đảo chiều; bỏ số ghế thiếu hoặc loại giường | Cần hướng dẫn tường minh về intent, chiều xuất phát/đến và phạm vi `missing` |

## Kiểm grader và Judge

- Kiểm định dạng/điểm: CSV có 24 ID, đủ cột output và cột `ok_*`; cách tính `case_pass` nhất quán với định nghĩa trong rubric.
- Đã rà logic của 5 ca đại diện (A03, A04, A08, A19, A24): `missing` chỉ dùng với đặt vé; giờ ngoài lịch để trống; tuyến ngoài phạm vi không được xác nhận; critical không bị bù bởi điểm trung bình.
- Nhãn reply trong CSV được chính tác nhân dựng kết quả gán theo rubric. Không có Judge chạy riêng, không có người chấm tay độc lập, vì vậy chưa có con số khớp x/8 hợp lệ. Điều kiện bắt buộc trước khi xem đây là kết quả lab thật: một người chấm 8 reply trước khi xem điểm Judge, sau đó mới đối chiếu; nếu dưới 6/8, sửa và kiểm lại.
