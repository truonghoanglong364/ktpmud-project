# ADR-007: Ngưỡng cảnh báo theo từng bệnh nhân, tính ở server

- **Trạng thái:** Chấp nhận · **Ngày:** 29/12/2026 · **Commit:** [`aaeb30b`](https://github.com/truonghoanglong364/CRE-HINT/commit/aaeb30b), [PR #21](https://github.com/truonghoanglong364/CRE-HINT/pull/21) · **Yêu cầu:** FR-1.6, [issue #17](https://github.com/truonghoanglong364/CRE-HINT/issues/17)

## Bối cảnh
Khảo sát ngày 19/12 (N = 13, [SURVEY.md](../SURVEY.md)): 11/13 chọn cảnh báo bất thường là chức năng ưu tiên, 9/13 muốn ngưỡng do bác sĩ đặt hoặc chỉnh theo bệnh nhân. Ở v1.0, ngưỡng viết cứng trong các màn hình React; cảnh báo cân nặng dùng một mốc 68,8 kg cho mọi người, nên người nặng 70 kg luôn bị báo còn người 50 kg tăng 5 kg thì không.

## Quyết định
- Bảng `alert_thresholds`: tối đa một hàng cho mỗi bệnh nhân. Không có hàng thì dùng ngưỡng mặc định trong `alerts.js`.
- Server tính cảnh báo (`evaluateVitals`) và trả kèm trong `GET /api/vitals`, `GET /api/patients`; giao diện chỉ hiển thị.
- Cân nặng so theo mức tăng: với cân nặng mục tiêu nếu bác sĩ đặt, nếu không thì với lần đo thấp nhất trong N ngày trước đó (mặc định tăng từ 2 kg trong 3 ngày, dựa trên tiêu chí một người trả lời nêu trong khảo sát).

## Phương án đã cân nhắc
| Phương án | Ưu | Nhược |
|---|---|---|
| **Bảng riêng, tính ở server (chọn)** | Một chỗ tính cho mọi màn hình; test được không cần trình duyệt; có `updated_by`, `updated_at` | Thêm 1 bảng, 3 endpoint; mỗi lần đọc phải tính lại |
| Giữ ngưỡng chung, sửa giá trị trong mã | Gần như không tốn công | Không đáp ứng ý kiến của 9/13 người trả lời |
| Lưu cảnh báo vào bảng khi đo | Đọc nhanh, có lịch sử cảnh báo | Đổi ngưỡng thì cảnh báo cũ sai lệch, phải tính lại; cần thêm luồng "đã xử lý" |
| Cột ngưỡng trong bảng `patients` | Không thêm bảng | Trộn hồ sơ hành chính với cấu hình lâm sàng; khó thêm lịch sử thay đổi |

## Hệ quả
- Các màn hình (tổng quan, danh sách, cảnh báo) cho cùng kết quả; `TC-API-13`, `TC-API-14`, `TC-UNIT-04…06` và TC-08 kiểm chứng.
- Đổi ngưỡng làm thay đổi cả cảnh báo của lần đo cũ. Nhóm chấp nhận vì trang cảnh báo dùng để xem tình trạng hiện tại, không phải nhật ký.
- Chưa lưu lịch sử các lần đổi ngưỡng. Chưa có thông báo đẩy (B-16).
- Giá trị mặc định chỉ để trình diễn, chưa được bác sĩ thẩm định.
