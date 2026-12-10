# Kế hoạch ôn thi CCAO-F: Claude Certified Associate - Foundations

> Mục tiêu: đạt ≥ 720/1000 trong lần thi đầu. Học khoảng 1 giờ/ngày trong 3 tuần.

## 0. Thông tin bài thi (cần kiểm tra lại trên Anthropic Partner Academy)

| Mục | Nội dung |
|---|---|
| Số câu | 60 câu tính điểm, gồm trắc nghiệm 1 đáp án và nhiều đáp án. Đề v1.1 có thêm 10 câu thử không tính điểm. |
| Thời gian | 120 phút, trung bình 2 phút/câu |
| Điểm đậu | 720/1000 (điểm quy đổi) |
| Lệ phí | 99 USD |
| Hình thức | Pearson VUE, thi online có giám sát hoặc thi tại trung tâm |
| Hiệu lực | 12 tháng, gia hạn bằng bài kiểm tra online miễn phí |
| Đối tượng | Người dùng Claude trong công việc văn phòng, không phải lập trình viên. Đề **không hỏi về API hay code**. |

⚠️ **Phiên bản đề:** các nguồn bên ngoài không thống nhất. Có nguồn nói từ 07/12/2026 đề chuyển sang **v1.1 (6 domain)**. Trước khi đăng ký thi, hãy mở *Exam Guide PDF* chính thức để xác nhận. Kế hoạch dưới đây bao quát cả hai phiên bản.

## 1. Bản đồ domain và trọng số

| # | Domain (v1.1) | % | Tương ứng v1.0 |
|---|---|---|---|
| 1 | Task Definition & Prompting | 15 | Prompting & Task Execution (14) |
| 2 | **Output Evaluation & Quality Control** | **20** | Output Evaluation & Validation (21) |
| 3 | Capability, Model & Context Selection | 15 | Product & Model Selection (12) |
| 4 | Workflow Design & Integration | 18 | Workflow Integration & Solution Design (16) |
| 5 | Configuration & Knowledge Management | 15 | Configuration & Knowledge Mgmt (12) |
| 6 | **Responsible Use, Data Protection & Governance** | **17** | Governance, Risk & Responsible Use (15) |
| – | (v1.1 gộp vào các domain trên) | – | Troubleshooting & Optimization (10) |

**Ưu tiên ôn:** D2, D4 và D6 chiếm khoảng 55% số điểm.

**Khung tư duy xuyên suốt: AI Fluency 4D**

- **Delegation:** quyết định việc gì giao cho AI, việc gì người làm.
- **Description:** mô tả rõ nhiệm vụ, bối cảnh và định dạng mong muốn.
- **Discernment:** đánh giá, kiểm chứng output.
- **Diligence:** dùng có trách nhiệm, minh bạch, người dùng chịu trách nhiệm cuối cùng.

## 2. Lịch học 3 tuần

| Ngày | Nội dung | Việc cần làm |
|---|---|---|
| **Tuần 1: Nền tảng** | | |
| 1 | Tổng quan và 4D | Học khóa *AI Fluency: Framework & Foundations* (Anthropic Academy) |
| 2–3 | D1 Prompting | Viết lại 5 prompt công việc thật theo checklist ở mục 3 |
| 4–5 | D3 Sản phẩm và model | Dùng thử Projects, Artifacts, Research, connectors. Ghi lại khi nào nên dùng cái nào. |
| 6 | D5 Cấu hình | Tạo 1 Project thật có instructions và file kiến thức |
| 7 | Ôn tập | Tự làm 10 câu đầu ở mục 5 |
| **Tuần 2: Trọng tâm** | | |
| 8–9 | D2 Đánh giá output | Cho Claude làm báo cáo có số liệu, rồi tự fact-check từng con số |
| 10–11 | D4 Workflow | Thiết kế lại 1 quy trình công việc của bạn có Claude tham gia |
| 12–13 | D6 Quản trị và an toàn | Đọc chính sách AI của công ty, phân loại dữ liệu được và không được đưa vào Claude |
| 14 | Troubleshooting | Học bảng "Lỗi → Nguyên nhân → Cách sửa" ở mục 3 |
| **Tuần 3: Luyện đề** | | |
| 15–16 | Làm đề 1 | 1 đề 60 câu bấm giờ 120 phút, ghi lại các câu sai theo domain |
| 17 | Vá lỗ hổng | Ôn lại domain có tỷ lệ sai cao nhất |
| 18–19 | Làm đề 2 | Đặt mục tiêu ≥ 80% trước khi đăng ký thi |
| 20 | Ôn nhẹ | Đọc lại mục 3 và mục 4 |
| 21 | **Thi** | |

