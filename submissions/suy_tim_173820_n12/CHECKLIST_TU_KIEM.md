# Checklist tự kiểm — N12, CRE-HINT v1.1.0

Ngày rà: 29/12/2026. ✅ đạt · 🟡 đạt một phần · ⏳ TV2 xác nhận ngay trước khi nộp (cần mở trên máy của nhóm).

| # | Mục kiểm | Kết quả | Ghi chú |
|---|---|:---:|---|
| 1 | Mở được link demo https://cre-hint.onrender.com | ⏳ | Lần đầu chờ khoảng 1 phút |
| 2 | Đăng nhập được cả 3 vai trò trên bản demo | ⏳ | Bác sĩ, nhân viên y tế, bệnh nhân `BN0013` |
| 3 | `/api/health` báo phiên bản 1.1.0, đúng commit | ⏳ | https://cre-hint.onrender.com/api/health |
| 4 | [Link draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&nav=1&edit=_blank#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Ftruonghoanglong364%2FCRE-HINT%2Fmain%2Fdocs%2FCRE-HINT_so-do.drawio) mở được ở cửa sổ ẩn danh, đủ 25 tab | ⏳ | Tệp nằm trong repo công khai |
| 5 | Sơ đồ khớp phiên bản chấm | ✅ | Vẽ từ mã v1.1.0: 58 API, 19 bảng |
| 6 | README có lệnh cài, chạy, test | ✅ | `npm run demo` hoặc `docker compose up`, `npm test`; đã thử từ bản clone mới và trong CI |
| 7 | Bảng truy vết: yêu cầu → màn hình/API → test → trạng thái | ✅ | 27 FR, [SRS_RTM.md](report/SRS_RTM.md) |
| 8 | Ảnh giao diện khớp phiên bản chấm | ✅ | 18 ảnh v1.1.0, chụp cục bộ với dữ liệu mẫu |
| 9 | Số liệu test, khảo sát có N, phương pháp, thời gian | ✅ | [TEST_REPORT.md](report/TEST_REPORT.md), [SURVEY.md](report/SURVEY.md) |
| 10 | Mục giới hạn và lỗi đã biết | ✅ | [GIOI_HAN_LOI_DA_BIET.md](report/GIOI_HAN_LOI_DA_BIET.md) |
| 11 | PHAN_BIEN.md, AI_USAGE.md ở gốc thư mục nộp | ✅ | AI_USAGE có 5 lỗi của AI |
| 12 | Repo không có MSSV, mật khẩu, khoá, dữ liệu thật | ✅ | `validate_submission.py` đạt; đã đổi khoá ngày 23/12 |
| 13 | Mỗi tệp trên Teams và Drive là bản mới nhất, giống nhau | ⏳ | So tên, dung lượng sau khi tải lên |
| 14 | CI của PR nộp bài xanh | ⏳ | [PR #109](https://github.com/fossbk-spec/ktpmud-project/pull/109) |

**Chưa đạt, ghi rõ lý do:**
- 🟡 FR-2.3 (kiểm tra dữ liệu viện) mới là giá trị cố định vì không có nguồn HIS thật.
- 🟡 Chưa có p95 của bản triển khai; số hiện có đo trên máy cục bộ.
- 🟡 Khảo sát 13 người, chọn mẫu thuận tiện, chấm trên mô tả sản phẩm, chưa dùng thử.
- 🟡 Bác sĩ còn thao tác được lượt khám của bác sĩ khác (B-02).
