# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Hiểu đề | Claude (Claude Code) đọc repo, tóm tắt yêu cầu, rubric và các quy tắc trừ điểm | Đọc lại RUBRIC và hướng dẫn, chọn ngành Mobility | Đối chiếu tên ngành với danh sách của đề |
| Industry Risk Snapshot | Soạn nháp 4 dòng đánh giá và lý do | Đọc và duyệt từng dòng trước khi ghi vào file | Đây là đánh giá ở mức ngành, không có số liệu cần kiểm |
| Gợi ý case | Gợi ý 4 case xe tự lái từ trí nhớ (Uber, Cruise, Tesla, Waymo), ghi rõ chỉ dùng làm từ khóa | Chọn Uber, Cruise, Tesla | Chỉ giữ case khi tự mở được nguồn gốc |
| Case 1 Uber: nguồn | Tìm web, đọc trang điều tra của NTSB, trích câu gốc chứa con số | Tự mở trang NTSB, dùng Cmd+F kiểm 5.6, 39 mph, 19 minutes; xem trang bìa PDF thấy "Adopted November 19, 2019"; tìm và dán câu "The pedestrian died in the crash." | AI bỏ chi tiết "dắt xe đạp" vì chưa kiểm được trên trang NTSB |
| Case 2 Cruise: nguồn | Tìm web, đọc được trang DMV; trang NHTSA và trang Cruise bị chặn nên chỉ đưa link và từ khóa để tôi tự kiểm | Tự mở link DMV, NHTSA, TechCrunch, dán câu chứa 1,5 triệu USD, 20 feet, San Francisco và tiêu đề trang NHTSA; link Cruise không mở được | Bỏ nguồn Cruise. Không đưa các chi tiết chưa kiểm được (xe Nissan, mức thương tích) vào phần đã xác nhận, mà ghi vào "Chưa có bằng chứng" |
| Case 3 Tesla: nguồn | Tìm web, đọc bài TechCrunch và CNBC, trích câu gốc | Tự mở PDF của NHTSA, dán câu chứa 956, 489, 467, 13 vụ tử vong và ngày mở/đóng điều tra; kiểm "2 million" có trong CNBC nhưng không có trong PDF | Gắn con số 2 triệu xe đúng với nguồn CNBC. Đổi nguồn của các số 211/145/111 về TechCrunch. Không dùng con số "14 người chết" vì chưa kiểm được |
| Viết Brief Case và Harm Map | Soạn nháp 7 mục và 11 trường cho cả 3 case, chỉ dùng số liệu đã kiểm | Duyệt từng bản trước khi ghi vào file. Quyết định: Scale chỉ ghi số liệu, Severity case 2 chấm Cao có câu dẫn, giữ phần đổi mph sang km/h | Phần đổi đơn vị km/h do AI tự tính, nên ghi rõ con số gốc mph theo nguồn |
| Tự kiểm và nộp | Chạy script kiem_nop_bai.py; chạy commit và push sau khi tôi đồng ý | Đọc lại file trước mỗi lần commit | Script báo không còn lỗi ✗ ở cả 3 case |