*Bản rút gọn 7 ngày:* ngày 1 học D1 và D3, ngày 2 D2, ngày 3 D4 và D5, ngày 4 D6 và troubleshooting, ngày 5–6 luyện đề, ngày 7 thi.

## 3. Kiến thức cốt lõi theo domain

### D1. Prompting và chia nhỏ nhiệm vụ
- **Một prompt tốt có 5 thành phần:** nhiệm vụ rõ ràng, bối cảnh và mục đích (*vì sao*), đối tượng người đọc, ràng buộc (độ dài, giọng văn, điều không được làm), định dạng đầu ra.
- **Cho ví dụ mẫu:** đưa 1–3 ví dụ khi cần đúng một văn phong hay cấu trúc nhất định.
- **Tách phần dữ liệu khỏi phần chỉ dẫn:** đặt tài liệu trong thẻ (`<tài_liệu>…</tài_liệu>`) để Claude không lẫn dữ liệu với lệnh.
- **Chia nhỏ nhiệm vụ:** việc phức tạp nên làm theo chuỗi bước: nghiên cứu → dàn ý → bản nháp → rà soát. Không gộp tất cả vào một prompt.
- **Lặp lại:** output chưa đạt thì tìm phần còn thiếu trong prompt (bối cảnh, ràng buộc, ví dụ) và bổ sung. Cách sai là chạy lại nguyên prompt cũ rồi chờ may mắn.
- **Điều chỉnh theo loại việc:**
  - Brainstorm: yêu cầu nhiều phương án, nới lỏng ràng buộc.
  - Phân tích: yêu cầu nêu giả định và lập luận.
  - Soạn thảo: chỉ rõ người đọc và giọng văn.
  - Nghiên cứu: yêu cầu trích nguồn.

### D2. Đánh giá output (domain nặng điểm nhất)
- **Tiêu chí đánh giá:** chính xác, đầy đủ, nhất quán, phù hợp mục đích và người đọc, có thiên lệch (bias) hay không.
- **Hallucination:** số liệu, trích dẫn, tên người, luật hoặc URL nghe rất hợp lý nhưng sai.
  → Phải **đối chiếu với nguồn gốc**. Câu trả lời tự tin hay có trích dẫn đều chưa phải bằng chứng.
- **Cách giảm hallucination:**
  - Cho phép Claude nói "không biết".
  - Yêu cầu trích nguyên văn từ tài liệu được cung cấp.
  - Bật tìm kiếm web hoặc Research khi cần thông tin mới.
- **Mức rủi ro quyết định mức độ rà soát:** nội dung gửi bên ngoài, liên quan pháp lý, tài chính, y tế, nhân sự hoặc quyết định ảnh hưởng đến con người **bắt buộc có người duyệt** (human-in-the-loop).
- **Chọn định dạng:** Artifact cho tài liệu, code hoặc trang cần tái sử dụng và chỉnh sửa; trả lời ngay trong chat cho câu hỏi nhanh; bảng hoặc JSON cho dữ liệu cần đưa sang hệ thống khác.

### D3. Chọn tính năng, model và quản lý context
| Nhu cầu | Chọn |
|---|---|
| Hỏi nhanh, việc một lần | Chat thường |
| Làm việc lặp lại với cùng tài liệu và chỉ dẫn, chia sẻ cho nhóm | **Projects** |
| Sản phẩm độc lập để chỉnh sửa và chia sẻ (tài liệu, app nhỏ, sơ đồ) | **Artifacts** |
| Tổng hợp nhiều nguồn, cần trích dẫn, thông tin mới | **Research** / web search |
| Lấy dữ liệu từ Drive, Gmail, Calendar… | **Connectors** |
| Quy trình hoặc chuẩn công ty dùng đi dùng lại | **Skills** |
| Phân tích file dữ liệu, tính toán, vẽ biểu đồ | Phân tích bằng chạy code |

