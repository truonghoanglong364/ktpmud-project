# Đánh giá kết quả project theo chỉ số — CRE-HINT

Mục tiêu ban đầu lấy từ SRS v1.0 (báo cáo mục 3) và kế hoạch (mục 2.5). Số liệu đo trên v1.1.0 (`777e8e0`) ngày 29/12/2026 trừ khi ghi khác. Chỉ số người dùng lấy từ khảo sát 13 phản hồi ngày 19/12/2026 ([SURVEY.md](SURVEY.md)).

## 1. Chỉ số chức năng

| Mục tiêu | Chỉ số | Phương pháp đo | Kết quả | Kết luận |
|---|---|---|---|---|
| Đáp ứng yêu cầu bắt buộc (Must) | % FR mức M được triển khai và có kiểm chứng | Đếm trong RTM ([SRS_RTM.md](SRS_RTM.md)) | 19/21 FR mức M xong (90%); FR-2.3 một phần (kiểm tra dữ liệu viện là giá trị cố định); FR-5.3 thay bằng luồng nhân viên nhập (ADR-005) | Đạt phần lớn. Bản trước ghi 20/21 vì tính FR-2.3 là xong; đã rà lại mã và hạ xuống |
| Luồng nghiệp vụ cốt lõi chạy được | Số kịch bản giao diện đạt / tổng | v1.1.0: `scripts/ui-walkthrough.js` trên Chromium, máy cục bộ. v1.0: chạy tay trên Render 19/12 | v1.1.0: 8/8; v1.0: 7/7 | Đạt; v1.1.0 chưa chạy lại trên Render |
| Phủ yêu cầu bằng test tự động | Số FR có ít nhất 1 test tự động | RTM | 27/27 FR có ít nhất một test API (v1.0: 18/25); chức năng ngoài SRS như ICD-10, xét nghiệm, SOAP chưa có | Đạt |
| Phạm vi so với tài liệu | Số bảng và endpoint thực tế so với báo cáo | Sinh tự động từ mã | 19 bảng, 58 endpoint | Khớp; `TC-API-22` tự so OpenAPI với mã ở mỗi lần chạy CI |

## 2. Chỉ số chất lượng kỹ thuật

| Mục tiêu | Chỉ số | Phương pháp đo | Kết quả | Kết luận |
|---|---|---|---|---|
| Không hồi quy khi sửa | Test tự động pass trên CI | GitHub Actions trên [PR #21](https://github.com/truonghoanglong364/CRE-HINT/pull/21) | 31/31 pass; frontend lint + build pass; `npm audit` 0 lỗ hổng | Đạt (từ 19/12) |
| Độ phủ mã backend | % dòng | `npm run test:coverage` | `server.js` 80,6% (v1.0: 59,5%), `alerts.js` 100%, `http.js` 96,2%, `medications.js` 95,8%, `database.js` 91,3% | Luồng chính được phủ; chức năng phụ chưa |
| NFR-01 hiệu năng | p95 API hàng đợi, danh sách BN < 500 ms | `scripts/bench-api.js`, 200 lượt, cục bộ | p95 3,9 ms và 6,1 ms (cục bộ, n = 200 mỗi API) | Đạt cục bộ; **chưa đo trên Render/Turso** nên không kết luận cho production |
| Khả năng mở rộng truy vấn | Thời gian truy vấn hàng đợi theo số lượt khám | `npm run bench` | 20.000 lượt: 0,10 ms có index, 1,19 ms không index | Index có tác dụng rõ (≈ 12 lần; ≈ 40 lần với 100.000 lượt, đo 19/12) |
| NFR-02, NFR-05 bảo mật | Số lỗi kiểm soát truy cập còn mở | Rà mã + test | BUG-04 đã sửa; tự đăng ký vai trò nội bộ đã khoá; đã chặn dò mật khẩu. Còn mở: bác sĩ thao tác được mọi lượt, chưa có nhật ký truy cập | Đạt một phần, xem [bảng OWASP](DATA_INTEGRITY_SECURITY.md#42-đối-chiếu-owasp-top-102025-rút-gọn) |
| Phụ thuộc an toàn | Số lỗ hổng `npm audit` | `npm audit` | 0 ở cả hai gói (29/12); trước 19/12 có 6 | Đạt; chạy trong CI |
| NFR-04 tải trang | Kích thước bundle | `npm run build` | JS 384 KB (gzip 104 KB), CSS 47 KB | Hợp lý; chưa đo thời gian tải thực |
| Tái lập | Người lạ cài và chạy được không cần bí mật | Clone mới rồi chạy `npm run demo`; CI chạy trên máy sạch | Một lệnh chạy, một lệnh test; không cần `.env` | Đạt |

## 3. Chỉ số tác động người dùng / nghiệp vụ

| Mục tiêu | Chỉ số | Phương pháp đo | Kết quả | Kết luận |
|---|---|---|---|---|
| Nhân viên y tế thấy hữu ích | Điểm trung bình câu hỏi mức độ hữu ích (thang 1–5) | Google Form, phản hồi ẩn danh | 4,08/5; 10/13 chấm 4–5 (nhóm tim mạch 4,13, n = 8) | Đạt mục tiêu ≥ 4 nhưng chấm trên mô tả, chưa sau dùng thử |
| Luồng tiếp nhận rõ ràng | % người trả lời đồng ý thời điểm chuyển lượt sang bác sĩ là sau khi đo sinh hiệu | Google Form | 9/13 (69%) chọn vào hàng đợi sau khi bệnh nhân đến/được tiếp nhận | Thiết kế hiện tại được đa số ủng hộ; giữ nguyên |
| Nhắc thuốc, tái khám | Mức ưu tiên người dùng chấm cho nhắc uống thuốc và nhắc tái khám | Google Form | Nhắc thuốc 3,92/5, nhắc tái khám 4,00/5 | Cần thiết; nhắc tự động qua điện thoại chưa có (B-16) |
| Bác sĩ kiểm soát AI | % khối gợi ý cần bác sĩ duyệt trước khi dùng | Thiết kế + test | 100% (không có đường nào đưa gợi ý tới bệnh nhân khi chưa duyệt và chưa công bố) | Đạt theo thiết kế |
| Thời gian một lượt khám | Thời gian từ tiếp nhận đến công bố | Không đo | **Không có dữ liệu** | Không kết luận; cần thử với người dùng thật |

## 4. Kết luận chung

- Về **chức năng** và **kỹ thuật**, sản phẩm đạt mục tiêu MVP: luồng tiếp nhận → khám → AI mô phỏng có duyệt → công bố → theo dõi thuốc chạy được trên Internet, có test tự động và CI.
- Nhóm **không** khẳng định tác động lâm sàng hay tiết kiệm thời gian: chưa có người dùng thật dùng hệ thống trong công việc, khảo sát 13 người chỉ phản ánh ý kiến trên mô tả quy trình, mẫu nhỏ và không ngẫu nhiên. Ưu tiên số 1 người dùng chọn là cảnh báo bất thường (11/13); v1.1.0 đã đổi ngưỡng cố định sang ngưỡng theo bệnh nhân, nhưng chưa hỏi lại người trả lời.
- Hai chỉ số quan trọng còn thiếu: p95 trên production và kết quả khảo sát sau khi dùng thử. Cả hai nằm trong backlog ưu tiên cao ([BACKLOG_ROADMAP.md](BACKLOG_ROADMAP.md)).
