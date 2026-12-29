# Mục lục minh chứng — N12, CRE-HINT v1.1.0

Mã nguồn chấm: [`4bc427d`](https://github.com/truonghoanglong364/CRE-HINT/commit/4bc427d) ([PR #21](https://github.com/truonghoanglong364/CRE-HINT/pull/21)). Số liệu đo ngày 29/12/2026 trên máy cục bộ, trừ khi ghi khác.

| # | Hạng mục | Minh chứng | Kết quả thật | Mức tự đánh giá |
|---|---|---|---|---|
| 1 | Kiến trúc C4 và quyết định | [Tab 17, 18, 19 draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&nav=1&edit=_blank#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Ftruonghoanglong364%2FCRE-HINT%2Fmain%2Fdocs%2FCRE-HINT_so-do.drawio); [7 ADR](report/adr/README.md) có phương án thay thế và hệ quả | C4 mức 1, 2, 3 | Đủ |
| 2 | Truy vết đầy đủ | [SRS_RTM.md](report/SRS_RTM.md): user story, tiêu chí chấp nhận, ưu tiên → màn hình, API, bảng → test → trạng thái; `TC-API-29` tự kiểm bảng truy vết trong mã | 27 FR; Must 19/21 xong | Đủ, 1 FR một phần, 1 FR đổi cách làm |
| 3 | ERD khớp CSDL | [ERD.md](report/ERD.md), [schema.sql](report/schema.sql) sinh từ mã, tab 20 và 21 | 19 bảng, 27 khoá ngoại | Đủ |
| 4 | OpenAPI, lỗi thống nhất | [openapi.yaml](report/openapi.yaml), [API_DESIGN.md](report/API_DESIGN.md) | 58/58 endpoint (TC-API-22); lỗi `{ code, message }` (TC-API-17) | Đủ |
| 5 | Test một lệnh, độ phủ | `npm test`; [TEST_REPORT.md](report/TEST_REPORT.md) | 35/35; `server.js` 80,6% dòng; 8/8 kịch bản giao diện, chạy cả trong CI | Đủ; frontend chưa có test đơn vị |
| 6 | Bảo mật | [Ma trận vai trò × chức năng và bảng OWASP Top 10:2025](report/DATA_INTEGRITY_SECURITY.md#4-bảo-mật-và-phân-quyền) | 50 API kiểm vai trò ở server; TC-API-20 | Đủ; chưa quét công cụ, B-02 còn mở |
| 7 | CI | [ci.yml](src/.github/workflows/ci.yml), [Checks của PR #21](https://github.com/truonghoanglong364/CRE-HINT/pull/21/checks) | 4 job: test và độ phủ; lint, build; 8 kịch bản giao diện; dựng Docker Compose; kèm `npm audit`, trên mỗi PR và lần đẩy lên `main` | Đủ |
| 8 | Vận hành | [`/api/health`](https://cre-hint.onrender.com/api/health); [TEST_REPORT mục 4](report/TEST_REPORT.md#4-hiệu-năng) | p95 4,4 ms (hàng đợi, n = 200, cục bộ); log JSON có mã yêu cầu; sao lưu và khôi phục đã thử (TC-API-28) | Một phần: chưa có p95 của bản triển khai |
| 9 | Khảo sát dẫn tới thay đổi | [SURVEY.md mục 5](report/SURVEY.md#5-từ-phản-hồi-đến-hành-động-backlog-cải-tiến-có-ưu-tiên), [ADR-007](report/adr/ADR-007-nguong-canh-bao-theo-benh-nhan.md), [ảnh](report/screenshots/15-nguong-va-xu-huong.png) | N = 13, Google Form, 19/12; thêm ngưỡng theo bệnh nhân | Đủ; mẫu nhỏ, chưa hỏi lại |
| 10 | Khai báo AI đối chiếu commit | [AI_USAGE.md mục 4](AI_USAGE.md#4-đối-chiếu-với-commit-và-chất-lượng-đầu-ra-của-ai) | 23/35 commit có dòng AI; 5 lỗi của AI được ghi lại | Đủ |
