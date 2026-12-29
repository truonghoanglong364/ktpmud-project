# Giới hạn và lỗi đã biết — CRE-HINT v1.1.0

Rà ngày 29/12/2026 trên commit [`4bc427d`](https://github.com/truonghoanglong364/CRE-HINT/commit/4bc427d). Hiện không có lỗi nào làm hỏng luồng khám chính trong 35 ca tự động và 8 kịch bản giao diện.

## 1. Giới hạn còn tồn tại

| # | Giới hạn | Ảnh hưởng | Cách tạm xử lý | Backlog |
|---|---|---|---|---|
| 1 | AI-CDSS trả văn bản cố định, giống nhau cho mọi bệnh nhân | Không có giá trị chẩn đoán | Giao diện ghi rõ "mô phỏng"; bác sĩ phải duyệt từng khối | Ngoài phạm vi |
| 2 | Kiểm tra thiếu/sai/trùng của dữ liệu viện là giá trị cố định (FR-2.3 một phần) | Không phát hiện được gói dữ liệu lỗi | Dữ liệu viện chỉ do hệ thống tự tạo | Ngoài phạm vi |
| 3 | Bác sĩ thao tác được mọi lượt khám | Có thể sửa nhầm hoặc xem hồ sơ của bác sĩ khác | Hàng đợi chỉ hiện lượt được giao | [B-02](https://github.com/truonghoanglong364/CRE-HINT/issues/4) |
| 4 | Chưa có nhật ký ai xem hồ sơ nào | Không truy được việc xem trái phép | Chỉ dùng dữ liệu giả | [B-06](https://github.com/truonghoanglong364/CRE-HINT/issues/8) |
| 5 | Token lưu ở `localStorage`, không thu hồi sớm | Lộ token thì dùng được tới 12 giờ | Đổi `JWT_SECRET` để huỷ mọi phiên | [B-06](https://github.com/truonghoanglong364/CRE-HINT/issues/8) |
| 6 | Giới hạn đăng nhập sai và số liệu health nằm trong bộ nhớ | Mất khi khởi động lại | Chạy một tiến trình | [B-06](https://github.com/truonghoanglong364/CRE-HINT/issues/8) |
| 7 | Giao diện tải toàn bộ danh sách bệnh nhân (API đã có `limit`, `offset`), còn truy vấn N+1 | Chậm khi có nhiều bệnh nhân | Dữ liệu demo nhỏ | [B-08](https://github.com/truonghoanglong364/CRE-HINT/issues/10) |
| 8 | Ngưỡng cảnh báo mặc định chưa được bác sĩ thẩm định | Có thể báo thừa hoặc thiếu | Bác sĩ chỉnh theo bệnh nhân | — |
| 9 | Chưa có thông báo đẩy ra điện thoại | Người dùng chỉ thấy khi mở ứng dụng | Chuông trong ứng dụng | [B-16](https://github.com/truonghoanglong364/CRE-HINT/issues/18) |
| 10 | Ngày uống thuốc tính theo UTC | Từ 0 đến 7 giờ sáng có thể ghi vào ngày hôm trước | Ghi liều sau 7 giờ | [B-11](https://github.com/truonghoanglong364/CRE-HINT/issues/13) |
| 11 | Render gói miễn phí ngủ khi không dùng | Lần mở đầu mất khoảng 1 phút | Mở trước khi demo | — |
| 12 | Chưa diễn tập khôi phục Turso; chưa đo p95 trên bản triển khai | Chưa biết thời gian khôi phục và độ trễ thật | Đã thử sao lưu, khôi phục trên SQLite (TC-API-28) | [B-09](https://github.com/truonghoanglong364/CRE-HINT/issues/11), [B-04](https://github.com/truonghoanglong364/CRE-HINT/issues/6) |

**Giới hạn kiến trúc, điểm sẽ vỡ trước khi tải tăng:** (1) `GET /api/patients` gọi báo cáo thuốc cho từng bệnh nhân, số truy vấn tăng theo số bệnh nhân; (2) một tiến trình Node duy nhất, bộ đếm đăng nhập sai nằm trong bộ nhớ nên chưa chạy được nhiều bản song song; (3) SQLite/Turso ghi tuần tự, nhiều quầy cùng tiếp nhận thì phải chờ nhau.

## 2. Lỗi

BUG-01 đến BUG-07: 6 lỗi đã sửa, BUG-03 không tái hiện được. Chi tiết: [TEST_REPORT.md mục 6](TEST_REPORT.md#6-lỗi-phát-hiện-và-xử-lý).

## 3. Ngoài phạm vi

Mô hình AI thật và kiểm định lâm sàng; kết nối HIS/LIS/FHIR thật; thiết bị đo tại nhà; dữ liệu bệnh nhân thật; giao diện quản trị tài khoản (US-10).