- **Model:** Haiku nhanh và rẻ, hợp với việc khối lượng lớn và đơn giản. Sonnet cân bằng, là lựa chọn mặc định cho đa số việc. Opus mạnh nhất, dùng cho suy luận phức tạp và việc quan trọng. Khi cần suy nghĩ kỹ hơn thì tăng effort hoặc bật extended thinking.
  → Đề hay hỏi: **chọn model nhỏ nhất đủ đáp ứng yêu cầu**, cân đối chất lượng, tốc độ và chi phí.
- **Context window có giới hạn:**
  - Cuộc trò chuyện quá dài làm chất lượng giảm. Nên mở chat mới kèm bản tóm tắt.
  - Chỉ đưa vào tài liệu thực sự liên quan.

### D4. Thiết kế workflow
- **Bắt đầu từ yêu cầu nghiệp vụ:** xác định mục tiêu, người dùng, đầu vào và đầu ra, tiêu chí thành công. Sau đó mới chọn công cụ.
- **Phân vai:** Claude làm phần lặp lại hoặc soạn nháp (tóm tắt, phân loại, soạn thảo, phân tích). Con người làm phần cần phán đoán, phê duyệt và chịu trách nhiệm.
- **Làm cho quy trình lặp lại được:** dùng Project hoặc template prompt hoặc Skill để kết quả nhất quán, tránh mỗi người tự viết prompt một kiểu.
- **Triển khai:** thử nghiệm (pilot) nhỏ, đo lường, rồi mới mở rộng.
- **Truyền đạt với stakeholder:** nói rõ giá trị (tiết kiệm thời gian, chất lượng tăng) **và cả giới hạn** (cần người kiểm duyệt, có rủi ro sai). Không hứa quá mức.

### D5. Cấu hình và quản lý kiến thức
- **Project instructions:** đặt vai trò, giọng văn, định dạng và quy tắc chung **một lần** cho mọi cuộc chat trong Project.
- **Knowledge files:** chỉ để tài liệu chuẩn, mới nhất. **Xóa hoặc thay bản cũ** để tránh mâu thuẫn. Một lỗi đề hay hỏi: Claude trả lời theo file chính sách cũ.
- **Connectors:** cấp quyền tối thiểu cần thiết và tuân theo chính sách IT.
- **Một lỗi lặp lại ở nhiều cuộc chat:** sửa trong **instructions hoặc knowledge của Project**, tức sửa gốc. Sửa từng câu trả lời không giải quyết được.

### D6. Dùng có trách nhiệm và quản trị
- **Trước khi đưa dữ liệu vào Claude,** kiểm tra:
  - Dữ liệu thuộc loại nào: dữ liệu cá nhân, dữ liệu mật, dữ liệu được pháp luật quản lý (GDPR, HIPAA…)?
  - Chính sách công ty có cho phép không? Dùng tài khoản và gói nào (doanh nghiệp hay cá nhân)?
  - Nếu cần phân tích, **ẩn danh hoặc xóa thông tin định danh**, chỉ đưa vào lượng dữ liệu tối thiểu.
- **Không phù hợp để AI tự quyết:** quyết định quan trọng về con người (tuyển dụng, sa thải, tín dụng, y tế) mà không có người duyệt. Cũng không dùng AI cho việc vi phạm chính sách.
- **Đạo đức:** kiểm tra bias, minh bạch khi có dùng AI, **người dùng chịu trách nhiệm cuối cùng** cho sản phẩm làm có AI hỗ trợ.
- **Khi không chắc:** làm theo chính sách tổ chức và hỏi bộ phận phụ trách (pháp chế, bảo mật). Không tự suy diễn.

