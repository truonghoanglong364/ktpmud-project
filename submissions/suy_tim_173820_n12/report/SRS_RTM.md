# SRS rút gọn, backlog và ma trận truy vết (RTM) — CRE-HINT

Bản đầy đủ của SRS v1.0 (mô tả use case, sơ đồ BPC, use case, DFD, activity) nằm trong báo cáo [`BaoCao_CuoiKy_N12.pdf`](BaoCao_CuoiKy_N12.pdf) mục 3. Tệp này cập nhật trạng thái từng yêu cầu theo mã thật tại commit ghi trong [README](../README.md), và nối mỗi yêu cầu tới endpoint, bảng, mã nguồn, test.

Ký hiệu test: `TC-01…TC-08` là kịch bản giao diện; `TC-API-xx`, `TC-UNIT-xx` là test tự động trong [`src/backend/test/`](../src/backend/test/). Kết quả và cách chạy: [TEST_REPORT.md](TEST_REPORT.md).

## 1. Phạm vi MVP (project charter rút gọn)

- **Mục tiêu:** số hoá vòng đời một lượt khám ngoại trú của bệnh nhân suy tim, từ đăng ký đến công bố kết quả và theo dõi dùng thuốc, cho 3 vai trò.
- **Trong phạm vi:** UC1–UC5, phần đăng nhập/phân quyền của UC6, AI-CDSS dạng mô phỏng.
- **Ngoài phạm vi:** mô hình AI thật, kết nối HIS/LIS thật, thiết bị đo tại nhà, quản trị viên qua giao diện.
- **Ràng buộc:** 3 thành viên, 1 học kỳ, hạ tầng miễn phí (Render, Turso), dữ liệu synthetic (Zero PII/PHI).

## 2. Backlog sản phẩm (user story + acceptance criteria)

| ID | User story | Acceptance criteria (Given/When/Then rút gọn) | FR | Ưu tiên | Trạng thái |
|---|---|---|---|---|---|
| US-01 | Là **nhân viên y tế**, tôi muốn tiếp nhận bệnh nhân, đo sinh hiệu và cấp số để chuyển cho bác sĩ | Cho lượt `registered`: khi nhập đủ sinh hiệu hợp lệ và chọn bác sĩ → lượt thành `waiting`, có `queue_number` = lớn nhất trong ngày + 1; SpO2 ngoài 0–100 hoặc chỉ số ≤ 0 → 400; tiếp nhận lần hai → 409; hai quầy cùng lúc không trùng số | FR-1.3 | M | ✅ |
| US-02 | Là **bệnh nhân**, tôi muốn thấy số thứ tự và số người phía trước | Sau tiếp nhận, `GET /api/visits/mine` trả `queue_number` và `peopleAhead` | FR-5.1 | M | ✅ |
| US-03 | Là **bác sĩ**, tôi muốn gọi, bắt đầu khám hoặc báo vắng | Trạng thái đi `waiting → called → in_progress` hoặc `absent`; bệnh nhân nhận thông báo | FR-1.4, FR-5.4 | M | ✅ |
| US-04 | Là **bác sĩ**, tôi muốn xem gợi ý AI-CDSS và quyết định từng khối | Chưa có dữ liệu HIS → 400; có → 4 khối, `simulated = true`; từ chối thiếu lý do → 400; duyệt đủ 4 khối → `review_status` khác `pending` | FR-2.x, FR-3.x | M | ✅ |
| US-05 | Là **bác sĩ**, tôi muốn lưu nháp nhiều lần và khôi phục bản cũ | Mỗi lần lưu tạo một hàng `visit_versions`; khôi phục đưa nội dung cũ về và tạo phiên bản mới | FR-4.1–4.3 | M | ✅ |
| US-06 | Là **bệnh nhân**, tôi chỉ muốn thấy kết quả khi bác sĩ đã xác nhận | Trước `publish`: kết luận, đơn thuốc, ngày tái khám trả `null`; sau `publish`: đầy đủ, có thông báo | FR-4.5, FR-5.2, NFR-05 | M | ✅ |
| US-07 | Là **bệnh nhân**, tôi muốn đánh dấu đã uống / bỏ liều để bác sĩ theo dõi | Ghi liều cho thuốc của mình → 200; thuốc của người khác → 404; bỏ liều không lý do → 400; bác sĩ thấy % tuân thủ | (mới, đề xuất FR-5.5) | S | ✅ |
| US-08 | Là **bệnh nhân**, tôi muốn gửi chỉ số đo tại nhà | — | FR-5.3 | M | ⬜ Thay bằng US-01 ([ADR-005](adr/ADR-005-sinh-hieu-do-nhan-vien-nhap.md)) |
| US-09 | Là **người dùng**, tôi muốn đăng nhập và chỉ làm được việc của vai trò mình | Sai mật khẩu → 401; không token → 401; sai vai trò → 403; bệnh nhân không xem/sửa dữ liệu người khác | FR-6.1, FR-6.2 | M | ✅ |
| US-11 | Là **bệnh nhân**, tôi muốn đặt lịch khám; là **nhân viên y tế**, tôi muốn tạo lượt cho người đến trực tiếp | Đủ ngày, chuyên khoa, lý do → 201, lượt ở trạng thái `registered`; thiếu dữ liệu → 400; mã bệnh nhân không tồn tại → 404 | FR-1.2 | M | ✅ |
| US-12 | Là **bác sĩ**, tôi muốn đặt ngưỡng cảnh báo riêng cho từng bệnh nhân và xem xu hướng (từ khảo sát) | Lưu ngưỡng hợp lệ → 200, cảnh báo tính lại ngay ở hồ sơ, danh sách, trang cảnh báo; ngưỡng ngoài khoảng → 400; xoá → về mặc định; vai trò khác → 403; cân nặng cảnh báo theo mức tăng trong N ngày | FR-1.6 | S | ✅ |
| US-13 | Là **bác sĩ**, tôi muốn tìm bệnh nhân và xuất bệnh án | Tìm theo tên hoặc mã; xuất trả hồ sơ, sinh hiệu, lượt khám; không có bệnh nhân → 404 | FR-1.5 | S | ✅ |
| US-14 | Là **bác sĩ**, tôi muốn dùng lại mẫu kết quả | Tạo mẫu thiếu tên → 400; dùng mẫu tăng số lượt dùng; xoá thì không còn trong danh sách | FR-4.4, FR-6.3 | S | ✅ |
| US-10 | Là **quản trị viên**, tôi muốn quản lý tài khoản và danh mục | — | UC6 | C | ⬜ Chưa làm |

