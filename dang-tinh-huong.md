# Nhận dạng tình huống để làm đề CCAO-F

Bạn **không cần dịch cả câu**. Đề chỉ xoay quanh khoảng 15 dạng tình huống. Mỗi lần làm, hãy đi theo 3 bước:

1. **Nhận dạng:** tìm *từ tín hiệu* (tiếng Anh) để biết câu thuộc dạng nào.
2. **Nhớ hướng đúng:** mỗi dạng có sẵn hướng xử lý đúng, đã thuộc bằng tiếng Việt.
3. **Lọc đáp án:** chỉ đọc **động từ đầu** của mỗi đáp án (bảng B), rồi chọn đáp án khớp với hướng đúng.

## A. Các dạng tình huống

| # | Dạng (tiếng Việt) | Từ tín hiệu trong đề | Hướng ĐÚNG | Bẫy thường gặp |
|---|---|---|---|---|
| 1 | Nội dung **đúng và đủ**, nhưng **sai hình thức** (độ dài, thứ tự, giọng văn, người đọc) | *every detail matches, all topics included* + *runs two pages, too technical, abbreviations, wrong order* | Phản hồi **cụ thể** cho Claude, chỉ rõ yêu cầu nào chưa đạt, và **giữ phần đã đúng** | Kiểm tra lại dữ kiện; làm lại từ đầu; đổi model |
| 2 | **Số liệu, trích dẫn chưa kiểm chứng** sắp gửi ra ngoài | *figure, statistic, cites, quote, does not recognize* + *before sending / publishing / board / clients* | **Đối chiếu với nguồn gốc** | Tin vì đã có trích dẫn; hỏi Claude có chắc không |
| 3 | **Lỗi lặp lại** ở nhiều lần chat hoặc nhiều người | *keeps, consistently, every time, repeatedly, team members* | Sửa **Project instructions / knowledge** (sửa gốc) | Sửa tay từng lần |
| 4 | Thông tin **cũ, lỗi thời** | *last year's, old version, outdated, recent changes* | **Thay file cũ** trong Project; bật **web search** | Nhắc Claude "dùng bản mới" mỗi lần |
| 5 | **Dữ liệu nhạy cảm** | *customer names, patient, employee records, personal, confidential, policy prohibits* | **Ẩn danh / xóa định danh**, làm theo **chính sách**, hỏi bộ phận compliance | Dùng tài khoản cá nhân; tin rằng "Claude bảo mật" |
| 6 | **Quyết định quan trọng về con người** | *hiring, candidates, loan, medical, terminate, performance review* | **Có người duyệt**, AI chỉ hỗ trợ | Để AI tự quyết hoàn toàn |
| 7 | Chat **quá dài**, Claude quên yêu cầu | *long conversation, after hours, forgets earlier, degrades* | **Tóm tắt rồi mở chat mới** | Nhắc lại bằng chữ in hoa |
| 8 | Output **chung chung, nhạt** | *generic, vague, bland, not useful* | Thêm **bối cảnh, người đọc, ví dụ** | Chạy lại nguyên prompt cũ |
| 9 | Claude **bỏ qua một yêu cầu** | *ignored, missed the limit, did not follow* | Đưa ràng buộc ra **rõ ràng, tách riêng** | Đổi sang model lớn hơn |
| 10 | Việc **phức tạp nhồi vào một prompt** | *single prompt, all at once, multi-step, inconsistent quality* | **Chia nhỏ thành từng bước** | Viết prompt dài hơn |
| 11 | **Chọn tính năng** | *recurring, shared with team* → **Project**; *standalone, interactive, share* → **Artifact**; *multiple sources, current, citations* → **Research**; *spreadsheet, CSV, chart* → **phân tích bằng code**; *Drive, Gmail, Calendar* → **Connector** | Chọn tính năng khớp nhu cầu | Dùng chat thường cho mọi việc |
| 12 | **Chọn model** | *high volume, simple, low cost* → **Haiku**; *complex reasoning, nuanced* → **Opus**; *everyday* → **Sonnet** | Chọn model **nhỏ nhất mà đủ dùng** | Luôn chọn model mạnh nhất |
| 13 | **Sếp hoặc khách kỳ vọng quá mức** | *replace the team, fully automate, guarantee* | Nói rõ **cả giá trị lẫn giới hạn**, đề xuất chạy **thử nghiệm nhỏ (pilot)** | Hứa hẹn quá mức; từ chối thẳng |
| 14 | **Yêu cầu chưa rõ** (thường là câu hỏi FIRST) | *unclear, ambiguous, not sure what they need* | **Làm rõ yêu cầu** trước | Bắt tay làm ngay |
| 15 | **Thiên lệch (bias)** | *favors, skewed, unfair, certain group* | Xem lại **tiêu chí**, bỏ yếu tố không liên quan, có người duyệt | Chạy lại rồi chấp nhận kết quả |