### Troubleshooting: Lỗi → Nguyên nhân → Cách sửa
| Triệu chứng | Nguyên nhân thường gặp | Cách sửa |
|---|---|---|
| Trả lời chung chung | Prompt thiếu bối cảnh hoặc người đọc | Thêm bối cảnh, mục đích, ví dụ |
| Bỏ qua yêu cầu | Ràng buộc không rõ hoặc bị lẫn trong đoạn dài | Tách ràng buộc thành danh sách và đặt ở vị trí dễ thấy |
| Bịa nguồn hoặc số liệu | Không có tài liệu gốc, không yêu cầu trích dẫn | Cung cấp nguồn, yêu cầu trích dẫn, kiểm chứng |
| Thông tin lỗi thời | File cũ trong Project, không có web search | Cập nhật knowledge, bật search |
| Chất lượng giảm dần trong chat dài | Context quá tải | Tóm tắt rồi mở chat mới |
| Sai văn phong hoặc người đọc | Chưa chỉ định người đọc | Nêu rõ người đọc và cho ví dụ giọng văn |
| Kết quả không đồng nhất giữa các thành viên | Mỗi người dùng prompt khác nhau | Chuẩn hóa bằng Project hoặc template hoặc Skill |

## 4. Mẹo làm bài: cách nhận ra đáp án đúng
Đề thường đưa ra một tình huống và hỏi phương án **tốt nhất**. Đáp án đúng thường có các đặc điểm sau:
1. **Kiểm chứng bằng nguồn gốc.** Không tin vào "Claude tự chấm độ tin cậy".
2. **Sửa nguyên nhân gốc.** Không chỉ sửa một câu trả lời.
3. **Có người duyệt khi rủi ro cao.** Không để AI tự động hoàn toàn.
4. **Dùng tối thiểu dữ liệu nhạy cảm và tuân thủ chính sách.**
5. **Chọn công cụ hoặc model đơn giản nhất mà đủ dùng.**
6. **Prompt cụ thể hơn,** tức thêm bối cảnh, ràng buộc, ví dụ. Không phải prompt "lịch sự hơn" hay "dài hơn".

Loại ngay những đáp án có các từ: *luôn luôn, không bao giờ cần kiểm tra, hoàn toàn tự động, bỏ qua chính sách*.

Quản lý thời gian: khoảng 2 phút/câu. Câu nào phân vân thì đánh dấu và làm tiếp, quay lại sau. **Câu nhiều đáp án phải chọn đúng số lượng đề yêu cầu.**

## 5. Câu hỏi luyện tập (đáp án ở cuối)

1. Claude soạn bản ghi nhớ gửi ban giám đốc, trong đó có 3 số liệu được ghi là trích từ báo cáo thường niên. Trước khi gửi, nên làm gì?
   A. Gửi luôn vì đã có trích dẫn  B. Yêu cầu Claude tự chấm độ tin cậy  C. Đối chiếu từng số liệu với báo cáo gốc  D. Viết lại cho trang trọng hơn
2. Nhóm marketing 5 người cần viết bài theo cùng một bộ nhận diện thương hiệu và cùng một bộ tài liệu sản phẩm mỗi tuần. Nên dùng tính năng nào?
   A. Mỗi người dán hướng dẫn vào mỗi lần chat  B. Một Project chung có instructions và knowledge  C. Research mode  D. Dùng Opus cho mọi bài
3. Claude trong Project liên tục trả lời theo chính sách nghỉ phép năm 2024, dù công ty đã có bản 2025. Nguyên nhân khả dĩ nhất?
   A. Model quá nhỏ  B. File chính sách cũ vẫn còn trong knowledge của Project  C. Prompt quá ngắn  D. Context window bị lỗi
4. Cần phân loại 10.000 email phản hồi khách hàng vào 5 nhóm đơn giản, chi phí thấp. Chọn model nào?
   A. Haiku  B. Opus với extended thinking  C. Bất kỳ model nào cũng như nhau  D. Không nên dùng AI
5. Bạn muốn Claude phân tích dữ liệu khảo sát nhân viên có kèm họ tên và mã nhân viên. Chính sách công ty cấm đưa dữ liệu cá nhân vào công cụ AI. Nên làm gì?
   A. Dùng tài khoản cá nhân  B. Bỏ hoặc ẩn danh thông tin định danh trước khi phân tích  C. Đưa vào vì Claude bảo mật  D. Chỉ đưa vào một nửa dữ liệu
6. Bài tóm tắt Claude viết cho CEO quá kỹ thuật, nhiều thuật ngữ. Cách sửa tốt nhất?
   A. Chạy lại prompt cũ  B. Nêu rõ người đọc là CEO không chuyên kỹ thuật, cần 5 ý chính và tác động kinh doanh  C. Đổi sang Opus  D. Tự viết lại toàn bộ
