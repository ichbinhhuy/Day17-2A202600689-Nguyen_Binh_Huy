# Day 17 — Cheaper Prototype Tests

## Project: CoffeeHolic

## Thông tin nhóm

| Mã học viên | Họ tên |
|---|---|
| 2A202600873 | Nguyễn Lâm Phương Thảo |
| 2A202600894 | Vũ Nhật Anh |
| 2A202600689 | Nguyễn Bình Huy |

**Dự án đang làm:** CoffeeHolic — ứng dụng giúp người dùng tìm quán cà phê phù hợp nhanh hơn.  
**Vai trò nhóm:** Phân tích JTBD, chọn hypothesis, đề xuất prototype rẻ hơn và chuẩn bị Figma sample.  
**Công cụ dùng để làm studio:** Figma / FigJam / HTML present board.  
**Link present board / frame / file:** `CoffeeHolic_Day17_Present_Board.html`

---

## Bước 0 — JTBD Checkpoint

| Câu hỏi | Điền |
|---|---|
| Core JTBD hiện tại là gì? | Khi người dùng cần tìm một quán cà phê để học, làm việc, hẹn hò, gặp bạn bè hoặc chụp ảnh, họ muốn chọn được quán phù hợp nhanh mà không phải mất nhiều thời gian tự tìm trên Google Maps, TikTok, Facebook hoặc các bài review. |
| Current workflow hiện tại là gì? | User thường tự search “cafe gần tôi”, đọc nhiều review, xem ảnh, so sánh rating, kiểm tra vị trí, rồi mới chọn quán. Quá trình này tốn thời gian và dễ bị quá tải lựa chọn. |
| Pain step đau nhất là gì? | Bước tự lọc và so sánh nhiều quán. User không biết quán nào thật sự hợp với nhu cầu cụ thể như học bài, làm việc, yên tĩnh, có wifi, đẹp để chụp ảnh hoặc gần vị trí hiện tại. |
| AI leverage point nằm ở bước nào? | AI / hệ thống có thể chen vào bước lọc lựa chọn: hiểu nhanh nhu cầu của user và rút gọn danh sách quán từ rất nhiều lựa chọn xuống còn vài gợi ý dễ quyết định. |
| Điểm còn mơ hồ nhất trước khi vào hypothesis? | Chưa chắc user có thật sự cần một app riêng để tìm quán nhanh hơn hay họ vẫn thấy Google Maps đủ dùng. Cần test xem “tiết kiệm thời gian chọn quán” có phải pain đủ mạnh không. |

---

## Bước 1 — Hypothesis

| Câu hỏi | Điền |
|---|---|
| Hypothesis bạn chọn là gì? | Người dùng cần CoffeeHolic vì họ không muốn tốn thời gian tự tìm và so sánh nhiều quán cà phê. Nếu app giúp họ chọn quán nhanh hơn, họ sẽ có xu hướng dùng app. |
| Hypothesis này thuộc phần nào của dự án? | Thuộc phần value proposition chính của CoffeeHolic: giúp người dùng tìm quán cà phê phù hợp nhanh hơn. |
| Nếu nó sai thì chuyện gì sập / yếu đi? | Nếu người dùng không thấy việc tìm quán là mất thời gian, hoặc không cần app hỗ trợ chọn quán, thì hướng xây recommendation app sẽ yếu đi rõ rệt. |
| Vì sao chọn hypothesis này để làm bài hôm nay? | Đây là giả định nền tảng nhất của dự án. Trước khi đầu tư vào recommendation engine, similarity, backend API hoặc AI flow, nhóm cần kiểm tra xem người dùng có thật sự cần một cách chọn quán nhanh hơn không. |

---

## Bước 2 — Current Approach

| Câu hỏi | Điền |
|---|---|
| Dự án đang định làm gì để test hypothesis này? | Nhóm đang xây CoffeeHolic như một app recommendation: user swipe chọn 1–2 quán yêu thích, hệ thống phân tích similarity, sau đó trả về danh sách quán phù hợp với phần trăm match, rating, địa chỉ, mô tả và nút Google Maps / View Details. |
| Cách đó có cần build gì tương đối lớn không? | Có. Cần frontend flow, backend API, dữ liệu quán, recommendation logic, similarity service, response model và phần hiển thị kết quả. |
| Cách đó tốn gì? | Tốn thời gian code, dữ liệu quán, logic recommendation, thiết kế UI, kiểm thử API, kiểm thử frontend và xử lý các case dữ liệu thiếu hoặc sai. |
| Vì sao cách hiện tại đang đắt hoặc chậm? | Vì nhóm đang gần như xây một recommendation product tương đối hoàn chỉnh trước khi chắc chắn rằng user có thật sự cần app để tiết kiệm thời gian tìm quán hay không. |
| Câu hỏi muốn tự ép mình hỏi lại là gì? | Có cách nào rẻ hơn để test nhu cầu “chọn quán nhanh, đỡ mất thời gian” trước khi build recommendation engine không? |

---

## Bước 3 — Ba Cách Rẻ Hơn

### Cách test A — Quick Cafe Picker

