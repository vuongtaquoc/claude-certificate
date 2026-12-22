# Các bẫy hay lặp lại trong bộ đề associate.html

Phân tích trên 1086 câu (`NEW`) trong `associate.html`: 4.487 đáp án, 28% đúng. Các tỉ lệ dưới đây là xu hướng của chính bộ đề này (do cách người soạn viết đáp án sai), không phải quy tắc của kỳ thi thật. Luôn đối chiếu với ràng buộc trong Scenario trước khi quyết định.

**Lưu ý:** "chọn đáp án dài nhất" KHÔNG hiệu quả. Đáp án dài nhất chỉ đúng 17% (182/1086), thấp hơn mức ngẫu nhiên 25%.

## Bẫy 1: đáp án sai hay có mệnh đề biện minh ", since…"

Mệnh đề `, since… / so that… / because…` chỉ xuất hiện ở đáp án đúng 12% số lần (138/1165). Đây là dấu hiệu mạnh nhất.

- Câu #56, Dạng 11 (phân loại hàng nghìn yêu cầu mỗi ngày):
  - ✘ "Opus for every request, **since** the strongest reasoning model gives the most accurate classification…"
  - ✘ "Any available model, with no evaluation, **since** routine classification rarely produces meaningful errors…"
  - ✔ "Haiku for the high-volume classification, with its accuracy checked against representative requests…"

Đáp án đúng thường là một hành động cụ thể kèm bước kiểm tra, không kèm lý do để thuyết phục bạn.

## Bẫy 2: từ tuyệt đối hoặc phạm vi quá rộng

| Từ | Trong đáp án sai | Trong đáp án đúng |
|---|---|---|
| every | 461 | 73 |
| all | 169 | 20 |
| always / never | 56 | 5 |
| fully / completely / entire | 30 | 1 |
| ignore | 18 | 0 |
| whichever / any available | 19 | 0 |

- Câu #128 (Dạng 11): ✘ "Sonnet, since a balanced model is **always** the right choice for professional work, whatever the complexity…" (kết hợp Bẫy 1 và Bẫy 2).
- Đây là cờ cảnh báo, không phải luật: "only" xuất hiện cả ở đáp án đúng (81) lẫn sai (159).

## Bẫy 3: "Ask Claude xem nó có chắc không" (Dạng 1, 2, 5, 14)

"Ask Claude whether / to confirm / to rate / to certify": 23 lần ở đáp án sai, 0 lần ở đáp án đúng. Cụm "ask claude" nói chung chỉ đúng 19%.

- Câu #144: ✘ "Ask Claude whether it is confident in the calculation, and keep the figure…". ✔ "Check the source report, the calculation method, the reporting period, and the comparison baseline…".
- Câu #53: ✘ "Ask Claude whether the checklist includes every mandatory step… and accept its confirmation".
- Câu #38 (thiên lệch): ✘ "Ask Claude to review the question set for bias… approve once Claude reports that every question is neutral".

Quy tắc: kiểm chứng phải đến từ nguồn gốc hoặc con người, không phải từ việc Claude tự xác nhận.

## Bẫy 4: "Đổi sang model mạnh hơn / tạo lại"

"More capable": 98 lần ở đáp án sai, 6 ở đáp án đúng. "Regenerate": 42 so với 2.

- Câu #292: ✘ "Keep the instructions as written, and switch to a more capable model…". ✔ "Rewrite the instructions with clear priorities…".
- Câu #353: ✘ "rerun the same combined prompt, unchanged, with a more capable and more expensive model".
- Câu #51: ✘ "regenerate each important explanation several times and send the version that appears most consistent".

Lỗi nằm ở prompt hoặc quy trình, không nằm ở model.

## Bẫy 5: chọn model (Dạng 11)

Opus có mặt trong 137 đáp án, chỉ 9% đúng. Haiku và Sonnet gần 31–34%.

