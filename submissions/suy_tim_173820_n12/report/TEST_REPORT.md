# Báo cáo kiểm thử — CRE-HINT v1.1.0

| Lớp kiểm thử | N | Kết quả | Môi trường, thời gian |
|---|---|---|---|
| Test tự động (`npm test`) | 35 ca: 29 API, 6 đơn vị | **35/35 đạt** | Node 22, SQLite tạm, 29/12/2026 |
| Kịch bản giao diện (`scripts/ui-walkthrough.js`) | 8 kịch bản, 18 ảnh | **8/8 đạt** | Chromium, máy cục bộ, SQLite, 29/12/2026 |
| Kiểm thử tay v1.0 | 7 ca | 7/7 đạt | Bản Render, 19/12/2026 |

Mã nguồn được kiểm: `src/` = CRE-HINT [`4bc427d`](https://github.com/truonghoanglong364/CRE-HINT/commit/4bc427d) (v1.1.0). **Chưa chạy lại trên Render và Turso** cho v1.1.0.

**Chiến lược:** test tích hợp API là lớp chính, vì luật nghiệp vụ nằm ở server và CSDL; test đơn vị cho phần tính toán thuần (ngưỡng cảnh báo, dòng thuốc, ngày); 8 kịch bản trình duyệt cho luồng chính. Phần chỉ kiểm bằng mắt là bố cục và chữ trên giao diện, qua 18 ảnh. Mỗi lần chạy tạo CSDL tạm riêng rồi xoá, không đụng dữ liệu demo.

## 1. Tái lập

```bash
cd src
npm test                    # 35 ca, không cần mạng, không cần .env
npm run test:coverage       # kèm độ phủ
npm run bench --prefix backend
SEED_PASSWORD=... node backend/scripts/bench-api.js 200
SEED_PASSWORD=... node scripts/ui-walkthrough.js <thư mục ảnh>   # cần gói playwright
```

CI ([`ci.yml`](../src/.github/workflows/ci.yml)) chạy test kèm độ phủ, lint, build, `npm audit`, 8 kịch bản giao diện trên Chromium và dựng Docker Compose cho mỗi pull request và mỗi lần đẩy lên `main`. Kết quả: [tab Checks của PR #21](https://github.com/truonghoanglong364/CRE-HINT/pull/21/checks).

## 2. Test tự động

| ID | Nội dung | Yêu cầu | Kết quả |
|---|---|---|---|
| TC-API-01 | Health check | — | Pass |
| TC-API-02 | Đăng nhập bằng mã BN; sai mật khẩu 401; thiếu dữ liệu 400 | FR-6.1 | Pass |
| TC-API-03 | `/api/me` trả 200 và đúng họ tên, mã BN (hồi quy BUG-01) | FR-6.1 | Pass |
| TC-API-04 | Sửa hồ sơ: không token 401, người khác 403, chính mình 200 (hồi quy BUG-04) | FR-6.2 | Pass |
| TC-API-05 | Bệnh nhân gọi API bác sĩ 403, xem sinh hiệu người khác 403 | FR-6.2 | Pass |
| TC-API-06 | Tiếp nhận: SpO2 150 → 400, hợp lệ → `waiting` số 1, tiếp nhận lại → 409 | FR-1.3 | Pass |
| TC-API-07 | Hai tiếp nhận đồng thời nhận hai số khác nhau | FR-1.3 | Pass (xem ghi chú) |
| TC-API-08 | Privacy Gate: nháp bị ẩn, công bố xong thấy kết luận và 1 thuốc, có ≥ 2 phiên bản | FR-4.2, 4.5, 5.2 | Pass |
| TC-API-09 | AI-CDSS: thiếu HIS → 400, `simulated = true`, từ chối thiếu lý do → 400, accept-all → `accepted` | FR-2.x, 3.x | Pass |
| TC-API-10 | Ghi liều: thuốc người khác 404, bỏ liều thiếu lý do 400, đã uống 200 | FR-5.5 (đề xuất) | Pass |
| TC-API-11 | Giao dịch: lỗi sau khi ghi → rollback, số phiên bản không đổi | FR-4.5 | Pass |
| TC-API-12 | Lượt đã tiếp nhận cho ngày khác: hàng đợi bác sĩ hôm nay báo số lượt chờ ở ngày đó; xem đúng ngày thì thấy lượt | FR-1.3, FR-1.4 | Pass |
| TC-API-13 | Cảnh báo cân nặng theo mức tăng, không theo một mốc chung | FR-1.6 | Pass |
| TC-API-14 | Bác sĩ chỉnh ngưỡng, đặt lại mặc định; vai trò khác bị chặn | FR-1.6 | Pass |
| TC-API-15 | Lịch làm việc bác sĩ tải được (hồi quy BUG-06) | — | Pass |
| TC-API-16 | Soạn lại sau công bố, bệnh nhân vẫn thấy bản đã công bố (hồi quy BUG-05) | FR-4.5, 5.2 | Pass |
| TC-API-17 | Mọi lỗi có dạng `{ code, message }` | — | Pass |
| TC-API-18 | Health check báo phiên bản, CSDL, số liệu yêu cầu | — | Pass |
| TC-API-19 | Sai mật khẩu 10 lần thì bị chặn, tài khoản khác không ảnh hưởng | FR-6.1 | Pass |
| TC-API-20 | 22 API nội bộ từ chối yêu cầu không token và sai vai trò | FR-6.2 | Pass |
| TC-API-21 | Tự đăng ký vai trò nội bộ bị chặn khi thiếu hoặc sai mã mời | FR-6.1 | Pass |
| TC-API-22 | `openapi.yaml` và `server.js` có cùng tập endpoint | — | Pass |
| TC-API-23 | Gọi, bắt đầu, vắng mặt; thông báo đến đúng người | FR-1.2, 1.4, 5.1, 5.4 | Pass |
| TC-API-24 | Khôi phục phiên bản đúng nội dung, đơn thuốc, ngày tái khám | FR-4.2, 4.3 | Pass |
| TC-API-25 | Tạo, sửa, dùng, xoá mẫu kết quả; xuất bệnh án | FR-1.5, 4.4, 6.3 | Pass |
| TC-API-26 | Phân trang danh sách bệnh nhân: `limit`, `offset`, `total`; giá trị sai → 400 | FR-1.5 | Pass |
| TC-API-27 | Mỗi yêu cầu có `X-Request-Id`; log JSON không chứa query và token | — | Pass |
| TC-API-28 | Sao lưu rồi khôi phục vào CSDL trống: dữ liệu giống hệt; không ghi đè khi thiếu `--force` | — | Pass |
| TC-API-29 | Bảng truy vết: 27 yêu cầu đều có test tự động, mã test và bảng đều tồn tại | Mọi FR | Pass |
| TC-UNIT-01 | `normalizeItems` chuẩn hoá dòng thuốc, lọc buổi lạ | FR-4.1 | Pass |
| TC-UNIT-02 | `normalizeItems` từ chối thiếu tên, thiếu buổi, số ngày ngoài 1–365 | FR-4.1 | Pass |
| TC-UNIT-03 | `addDays` qua tháng, qua năm | — | Pass |
| TC-UNIT-04 | `evaluateVitals` đúng tại biên của từng ngưỡng | FR-1.6 | Pass |
| TC-UNIT-05 | Cân nặng so với lần đo trước hoặc cân nặng mục tiêu | FR-1.6 | Pass |
| TC-UNIT-06 | `normalizeThresholds`: bỏ trống dùng mặc định, ngoài khoảng bị từ chối | FR-1.6 | Pass |

<details><summary>Đầu ra thật của lần chạy 29/12/2026</summary>

```
ok 1 - TC-UNIT-04 evaluateVitals: đúng tại biên của từng ngưỡng mặc định
ok 2 - TC-UNIT-05 evaluateVitals: cân nặng so với lần đo trước hoặc cân nặng mục tiêu
ok 3 - TC-UNIT-06 normalizeThresholds: bỏ trống dùng mặc định, ngoài khoảng bị từ chối
ok 4 - TC-API-01 health check trả 200
ok 5 - TC-API-02 đăng nhập bằng mã bệnh nhân; sai mật khẩu trả 401
ok 6 - TC-API-03 /api/me trả thông tin người dùng (hồi quy lỗi 500 cũ)
ok 7 - TC-API-04 sửa hồ sơ bệnh nhân cần đăng nhập và đúng chủ hồ sơ
ok 8 - TC-API-05 phân quyền: bệnh nhân không xem được danh sách bệnh nhân hay chỉ số người khác
ok 9 - TC-API-06 tiếp nhận: kiểm tra sinh hiệu, cấp số, chặn tiếp nhận hai lần
ok 10 - TC-API-07 hai quầy tiếp nhận cùng lúc không cấp trùng số thứ tự
ok 11 - TC-API-08 Privacy Gate: bệnh nhân không thấy bản nháp, chỉ thấy sau khi công bố
ok 12 - TC-API-09 AI-CDSS: bác sĩ từ chối gợi ý phải ghi lý do
ok 13 - TC-API-10 bệnh nhân ghi nhận liều thuốc của mình; không ghi được thuốc người khác
ok 14 - TC-API-11 giao dịch công bố: lỗi giữa chừng thì không ghi gì (rollback)
ok 15 - TC-API-12 lượt khám ngày khác đã tiếp nhận: hàng đợi bác sĩ báo ngày còn bệnh nhân chờ
ok 16 - TC-API-13 cảnh báo cân nặng theo mức tăng, không theo một mốc chung
ok 17 - TC-API-14 bác sĩ chỉnh ngưỡng theo bệnh nhân; đặt lại về mặc định; vai trò khác bị chặn
ok 18 - TC-API-15 lịch làm việc bác sĩ tải được (hồi quy BUG-06)
ok 19 - TC-API-16 sửa nháp sau công bố: bệnh nhân vẫn thấy bản đã công bố (hồi quy BUG-05)
ok 20 - TC-API-17 mọi lỗi có dạng { code, message }
ok 21 - TC-API-18 health check báo phiên bản, CSDL và số liệu yêu cầu
ok 22 - TC-API-19 đăng nhập sai 10 lần thì bị chặn tạm thời, tài khoản khác không bị ảnh hưởng
ok 23 - TC-API-20 phân quyền: mỗi API nội bộ từ chối yêu cầu không token và sai vai trò
ok 24 - TC-API-21 tự đăng ký vai trò bác sĩ/nhân viên y tế bị chặn khi thiếu hoặc sai mã mời
ok 25 - TC-API-23 vòng đời lượt khám và thông báo: gọi, bắt đầu, vắng mặt
ok 26 - TC-API-24 khôi phục phiên bản: đúng nội dung, đơn thuốc, ngày tái khám; tạo phiên bản mới
ok 27 - TC-API-25 mẫu kết quả: tạo, sửa, đếm lượt dùng, xoá; xuất bệnh án
ok 28 - TC-API-26 phân trang danh sách bệnh nhân: limit, offset, total; giá trị sai trả 400
ok 29 - TC-API-27 mỗi yêu cầu có mã X-Request-Id; log JSON không chứa query và token
ok 30 - TC-API-28 sao lưu rồi khôi phục vào CSDL trống: dữ liệu giống hệt, không ghi đè khi thiếu --force
ok 31 - TC-API-22 docs/openapi.yaml và server.js có cùng tập endpoint
ok 32 - TC-API-29 docs/traceability.md: mỗi yêu cầu có kiểm thử tự động, mã kiểm thử và bảng đều tồn tại
ok 33 - TC-UNIT-01 normalizeItems nhận dòng thuốc hợp lệ và lọc buổi uống lạ
ok 34 - TC-UNIT-02 normalizeItems từ chối thiếu tên thuốc, thiếu buổi uống, số ngày ngoài 1-365
ok 35 - TC-UNIT-03 addDays cộng ngày theo UTC, qua tháng
1..35
# tests 35
# pass 35
# fail 0
```
</details>

**Kiểm chứng test bắt được lỗi (19/12):** chạy bộ test trên `server.js` cũ (`5fb867e`) thì TC-API-03 và TC-API-04 thất bại, đúng hai lỗi BUG-01 và BUG-04.

**Ghi chú TC-API-07:** ca này cũng qua trên mã cũ, vì SQLite cục bộ chạy các câu lệnh lần lượt nên không tái hiện được tranh chấp. Việc cấp số trong một câu `UPDATE ... WHERE status = 'registered'` loại bỏ khoảng hở giữa đọc và ghi; rủi ro trên Turso qua mạng mới được lập luận, chưa đo.

## 3. Độ phủ (`npm run test:coverage`, 29/12/2026)

| Tệp | Dòng | Nhánh | Hàm | Dòng ở v1.0 |
|---|---|---|---|---|
| `alerts.js` | 100% | 100% | 90,9% | (chưa có) |
| `database.js` | 91,3% | 73,9% | 100% | 91,0% |
| `http.js` | 97,1% | 83,6% | 95,0% | (chưa có) |
| `medications.js` | 97,7% | 85,0% | 95,0% | 95,8% |
| `server.js` | 80,6% | 64,7% | 75,3% | 59,5% |

Phần `server.js` chưa phủ: thống kê bác sĩ, thêm/sửa lịch làm việc, ICD-10, SOAP, chỉ định xét nghiệm, tương tác thuốc, ký xác nhận và các nhánh lỗi 500. Frontend chưa có test đơn vị, chỉ có kịch bản giao diện.

## 4. Hiệu năng

Đo trên container 4 nhân, Node 22.24, SQLite, dữ liệu seed, 29/12/2026. Mỗi API gọi 200 lần tuần tự (`scripts/bench-api.js`):

| API | n | p50 (ms) | p95 (ms) | max (ms) |
|---|---|---|---|---|
| GET /api/visits/queue (bác sĩ) | 200 | 2,3 | 4,4 | 18,1 |
| GET /api/patients (bác sĩ) | 200 | 3,1 | 6,2 | 9,5 |
| GET /api/visits/mine (bệnh nhân) | 200 | 1,6 | 2,1 | 8,0 |
| GET /api/medications/mine (bệnh nhân) | 200 | 1,3 | 1,8 | 5,6 |

`GET /api/health` sau 802 yêu cầu của lần đo: p50 1,5 ms, p95 3,1 ms, 0 lỗi 5xx.

### Benchmark truy vấn hàng đợi

`npm run bench` đo truy vấn hàng đợi một ngày (trung bình 50 lần) khi có và khi ép bỏ index `idx_visits_date_queue`:

| Số lượt khám giả lập | Có index | Không index | Ngày đo |
|---|---|---|---|
| 20.000 | 0,09 ms (`SEARCH … USING INDEX`) | 1,20 ms (`SCAN` + `TEMP B-TREE`) | 29/12 |
| 100.000 | 0,17 ms | 6,86 ms | 19/12 (v1.0) |

Giới hạn: đây là số đo cục bộ, gọi tuần tự, không phải thử tải. Bản Render dùng Turso qua mạng và gói miễn phí ngủ khi không có truy cập, nên **chưa** khẳng định NFR-01 (p95 < 500 ms) cho bản triển khai. Từ v1.1, mở https://cre-hint.onrender.com/api/health để xem p50/p95 thật của bản đang chạy.

## 5. Kiểm thử luồng chính

### 5.1. Bản v1.1.0 trên trình duyệt (29/12/2026, tự động)

Dữ liệu seed, chạy một lượt từ đầu đến cuối. Không có lỗi JavaScript hay HTTP 5xx.

| Mã | Kịch bản | Kết quả ngày 29/12/2026 | Ảnh |
|---|---|---|---|
| TC-01 | Ba vai trò đăng nhập | Đạt. Vào đúng màn hình; token bệnh nhân gọi hàng đợi bác sĩ nhận 403 | [01-dang-nhap.png](screenshots/01-dang-nhap.png) |
| TC-02 | Đặt lịch, tiếp nhận, cấp số | Đạt. BN0009 được cấp số #7, bệnh nhân thấy số | [05-nhap-sinh-hieu.png](screenshots/05-nhap-sinh-hieu.png) |
| TC-03 | Gọi khám | Đạt. waiting → called → in_progress | [06-hang-doi.png](screenshots/06-hang-doi.png) |
| TC-04 | AI-CDSS mô phỏng | Đạt. 4 khối gợi ý, đồng ý 4/4 | [07-ai-cdss.png](screenshots/07-ai-cdss.png) |
| TC-05 | Lưu nháp, khôi phục phiên bản | Đạt. Bản 1 về đúng nội dung và ngày tái khám | [08-ket-luan-phien-ban.png](screenshots/08-ket-luan-phien-ban.png) |
| TC-06 | Privacy Gate | Đạt. Nháp bị ẩn; công bố xong bệnh nhân thấy kết luận | [09-ket-qua-kham.png](screenshots/09-ket-qua-kham.png) |
| TC-07 | Lịch sử sinh hiệu | Đạt. Hiện các lần đo tại quầy | [13-lich-su-sinh-hieu.png](screenshots/13-lich-su-sinh-hieu.png) |
| TC-08 | Ngưỡng riêng theo bệnh nhân | Đạt. Đặt tăng 1 kg trong 7 ngày thì BN0001 có cảnh báo tăng cân | [15-nguong-va-xu-huong.png](screenshots/15-nguong-va-xu-huong.png) |

### 5.2. Bản v1.0 trên Render (19/12/2026, chạy tay)

Chạy trên https://cre-hint.onrender.com, commit `5fb867e`, tài khoản bệnh nhân demo BN0013. Đây là số liệu lịch sử của bản trước; ảnh cũ đã bỏ khỏi thư mục để ảnh trong bài khớp với v1.1.0.

| Mã | Kết quả mong đợi | Kết quả thực tế | Đánh giá |
|---|---|---|---|
| TC-01 | Bác sĩ vào đúng màn hình; bệnh nhân gọi API bác sĩ bị 403 | Đăng nhập bác sĩ 200, mở hàng đợi 200; sai mật khẩu 401; token bệnh nhân gọi `/api/visits/queue`, `/api/stats/doctor` → 403; token nhân viên gọi `/api/patients` → 403; không token 401 | Đạt |
| TC-02 | `waiting`, số liên tục, bệnh nhân thấy số và người chờ | Tạo lượt trực tiếp 201; tiếp nhận 200, số #1; lượt thứ hai số #2; tiếp nhận lại 409; bệnh nhân thấy #1, 0 người phía trước | Đạt |
| TC-03 | `waiting → called → in_progress` hoặc `absent` | Lượt #1 called → in_progress; lượt #2 called → absent; bệnh nhân nhận 2 thông báo | Đạt |
| TC-04 | Lưu dữ liệu viện; đủ 4 khối gợi ý | HIS valid, cảnh báo thiếu BNP/NT-proBNP, sinh hiệu lấy từ lần đo tại quầy; 4 khối; đồng ý toàn bộ → 4/4 | Đạt |
| TC-05 | 2 phiên bản; khôi phục đúng bản 1 | Bản #1 (Bisoprolol 2,5 mg), #2 (5 mg); khôi phục #1 đúng nội dung, sinh thêm #3 | Đạt |
| TC-06 | Nháp bị ẩn; công bố xong thấy đủ | Trước công bố các trường rỗng; sau công bố thấy kết luận, 2 thuốc, ngày tái khám, thông báo | Đạt |
| TC-07 | Sinh hiệu hợp lệ được lưu; vượt ngưỡng bị từ chối | SpO2 150 → 400; cân nặng 0 → 400; bộ hợp lệ lưu và hiện trong lịch sử | Đạt (kèm BUG-02) |

## 6. Lỗi phát hiện và xử lý

| Mã | Mô tả | Mức | Trạng thái | Bằng chứng |
|---|---|---|---|---|
| BUG-01 | `GET /api/me` luôn trả 500 | Trung bình | Đã sửa (v1.0) | TC-API-03 |
| BUG-02 | Tải lại trang thì Tổng quan bệnh nhân không có sinh hiệu | Thấp | Đã sửa (v1.0) | PR #2 |
| BUG-03 | Sau khôi phục phiên bản, ô "Hẹn ngày tái khám" để trống | Thấp | Không tái hiện được ở v1.1.0 | TC-API-24, TC-05 kiểm ngày tái khám |
| BUG-04 | `PUT /api/patients/:userId/profile` không cần đăng nhập | **Cao** | Đã sửa (v1.0) | TC-API-04 |
| BUG-05 | Soạn lại sau công bố làm bệnh nhân mất quyền xem kết quả | Trung bình | Đã sửa (v1.1.0) | TC-API-16 |
| BUG-06 | Trang Lịch làm việc trả lỗi 500 (sai dấu nháy trong SQL) | Trung bình | Đã sửa (v1.1.0) | TC-API-15, [ảnh](screenshots/18-lich-lam-viec.png) |
| BUG-07 | Giờ hiển thị lệch 7 tiếng vì đọc giờ UTC như giờ địa phương | Thấp | Đã sửa (v1.1.0) | `frontend/src/date.js` |

Giới hạn và ảnh hưởng: [GIOI_HAN_LOI_DA_BIET.md](GIOI_HAN_LOI_DA_BIET.md).

## 7. Chưa kiểm thử

- v1.1.0 trên Render/Turso, thử tải và p95 của bản triển khai.
- Quét bảo mật bằng công cụ (ZAP), kiểm thử xâm nhập.
- Trình duyệt khác Chromium; điện thoại thật.
- Khôi phục từ bản sao lưu Turso.