| Câu hỏi | Điền |
|---|---|
| Tên hướng test A | Quick Cafe Picker |
| Loại artifact | Wireframe / clickable Figma prototype |
| Người dùng sẽ thấy gì? | User thấy flow 3 bước: chọn mục đích đi cafe, chọn vibe / ưu tiên, sau đó nhận 3 quán phù hợp. |
| Phía sau bạn sẽ làm gì? | Không cần recommendation engine thật. Prototype dùng dữ liệu mock hoặc rule đơn giản. |
| Vì sao cách này rẻ hơn current approach? | Không cần similarity, không cần AI phức tạp, không cần backend hoàn chỉnh. |
| Nó giúp học được gì? | User có thích flow hỏi nhanh vài câu rồi nhận kết quả ngay không; user có thấy nhanh hơn Google Maps không. |
| Nó chưa giúp học được gì? | Chưa kiểm chứng chất lượng thuật toán recommendation thật. |
| Artifact A sẽ nằm ở đâu? | Present board — section Quick Cafe Picker |

### Cách test B — One-tap Cafe Collections

| Câu hỏi | Điền |
|---|---|
| Tên hướng test B | One-tap Cafe Collections |
| Loại artifact | Wireframe / collection board / clickable Figma prototype |
| Người dùng sẽ thấy gì? | User thấy các bộ sưu tập quán có sẵn theo nhu cầu: Study Cafes, Work-friendly, Date Cafes, Photo-friendly. |
| Phía sau bạn sẽ làm gì? | Nhóm tự curate danh sách quán theo category / tag. |
| Vì sao cách này rẻ hơn current approach? | Không cần recommendation engine, không cần user swipe seed cafe, không cần ranking cá nhân hóa. |
| Nó giúp học được gì? | Collection nào hấp dẫn nhất, nhu cầu nào phổ biến nhất, user có thấy nhanh hơn tự search không. |
| Nó chưa giúp học được gì? | Chưa test personalization theo từng user. |
| Artifact B sẽ nằm ở đâu? | Present board — section One-tap Cafe Collections |

### Cách test C — Fast Match via Google Maps

| Câu hỏi | Điền |
|---|---|
| Tên hướng test C | Fast Match via Google Maps |
| Loại artifact | Fake-door screen / clickable Figma prototype |
| Người dùng sẽ thấy gì? | User chọn nhanh nhu cầu và ưu tiên, sau đó app tạo sẵn Google Maps search query phù hợp. |
| Phía sau bạn sẽ làm gì? | App chỉ map lựa chọn của user thành query Google Maps. |
| Vì sao cách này rẻ hơn current approach? | Không cần recommendation engine, database quán lớn, ranking hay similarity. |
| Nó giúp học được gì? | User có thấy shortcut Google Maps hữu ích không; user có bấm Open in Google Maps không. |
| Nó chưa giúp học được gì? | Không kiểm soát được chất lượng kết quả Google Maps. |
| Artifact C sẽ nằm ở đâu? | Present board — section Fast Match via Google Maps |

---

## Bước 5 — So Sánh Nhanh

| Tiêu chí | Cách A: Quick Cafe Picker | Cách B: One-tap Collections | Cách C: Fast Match via Google Maps |
|---|---|---|---|
| Nhanh hơn current approach ở đâu? | Không cần swipe nhiều quán, chỉ trả lời vài câu hỏi. | Không cần trả lời câu hỏi, chỉ chọn collection có sẵn. | Không cần app tự trả kết quả, mở thẳng Google Maps bằng query tốt hơn. |
| Rẻ hơn current approach ở đâu? | Dùng rule/tag thay vì similarity engine. | Dùng danh sách curate thay vì recommendation cá nhân hóa. | Không cần database/recommendation, chỉ tạo Google Maps query. |
| Gần với hành vi thật tới đâu? | Khá gần, vì user thật sự chọn nhu cầu rồi xem quán. | Gần vừa phải, giống browsing danh sách. | Rất gần với hành vi hiện tại vì user vẫn dùng Google Maps. |
| Học được điều gì rõ nhất? | User có thích flow chọn nhanh không. | Nhu cầu / collection nào hấp dẫn nhất. | User có cần shortcut để search Google Maps nhanh hơn không. |
| Giới hạn lớn nhất là gì? | Chưa test recommendation thật. | Ít cá nhân hóa, có thể quá chung. | Phụ thuộc vào Google Maps, CoffeeHolic chưa tạo giá trị riêng mạnh. |

**Cách thuyết phục nhất khi present:** Prototype A — Quick Cafe Picker.  
**Cách dễ bị phản biện nhất:** Prototype C — Fast Match via Google Maps.  
**Cách rẻ nhất nếu build MVP thật:** Prototype C — Fast Match via Google Maps.

---

## Script mở đầu 30 giây

CoffeeHolic đang giải quyết vấn đề người dùng mất thời gian tìm quán cà phê phù hợp. Current approach của nhóm là xây một app recommendation khá đầy đủ, có swipe chọn quán, similarity và kết quả gợi ý. Nhưng trước khi đầu tư vào recommendation engine, nhóm muốn test hypothesis quan trọng hơn: người dùng có thật sự cần một cách chọn quán nhanh hơn không. Vì vậy nhóm đề xuất 3 prototype rẻ hơn: Quick Cafe Picker, One-tap Cafe Collections và Fast Match via Google Maps.