- Chỉ chọn Opus khi đề nêu rõ cả ba: suy luận sâu, rủi ro cao, chấp nhận chậm/tốn kém (ví dụ câu #128: "evidence conflicts… flexible budget").
- Khối lượng lớn, việc lặp lại: Haiku, nhưng phải kiểm tra trên mẫu đại diện.

## Bẫy 6: dữ liệu nhạy cảm, chỉ giấu một phần hoặc chọn chế độ riêng tư (Dạng 4)

- Câu #227 (chính sách cấm chia sẻ dữ liệu tài chính khách hàng với AI):
  - ✘ Xóa cột số tài khoản rồi tải lên.
  - ✘ Tải lên Project riêng tư.
  - ✘ Tải lên chat Incognito.
  - ✔ Nhờ Claude soạn mẫu có placeholder, rồi tự điền thông tin khách hàng bên ngoài Claude.
- Câu #8: ✘ xóa, tạo lại, báo cáo "chỉ nếu…". ✔ dừng dùng, giữ bằng chứng, báo qua kênh quản trị. Khi đề nói "policy requires reporting", đáp án đúng luôn có bước báo cáo.

## Bẫy 7: giao quyết định cuối cho AI (Dạng 5)

- Câu #155: sai là Claude quyết định duyệt phúc lợi, ý kiến pháp lý không có luật sư, quyết định thưởng nhân viên. Đúng là soạn bản dễ hiểu của chính sách đã công khai, "for review before publication".
- Câu #314: cần người duyệt khi đầu ra "commits the organisation" (tiền bạc, pháp lý, danh tiếng). Văn phong hay độ dài email là nhiễu.

## Bẫy 8: bắt tay làm ngay thay vì làm rõ (Dạng 13)

- Câu #50: ✘ tải cả năm đánh giá lên, ✘ dựng Project để Claude viết thử, ✘ nhờ Claude liệt kê cách AI hỗ trợ. ✔ "Ask the manager who will act on the output and what they will decide from it."
- Câu #44: khi đề hỏi "FIRST", đúng là mục tiêu, điểm nghẽn, tiêu chí thành công. Sai là chọn tính năng mạnh nhất hoặc bỏ mọi bước duyệt của con người.

## Bẫy 9: "Giữ nguyên" và "xóa hết"

"Keep the…" chỉ đúng 18% (35/192).

- Câu #6 (chat dài nhiều tuần): ✘ xóa làm lại từ đầu, ✘ tiếp tục thêm vào cùng chat. ✔ đưa tài liệu vào Project, mở chat mới kèm bản tóm tắt quyết định.
- Câu #292: ✘ xóa Project instructions. Đúng là viết lại cho rõ thứ tự ưu tiên.

## Bẫy 10: chọn tính năng (Dạng 10)

- Câu #16 (thống kê và biểu đồ từ dữ liệu tải lên): ✘ Artifact tự nhập số liệu, ✘ ngoại suy từ vài trăm dòng đầu. ✔ Code execution rồi đối chiếu với dữ liệu gốc.
- Câu #30: Artifact là cách làm mẫu nhanh. Khi ba phòng ban dùng hằng ngày và cần "guaranteed availability" cùng kết nối hệ thống nội bộ, đúng là chuyển cho developer.

## Câu "Select TWO" (177 câu, 16%)

- Tất cả có đúng 2 đáp án đúng; 143 câu có 5 đáp án.
- Loại 2 đáp án sai rõ nhất trước, rồi chọn 2 trong 3 còn lại. Hai đáp án đúng thường bổ sung cho nhau (ví dụ một bước kiểm chứng và một bước báo cáo/chuẩn hóa), không trùng nhau.

## Dấu hiệu nên chọn

| Dấu hiệu trong đáp án | Tỉ lệ đúng (cơ bản 28%) |
|---|---|
| Kiểm chứng: verify / check / compare / source | 49% |
| Có người, chủ sở hữu, compliance, chính sách | 41% |
| Chi tiết cụ thể: specific / each / separate / criteria | 41% |
| Liệt kê nhiều thành phần (từ 3 dấu phẩy) | 40% |

## Quy trình đề xuất (khoảng 60–75 giây mỗi câu)

1. Đọc câu hỏi cuối trước ("Which action should…", "What should the … do?").
2. Gạch chân các ràng buộc trong Scenario (cụm được tô vàng).
3. Loại ngay đáp án có ", since…", "every/all/always", "Ask Claude whether…", "more capable model", "regenerate".
4. Trong số còn lại, chọn đáp án có hành động cụ thể, bước kiểm chứng, vai trò của con người hoặc nguồn gốc.
5. Câu "Select TWO": chọn hai đáp án bổ sung cho nhau.