7. *(Chọn 2)* Trường hợp nào **bắt buộc** có người duyệt trước khi dùng output?
   A. Ý tưởng tên cho buổi team building  B. Thư từ chối ứng viên gửi ra ngoài  C. Tóm tắt điều khoản hợp đồng dùng để ra quyết định ký  D. Bản nháp dàn ý cá nhân
8. Bạn cần báo cáo về xu hướng thị trường quý này, tổng hợp nhiều nguồn và có trích dẫn. Tính năng phù hợp nhất?
   A. Chat thường không có search  B. Research / web search  C. Artifacts  D. Project instructions
9. Sau 2 giờ trò chuyện dài, Claude bắt đầu quên các yêu cầu đã nêu ở đầu. Nên làm gì?
   A. Nhắc lại yêu cầu bằng chữ in hoa  B. Tóm tắt các quyết định chính rồi mở cuộc trò chuyện mới  C. Đổi sang model khác  D. Bỏ qua
10. Quản lý hỏi: "Claude có thể thay thế hoàn toàn nhóm kiểm duyệt nội dung không?" Câu trả lời phù hợp nhất?
    A. Có, AI chính xác hơn con người  B. Claude tăng tốc sàng lọc và soạn nháp, con người vẫn duyệt các trường hợp rủi ro và chịu trách nhiệm  C. Không, AI không dùng được cho việc này  D. Có, nếu dùng Opus
11. Cần một trang tính toán ROI tương tác để gửi cho đồng nghiệp dùng thử. Nên dùng gì?
    A. Trả lời trong chat  B. Artifact  C. Connector  D. Research
12. Claude bỏ qua yêu cầu "không quá 200 từ", vốn nằm giữa một đoạn hướng dẫn dài. Cách sửa?
    A. Tách các ràng buộc thành danh sách riêng, đặt ở vị trí rõ ràng  B. Đổi sang model lớn hơn  C. Thêm "làm ơn"  D. Hỏi lại nhiều lần
13. Bạn muốn triển khai Claude cho quy trình xử lý hóa đơn của phòng kế toán. Bước đầu tiên nên là?
    A. Mua gói cho toàn công ty  B. Xác định yêu cầu, điểm nghẽn, tiêu chí thành công, rồi chạy thử nghiệm nhỏ  C. Tự động hóa toàn bộ ngay  D. Chọn Opus
14. Kết quả phân tích ứng viên của Claude ưu ái một nhóm trường đại học không liên quan đến yêu cầu công việc. Đây là vấn đề gì và cần làm gì?
    A. Hallucination; chạy lại  B. Bias; xem lại tiêu chí, loại bỏ yếu tố không liên quan, có người duyệt  C. Lỗi context; mở chat mới  D. Không phải vấn đề
15. *(Chọn 2)* Cách nào giúp giảm hallucination khi hỏi về một tài liệu dài?
    A. Yêu cầu trích nguyên văn đoạn liên quan làm căn cứ  B. Cho phép Claude trả lời "không tìm thấy trong tài liệu"  C. Yêu cầu trả lời thật tự tin  D. Bỏ tài liệu ra để Claude dùng kiến thức chung

**Đáp án:** 1C · 2B · 3B · 4A · 5B · 6B · 7B,C · 8B · 9B · 10B · 11B · 12A · 13B · 14B · 15A,B

## 6. Tài liệu nên dùng
- **Chính thức:** Exam Guide PDF và FAQ trên Anthropic Partner Academy (anthropic-partners.skilljar.com). Các khóa *AI Fluency: Framework & Foundations* và *Claude 101* trên Anthropic Academy. Trung tâm trợ giúp support.claude.com (các bài về Projects, Artifacts, Research, Connectors).
- **Bên thứ ba (chỉ để tham khảo, có thể chưa cập nhật):** open-exam-prep.com, claudearchitectcertification.com, aicertguides.com, aguidetocloud.com.
- **Thực hành là quan trọng nhất:** đề thi hỏi theo tình huống, nên dùng Claude hằng ngày cho công việc thật sẽ giúp nhiều hơn học thuộc.
