# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: Claude (Claude Code, Anthropic), dùng trong suốt bài. AI làm theo từng phần, tôi duyệt từng phần trước khi AI làm phần tiếp theo.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề | Đọc README, RUBRIC, docs/01–07, tóm tắt việc cần làm và tiêu chí chấm từng phần | Chọn ngành Y tế, cung cấp thông tin mục 1 | Đối chiếu với RUBRIC.md: đúng 6 mục và thang 100 điểm |
| Snapshot (mục 2) | Viết nháp 4 dòng; căn cứ pháp lý (QĐ 33/2026, NĐ 356/2025) lấy từ docs/03 của đề, không phải từ nguồn ngoài | Duyệt nội dung | Tôi đã mở slide ngày 22 trang 34 và 36, đối chiếu căn cứ QĐ 33/2026 và NĐ 356/2025: khớp. |
| Tìm case 1 | Đề xuất case Epic Sepsis Model; mở dữ liệu bài báo trên Europe PMC (abstract chính thức của PMID 34152373) và đối chiếu từng con số | Duyệt chọn case | AI không mở được PubMed (CAPTCHA) và toàn văn JAMA (trả phí), nên **bỏ** con số AUC do Epic tự công bố vì AI chỉ nhớ, không kiểm được. Tôi đã tự mở bài trên Europe PMC, tìm từng số trong phần Abstract (0,63; 1.709 / 67%; 6.971 / 18%; 183): tất cả khớp. |
| Brief Case và Harm Map case 1 | Viết nháp 7 mục và 11 trường | Duyệt | Severity để "Chưa đủ dữ liệu để đánh giá" vì abstract không có số tử vong hay biến chứng; layer ghi là giả thuyết vì mô hình độc quyền. AI lưu ý tên "Epic Systems" không có trong abstract. |
| Tìm case 2 | Đề xuất case chatbot Tessa của NEDA; mở và đọc toàn văn 2 bài NPR (08–09/06/2023 và 24/05/2023), đối chiếu 7 con số | Duyệt chọn case | Khi soát lại, AI phát hiện câu "Tessa thay đường dây nóng" mâu thuẫn với phát biểu ngày 07/06/2023 của CEO NEDA trong cùng nguồn, nên **sửa** lại và ghi cả hai phía ở mục 7 và trường Failure mode. Tôi đã tự mở 2 bài NPR, tìm từng số (1–2 pound; 2.000 calo; 500–1.000 calo; dưới 24 giờ; gần 70.000 người; 6 nhân viên; 200 tình nguyện viên): tất cả khớp. |
| Bảng của bàn (mục 6) | Đọc repo của Vũ Gia Linh và Nguyễn Hoàng Huy; chép nguyên dòng phần A hai bạn đã viết; soạn nháp phần B từ phần A | Cung cấp link repo 2 bạn; xác nhận bàn không có số | Hai số liệu lấy từ bài hai bạn (365.000 USD của iTutorGroup, Ofqual đổi điểm sau 4 ngày) AI chưa tự mở nguồn gốc. Tôi đã gửi phần B cho Linh và Huy; cả bàn đồng ý với nội dung. |
| Commit, push | Chạy git commit và push theo yêu cầu | Duyệt message commit | Kiểm `git status` sau mỗi lần: nhánh main khớp GitHub |