## B. Đọc đáp án: chỉ cần động từ đầu câu

Mỗi đáp án bắt đầu bằng một **động từ hành động**. Đọc 3–5 chữ đầu là đủ biết nó thuộc loại nào.

| Động từ đầu đáp án | Nghĩa | Thường là |
|---|---|---|
| **Verify / Check / Cross-check** … against the source | Kiểm chứng với nguồn | ✅ khi có số liệu, trích dẫn chưa kiểm |
| **Ask Claude to revise / Follow up** with specific… | Yêu cầu Claude sửa cụ thể | ✅ khi output đúng nhưng sai hình thức |
| **Update / Add to** project instructions | Cập nhật chỉ dẫn của Project | ✅ khi lỗi lặp lại |
| **Replace / Remove** the outdated file | Thay hoặc xóa file cũ | ✅ khi thông tin lỗi thời |
| **Anonymize / Redact / Remove identifiers** | Ẩn danh, che thông tin | ✅ khi có dữ liệu nhạy cảm |
| **Consult / Escalate to** legal, compliance, manager | Hỏi hoặc chuyển lên bộ phận có thẩm quyền | ✅ khi rủi ro cao hoặc chưa rõ chính sách |
| **Clarify** requirements with… | Làm rõ yêu cầu | ✅ khi hỏi FIRST và yêu cầu chưa rõ |
| **Break** the task into steps | Chia nhỏ | ✅ khi việc phức tạp |
| **Start a new conversation** with a summary | Mở chat mới kèm tóm tắt | ✅ khi chat quá dài |
| **Re-run / Regenerate** the same prompt | Chạy lại y nguyên | ❌ hầu như luôn sai |
| **Start over / Rewrite it yourself** | Làm lại từ đầu, tự viết | ❌ thường sai, lãng phí phần đã đúng |
| **Ask Claude how confident** it is | Hỏi Claude có chắc không | ❌ sai |
| **Switch to a larger model** | Đổi sang model lớn hơn | ❌ thường sai, trừ câu chọn model |
| **Send / Publish / Distribute** as is | Gửi đi luôn | ❌ sai nếu chưa kiểm chứng |
| **Use a personal account / Upload anyway** | Lách chính sách | ❌ luôn sai |

## C. Cách chia một câu tiếng Anh dài

Câu tình huống hầu như luôn theo khung sau:

**[Ai]** + **[làm gì với Claude]** + **[kết quả]** + **[BUT / HOWEVER / tuy nhiên…]** + **[câu hỏi]**

- Phần **trước** *but / however / although* là phần **đã ổn**, có thể đọc lướt.
- Phần **sau** những từ đó là **vấn đề**, cần đọc kỹ.
- Dấu **":"** thường mở ra danh sách chi tiết quan trọng.
- Nếu không có *but*, hãy tìm câu mô tả điều **khác với yêu cầu** ban đầu.