## 3. Trạng thái yêu cầu phi chức năng

| NFR | Nội dung | Cách đo | Kết quả | Bằng chứng |
|---|---|---|---|---|
| NFR-01 | API hàng đợi, danh sách bệnh nhân p95 < 500 ms | Benchmark cục bộ truy vấn hàng đợi 20.000 lượt | 0,09 ms/truy vấn có index; p95 HTTP cục bộ 4,4 ms (hàng đợi) và 6,2 ms (danh sách bệnh nhân), n = 200 mỗi API. **Chưa đo trên bản Render**; từ v1.1 `GET /api/health` trả p50/p95 của bản đang chạy | [TEST_REPORT.md §4](TEST_REPORT.md#4-benchmark-truy-vấn-hàng-đợi) |
| NFR-02 | bcrypt 10 vòng, JWT 12 giờ | Đọc mã | Đạt | [`server.js#L120`](../src/backend/server.js#L120), [`#L161`](../src/backend/server.js#L161) |
| NFR-03 | `PRAGMA foreign_keys = ON`, cascade | Đọc mã, lược đồ | Đạt một phần: bật FK, có CASCADE/SET NULL; chưa có RESTRICT cho danh mục | [`schema.sql`](schema.sql) |
| NFR-04 | Tải lần đầu < 2 s | Kích thước build | JS 384 KB (gzip 104 KB), CSS 47 KB. Chưa đo thời gian tải thực | `npm run build` |
| NFR-05 | Privacy Gate | Test tự động + giao diện | Đạt | `TC-API-08`, `TC-API-16`; TC-06 |

## 4. RTM

`S` = [`src/backend/server.js`](../src/backend/server.js). Cột "Màn hình" mở ảnh chụp trên v1.1.0. Cột "Kiểm chứng": `TC-API`, `TC-UNIT` chạy bằng `npm test`; `TC-0x` là kịch bản giao diện chạy bằng `scripts/ui-walkthrough.js` ([TEST_REPORT.md](TEST_REPORT.md)). Cột "Commit" là commit đưa chức năng vào mã.

| FR | User story | Ưu tiên | Mô tả | Màn hình | API · mã nguồn | Bảng | Kiểm chứng | Commit | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| FR-1.1 | US-09 | M | Liên kết hồ sơ, sinh mã BNxxxx | [Đăng ký; Danh sách bệnh nhân](screenshots/14-danh-sach-benh-nhan.png) | `POST /api/register; GET /api/patients` · [S#L120](../src/backend/server.js#L120) | users, patients | TC-API-02; TC-01 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong |
| FR-1.2 | US-11 | M | Đặt lịch, tạo lượt khám | [Đăng ký khám; Tiếp đón](screenshots/03-dang-ky-kham.png) | `POST /api/visits; POST /api/visits/reception` · [S#L378](../src/backend/server.js#L378) | visits | TC-API-06, 23; TC-02 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong |
| FR-1.3 | US-01 | M | Tiếp nhận, đo sinh hiệu, cấp số | [Nhập sinh hiệu](screenshots/05-nhap-sinh-hieu.png) | `POST /api/visits/:id/check-in` · [S#L644](../src/backend/server.js#L644) | visits, vitals | TC-API-06, 07, 12; TC-02 | [`c6c60ba`](https://github.com/truonghoanglong364/CRE-HINT/commit/c6c60ba) | ✅ Xong |
| FR-1.4 | US-03 | M | Gọi khám, bắt đầu, vắng mặt | [Hàng đợi](screenshots/06-hang-doi.png) | `POST /api/visits/:id/call, /start, /absent` · [S#L694](../src/backend/server.js#L694) | visits, notifications | TC-API-23; TC-03 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong |
| FR-1.5 | US-13 | S | Tra cứu và xuất bệnh án | [Hồ sơ bệnh nhân](screenshots/15-nguong-va-xu-huong.png) | `GET /api/patients; GET /api/patients/:userId/export` · [S#L1092](../src/backend/server.js#L1092) | patients, visits, vitals | TC-API-05, 25, 26; TC-08 | [`0c848fd`](https://github.com/truonghoanglong364/CRE-HINT/commit/0c848fd) | ✅ Xong |
| FR-1.6 | US-12 | S | Ngưỡng cảnh báo theo bệnh nhân, biểu đồ xu hướng (bổ sung từ khảo sát) | [Hồ sơ bệnh nhân; Cảnh báo](screenshots/15-nguong-va-xu-huong.png) | `GET, PUT, DELETE /api/patients/:userId/alert-thresholds` · [S#L297](../src/backend/server.js#L297) | alert_thresholds, vitals | TC-API-13, 14; TC-UNIT-04…06; TC-08 | [`aaeb30b`](https://github.com/truonghoanglong364/CRE-HINT/commit/aaeb30b) | ✅ Xong |
| FR-2.1 | US-04 | M | Tiếp nhận gói dữ liệu viện mô phỏng | [AI-CDSS](screenshots/07-ai-cdss.png) | `POST /api/visits/:id/mock-hospital-data` · [S#L472](../src/backend/server.js#L472) | hospital_data | TC-API-09; TC-04 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong. Dữ liệu mô phỏng |
| FR-2.2 | US-04 | M | Gắn dữ liệu với bệnh nhân và lượt khám | [AI-CDSS](screenshots/07-ai-cdss.png) | `GET /api/visits/:id/clinical-support` · [S#L453](../src/backend/server.js#L453) | hospital_data | TC-API-09; TC-04 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong |
| FR-2.3 | US-04 | M | Kiểm tra thiếu, sai, trùng dữ liệu | [AI-CDSS](screenshots/07-ai-cdss.png) | `POST /api/visits/:id/mock-hospital-data` · [S#L486](../src/backend/server.js#L486) | hospital_data | TC-API-09; TC-04 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | 🟡 Một phần. Kết quả kiểm tra là giá trị cố định, vì chưa có nguồn HIS thật |
| FR-3.1 | US-04 | M | Gợi ý chẩn đoán | [AI-CDSS](screenshots/07-ai-cdss.png) | `POST /api/visits/:id/ai-support` · [S#L492](../src/backend/server.js#L492) | ai_support | TC-API-09; TC-04 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong. Mô phỏng, văn bản cố định |
| FR-3.2 | US-04 | M | Gợi ý cận lâm sàng | [AI-CDSS](screenshots/07-ai-cdss.png) | `POST /api/visits/:id/ai-support` · [S#L492](../src/backend/server.js#L492) | ai_support | TC-API-09; TC-04 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong. Mô phỏng, văn bản cố định |
| FR-3.3 | US-04 | M | Gợi ý điều trị | [AI-CDSS](screenshots/07-ai-cdss.png) | `POST /api/visits/:id/ai-support` · [S#L492](../src/backend/server.js#L492) | ai_support | TC-API-09; TC-04 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong. Mô phỏng, văn bản cố định |
| FR-3.4 | US-04 | M | Rà soát an toàn thuốc | [AI-CDSS](screenshots/07-ai-cdss.png) | `POST /api/visits/:id/ai-support; POST /api/drug-interactions/check` · [S#L991](../src/backend/server.js#L991) | ai_support, drug_interactions | TC-API-09; TC-04 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong. Mô phỏng; tra tương tác trên 20 cặp thuốc |
| FR-3.5 | US-04 | M | Bác sĩ duyệt từng khối gợi ý | [AI-CDSS](screenshots/07-ai-cdss.png) | `PUT /api/visits/:id/ai-review/:block; POST …/accept-all` · [S#L541](../src/backend/server.js#L541) | ai_block_reviews | TC-API-09; TC-04 | [`5c1f6dd`](https://github.com/truonghoanglong364/CRE-HINT/commit/5c1f6dd) | ✅ Xong |
| FR-4.1 | US-05 | M | Nhập kết luận, đơn thuốc | [Kết luận](screenshots/08-ket-luan-phien-ban.png) | `PUT /api/visits/:id/draft` · [S#L576](../src/backend/server.js#L576) | visits, prescription_items | TC-API-08; TC-UNIT-01, 02; TC-05 | [`6cd3e4e`](https://github.com/truonghoanglong364/CRE-HINT/commit/6cd3e4e) | ✅ Xong |
| FR-4.2 | US-05 | M | Lưu nháp, lưu phiên bản | [Kết luận](screenshots/08-ket-luan-phien-ban.png) | `PUT /api/visits/:id/draft` · [S#L576](../src/backend/server.js#L576) | visit_versions | TC-API-08, 24; TC-05 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong |
| FR-4.3 | US-05 | M | Khôi phục phiên bản | [Kết luận](screenshots/08-ket-luan-phien-ban.png) | `POST /api/visits/:id/restore-version` · [S#L590](../src/backend/server.js#L590) | visit_versions | TC-API-24; TC-05 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong |
| FR-4.4 | US-14 | S | Áp dụng mẫu kết quả | [Kết luận](screenshots/08-ket-luan-phien-ban.png) | `GET /api/templates; POST /api/templates/:id/use` · [S#L1057](../src/backend/server.js#L1057) | result_templates | TC-API-25 | [`0c848fd`](https://github.com/truonghoanglong364/CRE-HINT/commit/0c848fd) | ✅ Xong |
| FR-4.5 | US-06 | M | Công bố kết quả (Privacy Gate) | [Kết luận; Kết quả khám](screenshots/09-ket-qua-kham.png) | `POST /api/visits/:id/publish` · [S#L603](../src/backend/server.js#L603) | visits, visit_versions, patient_medications, notifications | TC-API-08, 11, 16; TC-06 | [`def0b7c`](https://github.com/truonghoanglong364/CRE-HINT/commit/def0b7c) | ✅ Xong |
| FR-5.1 | US-02 | M | Xem số thứ tự, số người phía trước | [Đăng ký khám; Tổng quan bệnh nhân](screenshots/12-benh-nhan-tong-quan.png) | `GET /api/visits/mine` · [S#L394](../src/backend/server.js#L394) | visits | TC-API-23; TC-02 | [`e9ae2d7`](https://github.com/truonghoanglong364/CRE-HINT/commit/e9ae2d7) | ✅ Xong |
| FR-5.2 | US-06 | M | Chỉ xem kết quả đã công bố | [Kết quả khám](screenshots/09-ket-qua-kham.png) | `GET /api/visits/mine` · [S#L66](../src/backend/server.js#L66) | visits, visit_versions | TC-API-08, 16; TC-06 | [`aaeb30b`](https://github.com/truonghoanglong364/CRE-HINT/commit/aaeb30b) | ✅ Xong |
| FR-5.3 | US-08 | M | Bệnh nhân tự gửi sinh hiệu | [Lịch sử sinh hiệu (chỉ xem)](screenshots/13-lich-su-sinh-hieu.png) | `GET /api/vitals` · [S#L227](../src/backend/server.js#L227) | vitals | TC-API-05, 06; TC-07 | [`c6c60ba`](https://github.com/truonghoanglong364/CRE-HINT/commit/c6c60ba) | 🔁 Thay đổi. Nhân viên y tế đo tại quầy thay cho bệnh nhân tự nhập (ADR-005) |
| FR-5.4 | US-03 | S | Thông báo trong ứng dụng | [Biểu tượng chuông](screenshots/12-benh-nhan-tong-quan.png) | `GET /api/notifications; POST /api/notifications/:id/read` · [S#L744](../src/backend/server.js#L744) | notifications | TC-API-23 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong. Chưa có thông báo đẩy ra điện thoại (B-16) |
| FR-5.5 | US-07 | S | Theo dõi dùng thuốc | [Thuốc](screenshots/11-thuoc.png) | `GET /api/medications/mine; POST /api/medications/:id/doses` · [S#L336](../src/backend/server.js#L336) | patient_medications, medication_doses | TC-API-10; TC-UNIT-03 | [`6cd3e4e`](https://github.com/truonghoanglong364/CRE-HINT/commit/6cd3e4e) | ✅ Xong |
| FR-6.1 | US-09 | M | Đăng ký, đăng nhập JWT | [Đăng nhập; Đăng ký](screenshots/01-dang-nhap.png) | `POST /api/register; POST /api/login; GET /api/me` · [S#L161](../src/backend/server.js#L161) | users | TC-API-02, 03, 19, 21; TC-01 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong. Vai trò nội bộ cần mã mời |
| FR-6.2 | US-09 | M | Phân quyền theo vai trò | [Mọi màn hình](screenshots/01-dang-nhap.png) | `allowRoles trên 50 API; 5 API cần đăng nhập; 3 API công khai` · [S#L44](../src/backend/server.js#L44) | users | TC-API-04, 05, 20; TC-01 | [`cea862c`](https://github.com/truonghoanglong364/CRE-HINT/commit/cea862c) | ✅ Xong |
| FR-6.3 | US-14 | S | Quản lý mẫu kết quả dùng chung | [Kết luận](screenshots/08-ket-luan-phien-ban.png) | `POST, PUT, DELETE /api/templates` · [S#L1062](../src/backend/server.js#L1062) | result_templates | TC-API-25 | [`0c848fd`](https://github.com/truonghoanglong364/CRE-HINT/commit/0c848fd) | ✅ Xong |

**Tổng hợp:** 27 FR (25 trong SRS v1.0, thêm FR-5.5 và FR-1.6). Mức Must: 19/21 xong, 1 một phần (FR-2.3), 1 đã đổi cách thực hiện (FR-5.3). Mức Should: 6/6 xong. Cả 27 FR có ít nhất một test tự động ở tầng API; 23/27 có thêm kịch bản giao diện (thiếu FR-4.4, 5.4, 5.5, 6.3). FR-2.3 trước đây được ghi là "xong"; rà lại mã ngày 29/12 thấy kết quả kiểm tra là giá trị cố định nên hạ xuống "một phần".

## 5. Hai chuỗi truy vết chi tiết

### Chuỗi A — Bệnh nhân không được thấy kết luận chưa xác nhận (Privacy Gate)

| Mắt xích | Nội dung | Bằng chứng |
|---|---|---|
| Vấn đề người dùng | Bác sĩ sửa kết luận nhiều lần; nếu bệnh nhân đọc được bản nháp (chẩn đoán thử, liều chưa chốt) sẽ hoang mang hoặc uống sai thuốc | Báo cáo 2.1, 2.4 |
| Yêu cầu | FR-4.5, FR-5.2, NFR-05; user story US-06 | Mục 2–4 ở trên |
| Acceptance criteria | Trước publish: `exam_notes`, `result_text`, `prescription`, `follow_up_at` = `null`, `prescription_items` = `[]`; sau publish: đầy đủ + thông báo | US-06 |
| Thiết kế | `result_status` draft/published trên `visits`; bản chụp `visit_versions`; sequence diagram báo cáo 4.4; [ADR-004](adr/ADR-004-phien-ban-va-privacy-gate.md) | [ERD.md](ERD.md) |
| Mã nguồn / API / CSDL | `publicVisit()` [S#L66](../src/backend/server.js#L66); `GET /api/visits/mine` [S#L394](../src/backend/server.js#L394); `POST /api/visits/{id}/publish` trong giao dịch [S#L603](../src/backend/server.js#L603), [D#L34](../src/backend/database.js#L34); bảng `visits`, `visit_versions` | [openapi.yaml](openapi.yaml) `PatientVisit` |
| Test | `TC-API-08` (nháp bị ẩn, công bố xong thấy 1 thuốc, ≥ 2 phiên bản), `TC-API-11` (rollback), `TC-API-16` (soạn lại sau công bố); TC-06 trên giao diện | [api.test.js#L130](../src/backend/test/api.test.js#L130) |
| Kết quả demo | 19/12: trước công bố trả rỗng; sau công bố bệnh nhân BN0013 thấy kết luận, 2 thuốc, ngày tái khám 19/01/2027 | [screenshots/09-ket-qua-kham.png](screenshots/09-ket-qua-kham.png) (v1.1.0) |
| Khoảng trống | Bác sĩ khác vẫn sửa/công bố được lượt khám không phải của mình (B-02). Lỗi BUG-05 (soạn lại sau công bố làm bệnh nhân mất quyền xem) đã sửa ở v1.1: bệnh nhân vẫn thấy bản công bố gần nhất | [BACKLOG_ROADMAP.md](BACKLOG_ROADMAP.md) |

### Chuỗi B — Tiếp nhận và cấp số thứ tự không trùng

| Mắt xích | Nội dung | Bằng chứng |
|---|---|---|
| Vấn đề người dùng | Nhân viên y tế và bác sĩ không biết lượt khám đang ở bước nào; bệnh nhân không biết còn bao nhiêu người phía trước | Báo cáo 2.1 |
| Yêu cầu | FR-1.3, FR-5.1; US-01, US-02 | Mục 2–4 |
| Acceptance criteria | Số tăng dần theo ngày; sinh hiệu ngoài ngưỡng → 400; tiếp nhận lại → 409; đồng thời không trùng số | US-01 |
| Thiết kế | Activity diagram báo cáo Hình 3.11; [ADR-005](adr/ADR-005-sinh-hieu-do-nhan-vien-nhap.md); index `(visit_date, queue_number)` | [ERD.md](ERD.md) |
| Mã nguồn / API / CSDL | `parseVitals` [S#L215](../src/backend/server.js#L215); `check-in` [S#L644](../src/backend/server.js#L644); câu UPDATE nguyên tử [S#L660](../src/backend/server.js#L660); bảng `visits`, `vitals` | [openapi.yaml](openapi.yaml) |
| Test | `TC-API-06`, `TC-API-07`; TC-02 trên giao diện | [api.test.js#L101](../src/backend/test/api.test.js#L101) |
| Kết quả demo | 19/12: lượt 1 nhận số #1, lượt 2 số #2, tiếp nhận lại → 409, SpO2 = 150 → 400 | [screenshots/05-nhap-sinh-hieu.png](screenshots/05-nhap-sinh-hieu.png), [screenshots/06-hang-doi.png](screenshots/06-hang-doi.png) (v1.1.0) |
| Khoảng trống | `TC-API-07` cũng qua trên mã cũ (SQLite cục bộ xử lý tuần tự nên không tái hiện được tranh chấp); rủi ro trùng số trên Turso chỉ được lập luận, chưa đo được. Chưa có ràng buộc UNIQUE(visit_date, queue_number) vì dữ liệu cũ có thể đã trùng | [DATA_INTEGRITY_SECURITY.md](DATA_INTEGRITY_SECURITY.md) |
