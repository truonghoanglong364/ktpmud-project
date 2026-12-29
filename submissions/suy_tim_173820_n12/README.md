# CRE-HINT — suy_tim_173820_n12

> CRE-HINT giúp phòng khám tim mạch theo dõi bệnh nhân suy tim ngoại trú qua từng lượt khám: tiếp nhận và đo sinh hiệu, hàng đợi, bác sĩ khám với gợi ý AI-CDSS mô phỏng, công bố kết quả có kiểm soát (Privacy Gate) và theo dõi dùng thuốc tại nhà.

| | |
|---|---|
| Bản demo | https://cre-hint.onrender.com (Render gói miễn phí: lần mở đầu có thể mất khoảng 1 phút) |
| Mã nguồn gốc | https://github.com/truonghoanglong364/CRE-HINT · bản chụp trong [`src/`](src/) |
| Phiên bản dùng để chấm | **v1.1.0**, commit [`4bc427d`](https://github.com/truonghoanglong364/CRE-HINT/commit/4bc427d) (nhánh `main`, [PR #21](https://github.com/truonghoanglong364/CRE-HINT/pull/21)) |
| Tất cả sơ đồ (draw.io, 25 tab, không cần đăng nhập) | [**Mở bằng draw.io**](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&nav=1&edit=_blank#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Ftruonghoanglong364%2FCRE-HINT%2Fmain%2Fdocs%2FCRE-HINT_so-do.drawio) · [ảnh từng sơ đồ](report/so-do/README.md) |
| Tự kiểm và minh chứng | [Checklist tự kiểm](CHECKLIST_TU_KIEM.md) · [Mục lục minh chứng](MUC_LUC_MINH_CHUNG.md) |
| Video demo | [**Video demo 5 phút 13 giây** (Google Drive)](https://drive.google.com/file/d/116mHASgzGCK9C4WLY94iUZByHhyd2gyL/view?usp=sharing) · bản đầy đủ 11 phút: [Google Drive](https://drive.google.com/file/d/12l2FLTwja_LVEJzjqDhibc7sgyDbjvDN/view?usp=sharing) |
| Phiếu trả lời 10 câu | [`DANH_GIA_CUOI_KY.md`](DANH_GIA_CUOI_KY.md) (bản PDF kèm bảng thông tin nộp trên MS Teams) |
| Form khảo sát | https://docs.google.com/forms/d/1s9JXo7042qOLiGgBT28jEIW7aiACJ5QBTvFMHfblQeA/viewform |

## 1. Giới thiệu sản phẩm
- **Bài toán / người dùng đích:** bệnh nhân suy tim mạn đi khám định kỳ qua nhiều bộ phận; thông tin tiếp nhận, kết quả và kế hoạch theo dõi nằm rải rác, bác sĩ và nhân viên y tế khó biết lượt khám đang ở bước nào, bệnh nhân không biết khi nào có kết quả và uống thuốc ra sao. Người dùng: bác sĩ tim mạch, nhân viên y tế tiếp nhận, bệnh nhân.
- **Tính năng chính của MVP:**
  1. Tiếp nhận tại quầy: đo sinh hiệu (kiểm tra ngưỡng), chọn bác sĩ, cấp số thứ tự theo ngày; bệnh nhân thấy số và số người phía trước.
  2. Hàng đợi bác sĩ: gọi khám, bắt đầu khám, vắng mặt, phân loại ưu tiên.
  3. AI-CDSS **mô phỏng** 4 khối (chẩn đoán, xét nghiệm, điều trị, an toàn thuốc); bác sĩ chấp nhận, sửa hoặc từ chối có lý do từng khối.
  4. Kết luận có phiên bản (lưu nháp, khôi phục) và Privacy Gate: bệnh nhân chỉ thấy kết quả và đơn thuốc sau khi bác sĩ công bố.
  5. Đơn thuốc điện tử và nhật ký dùng thuốc; bác sĩ thấy tỉ lệ tuân thủ và cảnh báo tác dụng phụ.
  6. Ngưỡng cảnh báo riêng cho từng bệnh nhân và biểu đồ xu hướng sinh hiệu (thêm ở v1.1.0 từ kết quả khảo sát).
- **Demo:** [video 5 phút 13 giây](https://drive.google.com/file/d/116mHASgzGCK9C4WLY94iUZByHhyd2gyL/view?usp=sharing) (bản đầy đủ 11 phút: [link](https://drive.google.com/file/d/12l2FLTwja_LVEJzjqDhibc7sgyDbjvDN/view?usp=sharing)) · **Ảnh chụp:** [`report/screenshots/`](report/screenshots/) (18 màn hình của v1.1.0, chụp ngày 29/12/2026 trên máy cục bộ với dữ liệu mẫu)

## 2. Phạm vi MVP

Bảng "Đã làm / Chưa làm" đối chiếu với SRS ([`report/SRS_RTM.md`](report/SRS_RTM.md)):

| Trạng thái | Nội dung |
|---|---|
| ✅ Đã làm | Đăng ký/đăng nhập JWT, phân quyền 3 vai trò (FR-6.1, 6.2) · Mã bệnh nhân BNxxxx (FR-1.1) · Đặt lịch, tạo lượt tại quầy (FR-1.2) · Tiếp nhận, đo sinh hiệu, cấp số (FR-1.3) · Vòng đời lượt khám (FR-1.4) · Tra cứu, xuất bệnh án (FR-1.5) · Dữ liệu HIS/EMR mô phỏng, kiểm tra thiếu/trùng (FR-2.x) · AI-CDSS mô phỏng 4 khối + duyệt từng khối (FR-3.x) · Nháp, phiên bản, khôi phục, mẫu kết quả, công bố (FR-4.x) · Privacy Gate, thông báo (FR-5.1, 5.2, 5.4) · Đơn thuốc điện tử, nhật ký dùng thuốc, tỉ lệ tuân thủ · Lịch làm việc bác sĩ, ICD-10, SOAP, chỉ định xét nghiệm, tương tác thuốc, ký xác nhận · Ngưỡng cảnh báo theo bệnh nhân, biểu đồ xu hướng (FR-1.6) · Khoá tự đăng ký vai trò nội bộ, chặn dò mật khẩu · 35 test tự động, 8 kịch bản giao diện, CI · OpenAPI 58 endpoint · Triển khai Render + Turso |
| 🚧 Đang làm | Kiểm tra dữ liệu viện (FR-2.3): kết quả còn là giá trị cố định · Biểu đồ xu hướng gộp theo tuần/tháng ([`report/SURVEY.md`](report/SURVEY.md) §5) |
| ⬜ Chưa làm | Bệnh nhân tự gửi sinh hiệu tại nhà (FR-5.3 bị thay bằng nhân viên y tế nhập, xem [ADR-005](report/adr/ADR-005-sinh-hieu-do-nhan-vien-nhap.md)) · Quản trị tài khoản/danh mục qua giao diện (UC6, phần quản trị viên) · Thông báo đẩy ra điện thoại · Giới hạn bác sĩ theo lượt khám được giao · Phân trang · Kiểm thử tải trên bản triển khai · Quy trình khôi phục sao lưu đã diễn tập |
| 🚫 Ngoài phạm vi | Mô hình AI thật và kiểm định lâm sàng · Kết nối HIS/LIS/FHIR thật · Thiết bị đo tại nhà · Dữ liệu bệnh nhân thật |

Giới hạn, lỗi đã biết, ảnh hưởng và cách tạm xử lý: [`report/GIOI_HAN_LOI_DA_BIET.md`](report/GIOI_HAN_LOI_DA_BIET.md).

## 3. Kiến trúc & công nghệ

```mermaid
flowchart LR
  BN[Bệnh nhân] -->|HTTPS| SPA
  NV[Nhân viên y tế] -->|HTTPS| SPA
  BS[Bác sĩ] -->|HTTPS| SPA
  subgraph Render["Render Web Service"]
    SPA["React 19 SPA<br/>(frontend/dist)"] -->|REST JSON + JWT| API["Express 5 API<br/>backend/server.js<br/>58 endpoint"]
    API --> AI["AI-CDSS mô phỏng<br/>(luật cố định)"]
  end
  API -->|libSQL| DB[("Turso / SQLite<br/>19 bảng")]
  HIS["HIS/EMR mô phỏng"] -.->|payload JSON| API
```

- Ngôn ngữ/framework + phiên bản: Node.js ≥ 20 (CI dùng 22), Express 5.2, React 19.2, Vite 8, `@libsql/client` 0.14 (SQLite cục bộ hoặc Turso), jsonwebtoken 9, bcryptjs 3; kiểm thử bằng `node:test`; lint bằng oxlint.
- Kiến trúc: modular monolith, backend phục vụ luôn bản build frontend trên một cổng. Lý do và đánh đổi: [`report/adr/`](report/adr/). Sơ đồ C4 mức 1–3: tab 17, 18, 19 của [tệp draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&nav=1&edit=_blank#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Ftruonghoanglong364%2FCRE-HINT%2Fmain%2Fdocs%2FCRE-HINT_so-do.drawio).
- Cấu trúc thư mục `src/`:
  - `backend/server.js` (route, xác thực, phân quyền), `backend/database.js` (lược đồ, migration tự chạy, index, giao dịch), `backend/medications.js` (đơn thuốc, tuân thủ), `backend/alerts.js` (ngưỡng và cảnh báo), `backend/http.js` (định dạng lỗi, số liệu, chặn dò mật khẩu), `backend/seed.js` (dữ liệu mẫu), `backend/test/` (kiểm thử), `backend/scripts/` (benchmark)
  - `frontend/src/App.jsx` (điều hướng theo vai trò), `frontend/src/pages/` (18 trang)
  - `docs/openapi.yaml`, `docs/schema.sql`, `docs/CRE-HINT_so-do.drawio`; `scripts/` (chạy nhanh, kịch bản giao diện); `.github/workflows/ci.yml`

Tài liệu trong `report/`:

| Tài liệu | Tệp |
|---|---|
| Báo cáo cuối kỳ (bản công khai, đã ẩn họ tên, MSSV và mật khẩu) | [`BaoCao_CuoiKy_N12.pdf`](report/BaoCao_CuoiKy_N12.pdf), [`.docx`](report/BaoCao_CuoiKy_N12.docx) |
| Quy trình SDLC, timeline, artifact theo giai đoạn | [`SDLC.md`](report/SDLC.md) |
| SRS rút gọn, backlog, acceptance criteria, RTM | [`SRS_RTM.md`](report/SRS_RTM.md) |
| ADR và quản lý thay đổi | [`adr/`](report/adr/) |
| ERD, data dictionary, lịch sử dữ liệu | [`ERD.md`](report/ERD.md), [`schema.sql`](report/schema.sql) |
| Toàn vẹn, hiệu năng, bảo mật; **ma trận vai trò × chức năng, bảng OWASP** | [`DATA_INTEGRITY_SECURITY.md`](report/DATA_INTEGRITY_SECURITY.md) |
| **Tất cả sơ đồ** (ảnh xuất từ draw.io) | [`so-do/`](report/so-do/README.md) |
| **Giới hạn và lỗi đã biết** | [`GIOI_HAN_LOI_DA_BIET.md`](report/GIOI_HAN_LOI_DA_BIET.md) |
| Đặc tả API | [`openapi.yaml`](report/openapi.yaml), [`API_DESIGN.md`](report/API_DESIGN.md) |
| Báo cáo kiểm thử, coverage, benchmark | [`TEST_REPORT.md`](report/TEST_REPORT.md) |
| Đánh giá kết quả theo chỉ số | [`EVALUATION.md`](report/EVALUATION.md) |
| Khảo sát người dùng (ẩn danh) | [`SURVEY.md`](report/SURVEY.md) |
| Backlog sau đánh giá, roadmap | [`BACKLOG_ROADMAP.md`](report/BACKLOG_ROADMAP.md) |
| **Review chéo theo phân công: nhóm 27 (HFCARE, PR #90)** | [`ReviewCheo_N27.md`](report/ReviewCheo_N27.md) |
| Review bổ sung nhóm 07 (CardioCare, PR #98), làm trước khi có bảng phân công | [`PEER_REVIEW_N07.md`](report/PEER_REVIEW_N07.md) |
| Trả lời phản biện của giảng viên (22/12) | [`PHAN_BIEN.md`](PHAN_BIEN.md) |
| Phân công, đóng góp | [`CONTRIBUTIONS.md`](CONTRIBUTIONS.md) |
| Khai báo dùng AI | [`AI_USAGE.md`](AI_USAGE.md) |
| Slide bảo vệ | [`Slide_BaoVe_N12.pdf`](slides/Slide_BaoVe_N12.pdf), [`.pptx`](slides/Slide_BaoVe_N12.pptx) |
| Hướng dẫn sử dụng | [`HuongDanSuDung_N12.pdf`](report/HuongDanSuDung_N12.pdf), [`.docx`](report/HuongDanSuDung_N12.docx) |
| Poster A4 | [`Poster_N12.pdf`](report/Poster_N12.pdf) |

> **Bổ sung ngày 23/12/2026** theo yêu cầu của giảng viên: cập nhật báo cáo và slide, thêm hướng dẫn sử dụng và poster. Mã nguồn trong `src/` và phiếu trả lời 10 câu không đổi so với commit `6e0dd6c`. Các bản mềm trong repo dùng mã `TV1`–`TV3` thay họ tên, không có MSSV, email thành viên và mật khẩu demo; bản đầy đủ nằm trên MS Teams và Google Drive của lớp. `AI_USAGE.md` đã đính chính mục dữ liệu đưa vào AI và ghi xác nhận đổi khoá của bản demo.

> **Cập nhật ngày 29/12/2026** theo tiêu chuẩn đánh giá mới của giảng viên: mã nguồn lên v1.1.0; thêm tệp sơ đồ draw.io, bảng truy vết đủ màn hình và trạng thái, ma trận phân quyền, bảng OWASP, checklist tự kiểm và mục lục minh chứng; chụp lại toàn bộ ảnh giao diện; làm lại báo cáo, slide, hướng dẫn sử dụng và poster theo bản v1.1.0.

## 4. Cài đặt & cách sử dụng
**Yêu cầu môi trường:** Node.js 20 trở lên, npm, git. Không cần `.env` khi chạy cục bộ (thiếu `TURSO_DATABASE_URL` thì dùng file SQLite `backend/cre_hint.db`). Biến môi trường: xem [`src/.env.example`](src/.env.example); production bắt buộc `JWT_SECRET`.

**Chạy bằng một lệnh** (cài phụ thuộc, build, tạo dữ liệu mẫu, in mật khẩu demo ra màn hình, mở tại http://localhost:3000):

```bash
git clone https://github.com/truonghoanglong364/CRE-HINT.git && cd CRE-HINT   # hoặc: cd submissions/suy_tim_173820_n12/src
npm run demo
```

**Kiểm thử bằng một lệnh** (35 ca, CSDL tạm, không cần mạng):

```bash
npm test
```

Lệnh khác: `npm run dev` (Vite tự tải lại, http://localhost:5173), `npm run test:coverage` (độ phủ), `npm run bench --prefix backend` (truy vấn hàng đợi trên 20.000 lượt). `npm run demo` và `npm run seed` nạp lại dữ liệu mẫu, nên không chạy khi `backend/.env` trỏ tới CSDL thật.

**Tài khoản demo theo vai trò** (dữ liệu giả):

| Vai trò | Bản demo trực tuyến | Chạy cục bộ |
|---|---|---|
| Bác sĩ | `doctor@demo.vn` | `doctor@demo.vn` |
| Nhân viên y tế (tiếp nhận) | `reception@demo.vn` | `reception@demo.vn` |
| Bệnh nhân | `BN0013` | `BN0001`…`BN0009` (`BN0009` trống để đi hết luồng) |

Mật khẩu bản trực tuyến ghi trong bài nộp trên MS Teams, không ghi lên repo công khai. Mật khẩu cục bộ do lệnh `npm run demo` in ra; mã nguồn không chứa mật khẩu cố định. Toàn bộ tên, ngày sinh, địa chỉ trong dữ liệu mẫu là giả.

**Kịch bản sử dụng:**
1. **Tiếp nhận và hàng đợi:** `reception@demo.vn` → chọn lượt "Đã đăng ký" → nhập sinh hiệu, chọn bác sĩ → lượt chuyển "Đang chờ", được cấp số #n; nhập SpO2 = 150 bị từ chối. Bệnh nhân thấy số và số người phía trước. (TC-02; `TC-API-06`, `TC-API-07`)
2. **Khám, AI-CDSS mô phỏng, Privacy Gate:** `doctor@demo.vn` → Hàng đợi → Gọi → Bắt đầu → Hỗ trợ chuyên môn → nạp dữ liệu HIS mô phỏng → chạy gợi ý → duyệt 4 khối → lưu nháp (bệnh nhân chưa thấy) → sửa, lưu bản 2 → khôi phục bản 1 → Công bố (bệnh nhân thấy kết luận, đơn thuốc). (TC-03 đến TC-06; `TC-API-08`, `TC-API-09`)
3. **Dùng thuốc tại nhà:** bệnh nhân có đơn → mục Thuốc → đánh dấu đã uống hoặc bỏ liều (bắt buộc lý do) → bác sĩ thấy tỉ lệ tuân thủ và cảnh báo trong danh sách bệnh nhân. (`TC-API-10`)
4. **Ngưỡng cảnh báo riêng (mới):** bác sĩ → Hồ sơ bệnh nhân → BN0001 → đổi "Tăng cân từ" thành 1 kg trong 7 ngày → Lưu ngưỡng → cảnh báo tăng cân hiện ở hồ sơ, danh sách và trang cảnh báo. (TC-08; `TC-API-13`, `TC-API-14`)

## 5. Hướng phát triển Tuần 11–15
| Tuần | Mục tiêu | Đầu việc chính | Phụ trách (MSSV) | Tiêu chí hoàn thành | Trạng thái |
|:---:|---|---|---|---|:---:|
| 11 (từ 18/11) | Chốt MVP & CI | Thiết kế UI mới (PR #1), chuyển nhập sinh hiệu sang nhân viên y tế, seed dữ liệu demo | TV3, TV2 | Luồng tiếp nhận → khám → công bố chạy trên Render | ✅ |
| 12 | Kiểm thử & tích hợp | Đơn thuốc điện tử, nhật ký dùng thuốc, duyệt từng khối AI; báo cáo cuối kỳ v1 | TV2, TV1 | Bác sĩ thấy tỉ lệ tuân thủ; báo cáo nộp Drive 05/12 | ✅ |
| 13 | Bảo mật, hiệu năng & AI | Sửa API hồ sơ không xác thực, `/api/me`, giao dịch công bố, index + benchmark; tuyên bố giới hạn AI | TV2, TV1 | 15 test pass trên CI; benchmark có số liệu | ✅ |
| 14 | Review chéo & code freeze | Chạy 7 ca kiểm thử trên bản demo, ảnh giao diện, review chéo nhóm khác, khảo sát | TV1, TV3 | Bảng 6.1 có kết quả thực tế; bài review chéo nộp | ✅ |
| 15 | Nghiệm thu & bảo vệ | Video demo, slide bảo vệ, PR cuối kỳ, PHAN_BIEN.md | Cả nhóm | PR có CI xanh, nộp PDF trên Teams | ✅ |
| Sau T15 | Bản 1.1.0 | Ngưỡng cảnh báo từ khảo sát, sửa BUG-05/06, 35 test, sơ đồ draw.io, hồ sơ theo tiêu chuẩn mới | TV2 | 35/35 test, 8/8 kịch bản giao diện | ✅ |

Cột "Phụ trách" dùng mã thành viên thay cho MSSV vì repo công khai (đề cuối kỳ mục VIII.1); bảng ánh xạ mã ↔ thành viên nằm trong bài PDF trên MS Teams.

## 6. Nhóm & tuân thủ
- Mã nhóm: `173820_n12` · Thành viên (mã – GitHub – vai trò):
  - `TV1` – `ngnth26` – trưởng nhóm, BA, kiểm thử, báo cáo
  - `TV2` – `truonghoanglong364` – backend, thiết kế hệ thống, triển khai
  - `TV3` – `nguyentungf` – frontend, UI/UX, slide
  - Chi tiết đóng góp: [`CONTRIBUTIONS.md`](CONTRIBUTIONS.md). Lưu ý: 7 commit ngày 09/11/2026 trong CRE-HINT mang tên tác giả `nguyentien111203`, không phải thành viên nhóm; giải thích tại [`CONTRIBUTIONS.md`](CONTRIBUTIONS.md#commit-khong-thuoc-thanh-vien).
- Zero PII/PHI: toàn bộ dữ liệu trong repo và bản demo là synthetic do `seed.js` và quá trình kiểm thử tạo ra. Repo không chứa `.env`, khoá API, mật khẩu thật, MSSV, email cá nhân hay điểm số. AI-CDSS là mô phỏng, không dùng cho người bệnh thật (báo cáo mục 7).
- Công cụ AI đã dùng & phạm vi: [`AI_USAGE.md`](AI_USAGE.md).
- Dữ liệu lớn (>10MB): slide `.pptx` và báo cáo `.docx` bản đầy đủ vượt 10 MB nên bản trong repo đã nén ảnh; bản gốc nằm trên Drive của lớp.

## Cấu trúc thư mục bài nộp
- `report/` — báo cáo cuối kỳ, hướng dẫn sử dụng, poster, SDLC, SRS/RTM, ADR, ERD, schema, OpenAPI, test report, đánh giá, khảo sát, backlog, review chéo
- `src/` — bản chụp mã nguồn CRE-HINT tại commit ghi ở đầu README
- `slides/` — slide bảo vệ (PDF, PPTX)
- `CHECKLIST_TU_KIEM.md` — tự kiểm trước khi nộp · `MUC_LUC_MINH_CHUNG.md` — minh chứng cho mức Xuất sắc
- `DANH_GIA_CUOI_KY.md` — phiếu trả lời 10 câu · `AI_USAGE.md` · `CONTRIBUTIONS.md`
