# Toàn vẹn, hiệu năng và bảo mật dữ liệu — CRE-HINT

Phân tích hai luồng ghi quan trọng nhất: **tiếp nhận + cấp số** và **công bố kết quả + đồng bộ đơn thuốc**. Mã: [`server.js`](../src/backend/server.js), [`database.js`](../src/backend/database.js), [`medications.js`](../src/backend/medications.js).

## 1. Luồng tiếp nhận: `POST /api/visits/{id}/check-in`

Mã: [server.js#L644](../src/backend/server.js#L644)

```
nhân viên y tế ─► check-in
  1. authenticateToken + allowRoles('receptionist')         → 401 / 403
  2. SELECT visit; không có → 404; status ≠ registered → 409
  3. parseVitals(): số hữu hạn, > 0, SpO2 0–100            → 400
  4. bác sĩ phải tồn tại và có role = doctor               → 400
  5. UPDATE visits SET doctor_id, room, status='waiting',
       queue_number = (SELECT COALESCE(MAX(queue_number),0)+1 FROM visits WHERE visit_date = ?)
     WHERE id = ? AND status = 'registered'                 → changes = 0 ⇒ 409
  6. INSERT vitals (visit_id, recorded_by, ...)
  7. 2 thông báo (bệnh nhân, bác sĩ)
```

| Khía cạnh | Cách xử lý | Bằng chứng |
|---|---|---|
| Validation | `parseVitals` ở server (không tin giao diện); CHECK `status` trong CSDL | TC-API-06 |
| Truy cập đồng thời | **Trước 19/12:** đọc `MAX(queue_number)+1` rồi mới `UPDATE` ở hai câu riêng → hai quầy có thể cùng đọc một giá trị và cấp trùng số; tiếp nhận hai lần cùng lúc có thể ghi hai bộ sinh hiệu. **Sau:** cấp số trong cùng câu `UPDATE` (SQLite khoá ghi cho cả câu lệnh), điều kiện `status = 'registered'` biến bước 2 thành thao tác "giành quyền" nguyên tử | TC-API-07; [S#L660](../src/backend/server.js#L660) |
| Index | `idx_visits_date_queue (visit_date, queue_number)` phục vụ cả subquery `MAX` lẫn hàng đợi theo ngày | [D#L564](../src/backend/database.js#L564); benchmark ở dưới |
| Phân quyền | Chỉ `receptionist`; bác sĩ chỉ thấy lượt đã chuyển cho mình (`GET /api/visits/queue`) | TC-01, TC-API-20 |
| Rủi ro còn lại | Bước 5 và 6 chưa nằm trong một giao dịch: nếu INSERT sinh hiệu lỗi, lượt khám đã sang `waiting` mà không có sinh hiệu. Chưa có `UNIQUE(visit_date, queue_number)` vì CSDL production có thể đã có số trùng từ trước | Backlog B-05 |

## 2. Luồng công bố: `POST /api/visits/{id}/publish`

Mã: [server.js#L603](../src/backend/server.js#L603), [medications.js#L70](../src/backend/medications.js#L70), giao dịch [database.js#L34](../src/backend/database.js#L34)

Một lần công bố ghi vào 4 bảng: `visits` (trạng thái), `visit_versions` (bản chụp), `patient_medications` (dừng phác đồ cũ, thêm phác đồ mới), `medication_doses` (chuyển liều đã đánh dấu hôm nay sang thuốc mới nếu trùng). Trước 19/12 các lệnh chạy rời: lỗi giữa chừng có thể để lại kết quả đã công bố nhưng bệnh nhân **không còn thuốc nào đang dùng** (phác đồ cũ đã dừng, phác đồ mới chưa thêm).

Từ PR #2, toàn bộ chạy trong `db.transaction(...)` (`client.transaction('write')` của libSQL): lỗi ở bất kỳ câu nào → `ROLLBACK`. Thông báo cho bệnh nhân được gửi **sau** khi commit. Kiểm chứng: `TC-API-11` ép lỗi sau một lệnh ghi và xác nhận số phiên bản không đổi; `TC-API-08` kiểm tra luồng thành công.

Ghi liều thuốc idempotent: `UNIQUE(medication_id, dose_date, slot)` + `INSERT ... ON CONFLICT DO UPDATE`; bấm hai lần không tạo hai bản ghi ([M#L179](../src/backend/medications.js#L179)).

## 3. Hiệu năng

| Đo | Kết quả | Nguồn |
|---|---|---|
| Query plan hàng đợi | `SEARCH visits USING INDEX idx_visits_date_queue (visit_date=?)`; bỏ index thành `SCAN visits` + `USE TEMP B-TREE FOR ORDER BY` | `npm run bench` |
| Thời gian truy vấn hàng đợi | 20.000 lượt: 0,09 ms có index / 1,20 ms không index (v1.1, 29/12); 100.000 lượt: 0,17 ms / 6,9 ms (v1.0, 19/12) | [TEST_REPORT.md §4](TEST_REPORT.md#4-benchmark-truy-vấn-hàng-đợi) |
| HTTP cục bộ p95 | hàng đợi 4,4 ms, danh sách bệnh nhân 6,2 ms (n = 200 mỗi API, 29/12) | `scripts/bench-api.js` |
| Điểm nghẽn đã biết | `GET /api/patients` gọi `medicationReport` cho **từng** bệnh nhân (N+1 truy vấn); `visitDetails` đếm người phía trước cho từng lượt | Backlog B-08 |

Index thêm ngày 19/12: `idx_visits_date_queue`, `idx_visits_patient`, `idx_vitals_user`, `idx_vitals_visit`, `idx_notifications_user`, `idx_visit_versions_visit`, `idx_patient_meds_patient` ([D#L564](../src/backend/database.js#L564)). Tạo bằng `CREATE INDEX IF NOT EXISTS` nên chạy an toàn trên CSDL production đang có dữ liệu.

## 4. Bảo mật và phân quyền

### 4.1. Ma trận vai trò × chức năng

Quyền được kiểm ở server bằng `authenticateToken` ([server.js#L33](../src/backend/server.js#L33)) và `allowRoles` ([server.js#L44](../src/backend/server.js#L44)); ẩn nút trên giao diện chỉ để dễ dùng. ✓ = được phép, ✓* = chỉ dữ liệu của mình, – = trả 403.

| Chức năng | API chính | Khách | Bệnh nhân | Nhân viên y tế | Bác sĩ |
|---|---|:---:|:---:|:---:|:---:|
| Kiểm tra hoạt động, đăng nhập, bệnh nhân tự đăng ký | `/api/health`, `/api/login`, `/api/register` | ✓ | ✓ | ✓ | ✓ |
| Đăng ký tài khoản nội bộ | `POST /api/register` + mã mời | cần mã mời | cần mã mời | cần mã mời | cần mã mời |
| Đặt lịch, xem lượt khám và kết quả đã công bố | `POST /api/visits`, `GET /api/visits/mine` | – | ✓* | – | – |
| Lịch uống thuốc, ghi liều | `GET /api/medications/mine`, `POST /api/medications/:id/doses` | – | ✓* | – | – |
| Xem lịch sử sinh hiệu | `GET /api/vitals` | – | ✓* | ✓ | ✓ |
| Sửa hồ sơ hành chính | `PUT /api/patients/:userId/profile` | – | ✓* | ✓ | ✓ |
| Thông báo | `GET /api/notifications` | – | ✓* | ✓* | ✓* |
| Danh sách bác sĩ | `GET /api/doctors` | – | ✓ | ✓ | – |
| Tạo lượt tại quầy, đo sinh hiệu, cấp số | `POST /api/visits/reception`, `…/check-in` | – | – | ✓ | – |
| Hàng đợi, đổi mức ưu tiên | `GET /api/visits/queue`, `PUT …/priority` | – | – | ✓ | ✓ |
| Gọi khám, bắt đầu, vắng mặt | `POST /api/visits/:id/call`, `/start`, `/absent` | – | – | – | ✓ |
| Danh sách, hồ sơ, xuất bệnh án | `GET /api/patients`, `…/export` | – | – | – | ✓ |
| Ngưỡng cảnh báo theo bệnh nhân | `/api/patients/:userId/alert-thresholds` | – | – | – | ✓ |
| Dữ liệu viện mô phỏng, AI-CDSS, duyệt gợi ý | `…/mock-hospital-data`, `…/ai-support`, `…/ai-review` | – | – | – | ✓ |
| Kết luận, phiên bản, công bố, ký xác nhận | `…/draft`, `…/restore-version`, `…/publish`, `…/sign` | – | – | – | ✓ |
| Mẫu kết quả, xét nghiệm, ICD-10, tương tác thuốc | `/api/templates`, `…/lab-orders`, `/api/icd10` | – | – | – | ✓ |
| Lịch làm việc, lịch hẹn, thống kê | `/api/doctor-schedules`, `/api/appointments`, `/api/stats/doctor` | – | – | – | ✓ |

Khách (không token) nhận 401 ở mọi dòng ghi "–". Trong 58 API có 3 API công khai, 5 API chỉ cần đăng nhập và 50 API kiểm vai trò. `TC-API-20` gọi 22 API nội bộ với không token và với từng vai trò sai, tất cả trả 401 hoặc 403; `TC-API-04`, `TC-API-05`, `TC-API-10` kiểm quyền sở hữu dữ liệu.

### 4.2. Đối chiếu OWASP Top 10:2025 (rút gọn)

Tự rà mã nguồn v1.1.0 ngày 29/12/2026 theo [danh sách OWASP Top 10:2025](https://top10.owasp.org/2025/). Chưa quét bằng công cụ và chưa kiểm thử xâm nhập.

| Nhóm rủi ro | Biện pháp đã có | Bằng chứng | Còn hở |
|---|---|---|---|
| A01 Broken Access Control | `allowRoles` trên 50 API; bệnh nhân lấy id từ token; Privacy Gate; mã mời cho vai trò nội bộ | TC-API-04, 05, 08, 10, 16, 20, 21 | Bác sĩ thao tác được mọi lượt khám, kể cả của bác sĩ khác ([B-02](https://github.com/truonghoanglong364/CRE-HINT/issues/4)) |
| A02 Security Misconfiguration | Production dừng nếu thiếu `JWT_SECRET`; bí mật nằm ở biến môi trường | [server.js#L16](../src/backend/server.js#L16), `.env.example` | CORS mở cho mọi nguồn; chưa đặt header bảo mật như CSP ([B-06](https://github.com/truonghoanglong364/CRE-HINT/issues/8)) |
| A03 Software Supply Chain Failures | Khoá phiên bản bằng `package-lock.json`; `npm ci` và `npm audit` trong CI | 0 lỗ hổng ngày 29/12, [ci.yml](../src/.github/workflows/ci.yml) | Render dùng `npm install` thay cho `npm ci`; chưa có SBOM |
| A04 Cryptographic Failures | Mật khẩu băm bcrypt 10 vòng; HTTPS do Render cung cấp | [server.js#L120](../src/backend/server.js#L120) | Không mã hoá riêng dữ liệu sức khoẻ trong CSDL |
| A05 Injection | SQL tham số hoá; React tự escape, không dùng `dangerouslySetInnerHTML` | `prepare(...).run(...)` trong mã | Chưa có bộ kiểm tra dữ liệu vào chung cho mọi API |
| A06 Insecure Design | AI chỉ gợi ý, bác sĩ duyệt từng khối; công bố trong giao dịch; lưu phiên bản | [ADR-004](adr/ADR-004-phien-ban-va-privacy-gate.md), TC-API-09, 11 | Chưa có mô hình hoá mối đe doạ |
| A07 Authentication Failures | Sai mật khẩu 10 lần trong 15 phút thì chặn; token hết hạn sau 12 giờ | TC-API-19 | Token ở `localStorage`, không thu hồi sớm được; chưa có MFA; bộ đếm nằm trong bộ nhớ |
| A08 Software or Data Integrity Failures | Gộp qua PR có CI; `visit_versions` không bị sửa; băm SHA-256 khi ký | [PR #21](https://github.com/truonghoanglong364/CRE-HINT/pull/21), [server.js#L1017](../src/backend/server.js#L1017) | "Ký" là xác nhận bằng mật khẩu, không phải chữ ký số có chứng thư |
| A09 Security Logging and Alerting Failures | Log JSON mỗi yêu cầu (thời gian, mức, mã yêu cầu, vai trò), không ghi token hay nội dung; `/api/health` đếm lỗi 5xx | TC-API-18, 27 | Log chưa lưu lâu dài để tra ai xem hồ sơ nào, chưa có cảnh báo tự động ([B-06](https://github.com/truonghoanglong364/CRE-HINT/issues/8)) |
| A10 Mishandling of Exceptional Conditions | Mọi lỗi trả `{ code, message }`, không lộ stack; giao dịch hoàn tác khi lỗi | TC-API-11, 17 | Một số route không tự bắt lỗi, dựa vào bộ xử lý chung |

## 5. Sao lưu và khôi phục

| Môi trường | Phương án | Đã thử khôi phục? |
|---|---|---|
| Production (Turso) | Lệnh `backup`, `restore` ở dòng dưới chạy được với `TURSO_DATABASE_URL`; ngoài ra dựa vào tính năng khôi phục theo thời điểm của Turso (tạo CSDL mới từ một thời điểm trước; thời gian lưu tuỳ gói dịch vụ). Bản demo không có dữ liệu thật nên nhóm chấp nhận mức này | **Chưa** |
| SQLite (cục bộ, Docker) | `npm run backup` xuất toàn bộ 19 bảng ra JSON; `npm run restore -- <tệp>` nạp vào CSDL trống trong một giao dịch, kiểm khoá ngoại sau khi nạp ([backup.js](../src/backend/scripts/backup.js)) | **Có**: 29/12/2026, 213 dòng, khôi phục 90 ms, dữ liệu trùng khớp (TC-API-28) |
| Logic | `visit_versions` cho phép khôi phục nội dung kết luận bị sửa nhầm ngay trong ứng dụng | Có (TC-05) |

Rủi ro mất dữ liệu đã nhận diện: `ON DELETE CASCADE` từ `users` xoá toàn bộ lịch sử y tế; chưa có xoá mềm (xem [ERD.md](ERD.md)). Kế hoạch: diễn tập khôi phục Turso một lần và ghi lại thời gian (backlog B-09).
