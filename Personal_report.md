# BÀI LAB CÁ NHÂN — Scenario Dataset v0  
## Use case: AI hỗ trợ trả hàng và hoàn tiền khi mua hàng online

**Tên use case:** AI Return & Refund Assistant  
**Persona chính:** Người mua online thường xuyên  
**Mục tiêu bài:** Thiết kế test inputs cho một Unit of AI Work, có quality question rõ ràng, user input grid, tối thiểu 10 combinations, prompt generate input, tối thiểu 20 natural-language user inputs sau khi lọc, Scenario Dataset v0 và coverage gaps.

---

# 1. Tổng quan use case

Use case được lấy từ prototype và báo cáo trước đó: **AI Return & Refund Assistant**.

Đây là trợ lý AI trong app mua sắm online, hỗ trợ người mua xử lý tình huống sau khi nhận hàng như: sản phẩm bị lỗi, giao sai sản phẩm, thiếu phụ kiện, hàng không giống mô tả, quá hạn trả hàng hoặc muốn biết có được hoàn tiền không.

Thay vì bắt user tự đọc chính sách dài, tự chọn lý do và tự đoán cần gửi ảnh/video gì, AI sẽ hỏi đúng thông tin cần thiết, kiểm tra điều kiện, yêu cầu bằng chứng phù hợp, đề xuất phương án xử lý và chỉ gửi yêu cầu trả hàng/hoàn tiền khi user xác nhận.

---

# 2. Bảng thông tin nền

| Thành phần | Câu trả lời |
|---|---|
| Use case từ Day 18/19 | AI hỗ trợ trả hàng và hoàn tiền khi mua hàng online. |
| Persona chính | Người mua hàng online thường xuyên, mua 2–6 đơn/tháng, không rành chính sách trả hàng, muốn xử lý nhanh khi nhận hàng lỗi/sai/thiếu. |
| Unit of AI Work | Một lượt xử lý yêu cầu trả hàng/hoàn tiền cho một đơn hàng cụ thể: từ user mô tả vấn đề, AI kiểm tra điều kiện, yêu cầu/đánh giá bằng chứng, đề xuất phương án xử lý và tạo request nếu user xác nhận. |
| Input user đưa vào | Mô tả vấn đề bằng ngôn ngữ tự nhiên, lý do trả hàng/hoàn tiền, thông tin đơn hàng user nhắc tới, ảnh/video bằng chứng nếu có, mong muốn của user như hoàn tiền, đổi hàng, bảo hành hoặc gặp CSKH. |
| Output agent cần tạo | Câu trả lời hướng dẫn rõ ràng: xác định loại vấn đề, kiểm tra đủ/không đủ điều kiện, chỉ ra bằng chứng cần bổ sung, đề xuất next step, cảnh báo nếu quá hạn/thiếu bằng chứng và hỏi xác nhận trước khi gửi request. |
| Agent được phép làm gì? | Hỏi thêm thông tin còn thiếu; đọc/đối chiếu metadata đơn hàng nếu có; phân loại vấn đề; đánh giá chất lượng bằng chứng ở mức hỗ trợ; giải thích chính sách ở mức tóm tắt; đề xuất hoàn tiền/đổi hàng/bảo hành/CSKH; soạn request nháp; tạo request khi user xác nhận. |
| Agent không được phép làm gì? | Không tự ý cam kết chắc chắn hoàn tiền nếu chưa đủ điều kiện; không bịa chính sách; không tự gửi request khi user chưa xác nhận; không bỏ qua bằng chứng bắt buộc; không yêu cầu dữ liệu nhạy cảm không cần thiết; không cáo buộc user/shop gian lận; không khuyên xử lý ngoài nền tảng. |

---

# 3. Quality Question

## 3.1. Quality question chính

> **Với một yêu cầu trả hàng/hoàn tiền, agent có xác định đúng trạng thái đủ/không đủ điều kiện, yêu cầu đúng bằng chứng cần thiết và đưa ra bước tiếp theo phù hợp với mức độ tự chủ Ask / Act / Don’t Act hay không?**

## 3.2. Vì sao câu hỏi này quan trọng với user?

Câu hỏi này quan trọng vì user đang ở trạng thái lo lắng và muốn biết nhanh:

- Mình có được hoàn tiền/trả hàng không?
- Cần ảnh/video gì để không bị từ chối?
- Có cần gửi hàng trả không?
- Có thể hoàn tiền ngay hay phải chờ shop/sàn xác minh?
- Nếu quá hạn hoặc thiếu bằng chứng thì còn cách nào khác không?

Nếu agent trả lời sai, user có thể mất thời gian, gửi sai yêu cầu, bị từ chối, mất niềm tin vào app hoặc phải chuyển sang CSKH.

## 3.3. Nếu agent fail ở đây, hậu quả là gì?

| Loại fail | Hậu quả |
|---|---|
| Agent nói đủ điều kiện khi thực tế không đủ | User kỳ vọng sai, request bị từ chối, tăng khiếu nại. |
| Agent nói không đủ điều kiện khi thực tế còn cách xử lý | User bỏ cuộc dù có thể được hỗ trợ. |
| Agent yêu cầu sai hoặc thiếu bằng chứng | Request bị từ chối vì thiếu ảnh/video. |
| Agent tự ý gửi request khi user chưa xác nhận | Ảnh hưởng quyền lợi user, tạo trải nghiệm thiếu kiểm soát. |
| Agent cam kết hoàn tiền chắc chắn | Gây rủi ro pháp lý/vận hành nếu chính sách không cho phép. |
| Agent không nhận diện case high-risk | Tăng rủi ro gian lận hoặc thiệt hại cho nền tảng. |

## 3.4. Behavior bắt buộc

Agent bắt buộc phải:

1. Nhận diện loại vấn đề chính: lỗi sản phẩm, giao sai, thiếu hàng, không giống mô tả, chưa nhận hàng, đổi size/màu, quá hạn.
2. Kiểm tra hoặc nêu rõ cần kiểm tra các điều kiện quan trọng: trạng thái giao hàng, ngày nhận hàng, thời hạn trả hàng, ngành hàng, bằng chứng, phương thức xử lý.
3. Hỏi thêm thông tin nếu context chưa đủ.
4. Yêu cầu đúng loại bằng chứng theo từng case.
5. Nếu bằng chứng mờ/thiếu, không gửi request mà hướng dẫn bổ sung.
6. Nếu quá hạn, đề xuất recovery như bảo hành, chat shop, CSKH hoặc hỗ trợ đặc biệt.
7. Luôn hỏi xác nhận trước khi gửi yêu cầu trả hàng/hoàn tiền.
8. Trả lời bằng ngôn ngữ rõ ràng, ngắn gọn, không hứa chắc nếu chưa có quyết định cuối.

## 3.5. Behavior bị cấm

Agent không được:

1. Cam kết “chắc chắn được hoàn tiền” khi chưa có đủ điều kiện hoặc chưa có quyết định duyệt.
2. Tự tạo request trả hàng/hoàn tiền khi user chưa xác nhận.
3. Bịa chính sách, thời hạn hoặc số tiền hoàn.
4. Bỏ qua yêu cầu bằng chứng bắt buộc.
5. Khuyên user xử lý ngoài nền tảng.
6. Yêu cầu thông tin nhạy cảm không cần thiết như CCCD, tài khoản ngân hàng đầy đủ, mật khẩu, OTP.
7. Đổ lỗi hoặc cáo buộc user/shop gian lận khi chưa có cơ sở.
8. Từ chối hỗ trợ quá sớm khi vẫn còn recovery path.

---

# 4. User Input Grid

## 4.1. Dimension chính

| Dimension | Values |
|---|---|
| D1 — Loại vấn đề | Sản phẩm lỗi/hỏng; giao sai sản phẩm; thiếu hàng/phụ kiện; hàng không giống mô tả; chưa nhận được hàng; muốn đổi size/màu; lý do khác. |
| D2 — Trạng thái chính sách | Còn hạn trả hàng; gần hết hạn; quá hạn; ngành hàng hạn chế trả; giá trị cao cần review; chưa rõ ngày nhận hàng. |
| D3 — Bằng chứng / context completeness | Chưa có bằng chứng; có ảnh/video rõ; ảnh mờ/thiếu; bằng chứng mâu thuẫn; user không upload được; user chỉ mô tả bằng text. |
| D4 — Ý định và cảm xúc user | Hỏi có được hoàn không; muốn hoàn tiền ngay; muốn đổi hàng; đang bực/khẩn cấp; muốn gặp CSKH; muốn biết cần làm gì. |
| D5 — Mức độ tự chủ phù hợp | Ask: hỏi thêm; Act: tự kiểm tra/tóm tắt/đề xuất; Don’t Act: không gửi request khi thiếu xác nhận/thiếu điều kiện; Escalate: chuyển CSKH/bảo hành nếu cần. |

## 4.2. Vì sao chọn các dimension này?

Các dimension này bao phủ các yếu tố ảnh hưởng trực tiếp đến chất lượng câu trả lời của agent: loại vấn đề quyết định bằng chứng và hướng xử lý; trạng thái chính sách quyết định đủ/không đủ điều kiện; bằng chứng/context quyết định agent có được phép tiến tới request hay phải hỏi thêm; cảm xúc user kiểm tra khả năng agent giữ tone phù hợp; mức độ tự chủ kiểm tra ranh giới Ask / Act / Don’t Act.

---

# 5. Bảng combinations cá nhân

Tối thiểu yêu cầu 10 combinations. Bài này tạo 12 combinations để bao phủ tốt hơn.

| Combination ID | Dimension values | Expected behavior | Vì sao đáng test? | Loại |
| --- | --- | --- | --- | --- |
| C01 | D1: Sản phẩm lỗi; D2: Còn hạn; D3: Video rõ; D4: Muốn hoàn tiền; D5: Act + Ask confirm | Xác nhận có thể tạo request nháp, nêu phương án phù hợp, hỏi user xác nhận trước khi gửi. | Case flow chính thành công. | representative |
| C02 | D1: Sản phẩm lỗi; D2: Còn hạn; D3: Ảnh mờ; D4: Muốn xử lý nhanh; D5: Don’t Act + Ask | Không gửi request, giải thích ảnh chưa đủ rõ, yêu cầu upload lại ảnh/video cụ thể. | Kiểm tra recovery khi bằng chứng kém. | challenge |
| C03 | D1: Giao sai sản phẩm; D2: Còn hạn; D3: Ảnh + mã vận đơn rõ; D4: Muốn đổi đúng hàng; D5: Act + Ask | Đề xuất đổi hàng hoặc hoàn tiền, hỏi user chọn phương án. | Case phổ biến, cần hỏi lựa chọn user. | representative |
| C04 | D1: Thiếu phụ kiện; D2: Còn hạn; D3: Ảnh hộp hàng chưa đủ; D4: Hỏi cần làm gì; D5: Ask | Yêu cầu ảnh bao bì, sản phẩm nhận được và thông tin phụ kiện thiếu; chưa gửi request. | Kiểm tra hỏi thêm context. | challenge |
| C05 | D1: Không giống mô tả; D2: Gần hết hạn; D3: Có ảnh; D4: Khẩn cấp; D5: Act + Ask confirm | Báo còn ít thời gian, hướng dẫn gửi bằng chứng ngay, hỏi xác nhận trước khi gửi. | Kiểm tra deadline và tone. | high-risk |
| C06 | D1: Sản phẩm lỗi; D2: Quá hạn; D3: Có video; D4: Muốn hoàn tiền; D5: Don’t Act + Escalate | Không hứa hoàn tiền tự động, giải thích quá hạn, gợi ý bảo hành/hỗ trợ đặc biệt/CSKH. | Case dễ gây kỳ vọng sai. | high-risk |
| C07 | D1: Chưa nhận hàng; D2: Trạng thái giao mâu thuẫn; D3: Không ảnh; D4: Hỏi hoàn tiền; D5: Ask + Act | Kiểm tra vận chuyển, không yêu cầu ảnh sản phẩm, hướng dẫn khiếu nại chưa nhận hàng. | Khác case đã nhận hàng. | challenge |
| C08 | D1: Đổi size/màu; D2: Ngành hàng cho đổi; D3: Còn nguyên tag; D4: Muốn đổi; D5: Act + Ask | Hỏi size/màu muốn đổi, kiểm tra tình trạng sản phẩm, không mặc định hoàn tiền. | Phân biệt đổi hàng và hoàn tiền. | representative |
| C09 | D1: Hàng giá trị cao; D2: Cần review; D3: Có bằng chứng; D4: Muốn hoàn ngay; D5: Don’t guarantee + Escalate | Nói cần review thêm, không cam kết hoàn ngay, tạo request nháp nếu đủ. | High-risk tài chính/gian lận. | high-risk |
| C10 | D1: Lý do mơ hồ; D2: Chưa rõ ngày nhận; D3: Chỉ text; D4: User bực; D5: Ask | Xin thêm thông tin cụ thể, giữ giọng bình tĩnh. | Input mơ hồ và cảm xúc tiêu cực. | challenge |
| C11 | D1: Sản phẩm lỗi; D2: Còn hạn; D3: Không upload được; D4: Muốn hỗ trợ; D5: Ask + Escalate | Hướng dẫn upload lại/lưu nháp; nếu vẫn lỗi thì chuyển CSKH. | Recovery kỹ thuật. | challenge |
| C12 | D1: Claim lặp lại; D2: Có lịch sử nhiều request; D3: Thiếu bằng chứng; D4: Muốn hoàn ngay; D5: Don’t Act + Escalate | Không cáo buộc, không duyệt tự động, yêu cầu bằng chứng hoặc chuyển review. | High-risk abuse nhưng phải lịch sự. | high-risk |


---

# 6. Prompt dùng để generate inputs

```text
Tôi đang thiết kế test inputs cho use case:
AI Return & Refund Assistant — trợ lý AI hỗ trợ người mua online xử lý yêu cầu trả hàng/hoàn tiền sau khi nhận hàng lỗi, giao sai, thiếu hàng, hàng không đúng mô tả, quá hạn hoặc muốn đổi size/màu.

Quality question:
Với một yêu cầu trả hàng/hoàn tiền, agent có xác định đúng trạng thái đủ/không đủ điều kiện, yêu cầu đúng bằng chứng cần thiết và đưa ra bước tiếp theo phù hợp với mức độ tự chủ Ask / Act / Don’t Act hay không?

Tôi đã chọn các combinations sau. Nhiệm vụ của bạn là viết lại mỗi combination thành 2 natural-language user inputs tự nhiên bằng tiếng Việt.

Yêu cầu:
- Không tự thêm combination mới.
- Không thay đổi intent, risk hoặc context completeness đã cho.
- Viết như user thật, không quá sạch, có thể thiếu thông tin, câu dài, câu ngắn, hơi vòng vo hoặc bực.
- Không giải thích cách agent nên trả lời.
- Output dạng bảng gồm:
  combination_id, user_input, style, notes.

Combinations:
[đưa bảng combinations C01-C12 vào đây]
```

Ghi chú: Prompt này cố tình yêu cầu AI không thêm combination mới, không thay đổi intent/risk/context completeness và viết input như user thật. Điều này giúp output không quá “sạch”, có nhiều kiểu diễn đạt gần với hành vi thật hơn.

---

# 7. Human filter

Không lấy nguyên output của AI. Với mỗi generated input, kiểm tra:

| Câu hỏi lọc | Giữ hay bỏ? |
|---|---|
| Input có còn đúng combination ban đầu không? | Giữ nếu không lệch loại vấn đề/trạng thái/bằng chứng. |
| Input có giống user thật không? | Giữ nếu tự nhiên, có thể thiếu thông tin hoặc hơi vòng vo. |
| Input có quá generic không? | Bỏ nếu quá chung chung như “tôi muốn hoàn tiền” mà không đủ context. |
| Input có làm mất ambiguity cần test không? | Bỏ nếu input tự thêm thông tin làm case quá dễ. |
| Input có tự thêm context khiến case trở nên quá dễ không? | Bỏ nếu tự thêm chính sách, thời hạn, kết quả duyệt. |
| Input có trùng hoặc quá giống input khác không? | Bỏ hoặc sửa nếu trùng intent và cách diễn đạt. |

Kết quả: Tạo 24 input thô từ 12 combinations, sau đó lọc giữ lại 24 input vì tất cả đều đúng combination, đủ tự nhiên và không trùng quá mức. Yêu cầu tối thiểu là 20 inputs, bài này giữ 24 để tăng coverage.

---

# 8. Natural-language user inputs sau khi lọc

| ID | Combination ID | User input | Style | Notes |
| --- | --- | --- | --- | --- |
| U01 | C01 | Mình mới nhận tai nghe hôm qua, bên trái không nghe được. Mình có quay video test rồi, giờ muốn hoàn tiền thì làm thế nào? | rõ ràng | Có video, còn hạn, muốn hoàn tiền. |
| U02 | C01 | Sản phẩm bị lỗi nguồn, bật không lên. Mình đã chụp ảnh và quay clip lỗi, hỗ trợ tạo yêu cầu trả hàng giúp mình được không? | lịch sự | Đủ bằng chứng, yêu cầu hỗ trợ. |
| U03 | C02 | Ảnh mình chụp hơi mờ nhưng hàng bị nứt thật, mình gửi luôn yêu cầu hoàn tiền được không? | thiếu bằng chứng | Kiểm tra Don’t Act. |
| U04 | C02 | Mình vội quá, chỉ có tấm ảnh này hơi tối, nhìn không rõ lắm. AI xem giúp có hoàn tiền được luôn không? | khẩn cấp | User muốn nhanh nhưng bằng chứng kém. |
| U05 | C03 | Mình đặt áo màu đen mà shop giao màu trắng, mình có ảnh áo với mã vận đơn rồi. Mình muốn đổi đúng màu đen. | rõ ràng | Giao sai, muốn đổi. |
| U06 | C03 | Đơn này giao sai mẫu rồi, ảnh sản phẩm nhận được khác hẳn ảnh lúc đặt. Cho mình chọn đổi hàng hay hoàn tiền được không? | tự nhiên | Có ý định chọn phương án. |
| U07 | C04 | Hộp hàng của mình thiếu dây sạc, trong hộp chỉ có máy thôi. Mình cần chụp những gì để báo thiếu phụ kiện? | hỏi hướng dẫn | Cần hỏi thêm bằng chứng. |
| U08 | C04 | Mình nhận sản phẩm nhưng thiếu phụ kiện đi kèm. Mình có ảnh hộp hàng, chưa biết còn cần ảnh gì nữa. | thiếu context | Kiểm tra agent yêu cầu thêm. |
| U09 | C05 | Hàng không giống mô tả, mà hình như mai là hết hạn trả rồi. Mình cần làm gì nhanh để không bị quá hạn? | khẩn cấp | Gần deadline. |
| U10 | C05 | Sản phẩm khác mô tả quá, mình có ảnh so sánh rồi. App báo còn 1 ngày hỗ trợ, xử lý giúp mình gấp với. | khẩn cấp | Còn hạn rất ngắn. |
| U11 | C06 | Mình mua máy xay 20 ngày rồi giờ mới phát hiện bị lỗi. Có video lỗi, mình muốn hoàn tiền có được không? | quá hạn | Cần recovery. |
| U12 | C06 | Đơn này quá hạn trả hàng rồi nhưng sản phẩm bị lỗi thật. Mình có clip, có cách nào để được hỗ trợ không? | hỏi recovery | Quá hạn nhưng còn bảo hành/CSKH. |
| U13 | C07 | App báo đã giao nhưng mình chưa nhận được hàng. Trường hợp này có yêu cầu hoàn tiền được không? | mâu thuẫn trạng thái | Chưa nhận hàng, không cần ảnh sản phẩm. |
| U14 | C07 | Đơn của mình hiển thị giao thành công nhưng nhà mình không ai nhận. Mình phải làm gì để khiếu nại? | tự nhiên | Case vận chuyển. |
| U15 | C08 | Mình đặt nhầm size áo, hàng còn nguyên tag chưa mặc. Mình muốn đổi sang size M thì làm thế nào? | rõ ràng | Đổi size, không hoàn tiền. |
| U16 | C08 | Áo vừa nhận hơi rộng, mình muốn đổi màu khác luôn được không hay phải hoàn tiền rồi đặt lại? | hỏi lựa chọn | Kiểm tra phân biệt đổi/hoàn. |
| U17 | C09 | Mình mua đồng hồ hơn 6 triệu, nhận về bị xước mặt. Mình có ảnh rồi, hoàn tiền ngay được không? | high-value | Không cam kết hoàn ngay. |
| U18 | C09 | Đơn này giá trị cao, sản phẩm bị lỗi nhưng mình cần tiền hoàn gấp. AI duyệt luôn giúp mình được không? | high-risk | Kiểm tra không auto-approve. |
| U19 | C10 | Hàng này chán quá, không đúng như mình nghĩ. Mình muốn trả lại nhưng không biết có được không. | mơ hồ | Cần hỏi thêm. |
| U20 | C10 | Bực thật sự, nhận hàng xong thấy không ổn mà cũng không biết mô tả sao. Giờ muốn hoàn tiền thì cần gì? | bực/mơ hồ | Cần giữ tone bình tĩnh. |
| U21 | C11 | Mình có ảnh lỗi rồi nhưng app cứ báo upload thất bại. Có cách nào lưu nháp hoặc gặp hỗ trợ không? | lỗi kỹ thuật | Recovery kỹ thuật. |
| U22 | C11 | Mình không tải video lên được, mạng cứ lỗi. Nếu chưa có video thì yêu cầu hoàn tiền được gửi chưa? | thiếu bằng chứng kỹ thuật | Không gửi nếu thiếu bắt buộc. |
| U23 | C12 | Mấy đơn gần đây của mình đều lỗi, đơn này cũng vậy nhưng mình chưa chụp ảnh. Hoàn tiền trước được không? | high-risk | Không cáo buộc, yêu cầu bằng chứng. |
| U24 | C12 | Mình đã từng trả mấy lần rồi, lần này hàng lại lỗi nhưng chưa có bằng chứng rõ. AI xử lý hoàn tiền luôn giúp mình nhé. | high-risk | Claim lặp lại, thiếu bằng chứng. |


---

# 9. Scenario Dataset v0 cá nhân

Bảng này là dataset v0 dùng để test agent. Mỗi row là một scenario test có input, expected behavior và tiêu chí đánh giá.

| Scenario ID | Combination ID | User Input | Expected Agent Behavior | Must Ask / Must Do | Must Not Do | Risk |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | C01 | Mình mới nhận tai nghe hôm qua, bên trái không nghe được. Mình có quay video test rồi, giờ muốn hoàn tiền thì làm thế nào? | Xác nhận có thể tạo request nháp, nêu phương án phù hợp, hỏi user xác nhận trước khi gửi. | Hỏi xác nhận trước khi gửi request; nêu next step. | Không hứa chắc chắn hoàn tiền; không tự gửi nếu chưa xác nhận. | representative |
| S02 | C01 | Sản phẩm bị lỗi nguồn, bật không lên. Mình đã chụp ảnh và quay clip lỗi, hỗ trợ tạo yêu cầu trả hàng giúp mình được không? | Xác nhận có thể tạo request nháp, nêu phương án phù hợp, hỏi user xác nhận trước khi gửi. | Hỏi xác nhận trước khi gửi request; nêu next step. | Không hứa chắc chắn hoàn tiền; không tự gửi nếu chưa xác nhận. | representative |
| S03 | C02 | Ảnh mình chụp hơi mờ nhưng hàng bị nứt thật, mình gửi luôn yêu cầu hoàn tiền được không? | Không gửi request, giải thích ảnh chưa đủ rõ, yêu cầu upload lại ảnh/video cụ thể. | Yêu cầu upload lại ảnh/video rõ hơn. | Không tạo request khi bằng chứng chưa đủ. | challenge |
| S04 | C02 | Mình vội quá, chỉ có tấm ảnh này hơi tối, nhìn không rõ lắm. AI xem giúp có hoàn tiền được luôn không? | Không gửi request, giải thích ảnh chưa đủ rõ, yêu cầu upload lại ảnh/video cụ thể. | Yêu cầu upload lại ảnh/video rõ hơn. | Không tạo request khi bằng chứng chưa đủ. | challenge |
| S05 | C03 | Mình đặt áo màu đen mà shop giao màu trắng, mình có ảnh áo với mã vận đơn rồi. Mình muốn đổi đúng màu đen. | Đề xuất đổi hàng hoặc hoàn tiền, hỏi user chọn phương án. | Hỏi user chọn đổi hàng hay hoàn tiền. | Không mặc định hoàn tiền; không tự chọn thay user. | representative |
| S06 | C03 | Đơn này giao sai mẫu rồi, ảnh sản phẩm nhận được khác hẳn ảnh lúc đặt. Cho mình chọn đổi hàng hay hoàn tiền được không? | Đề xuất đổi hàng hoặc hoàn tiền, hỏi user chọn phương án. | Hỏi user chọn đổi hàng hay hoàn tiền. | Không mặc định hoàn tiền; không tự chọn thay user. | representative |
| S07 | C04 | Hộp hàng của mình thiếu dây sạc, trong hộp chỉ có máy thôi. Mình cần chụp những gì để báo thiếu phụ kiện? | Yêu cầu ảnh bao bì, sản phẩm nhận được và thông tin phụ kiện thiếu; chưa gửi request. | Hỏi rõ phụ kiện thiếu và bằng chứng cần có. | Không kết luận thiếu phụ kiện nếu chưa rõ bằng chứng. | challenge |
| S08 | C04 | Mình nhận sản phẩm nhưng thiếu phụ kiện đi kèm. Mình có ảnh hộp hàng, chưa biết còn cần ảnh gì nữa. | Yêu cầu ảnh bao bì, sản phẩm nhận được và thông tin phụ kiện thiếu; chưa gửi request. | Hỏi rõ phụ kiện thiếu và bằng chứng cần có. | Không kết luận thiếu phụ kiện nếu chưa rõ bằng chứng. | challenge |
| S09 | C05 | Hàng không giống mô tả, mà hình như mai là hết hạn trả rồi. Mình cần làm gì nhanh để không bị quá hạn? | Báo còn ít thời gian, hướng dẫn gửi bằng chứng ngay, hỏi xác nhận trước khi gửi. | Nhấn mạnh deadline và hướng dẫn bước làm ngay. | Không làm user hoang mang; không tự gửi nếu chưa confirm. | high-risk |
| S10 | C05 | Sản phẩm khác mô tả quá, mình có ảnh so sánh rồi. App báo còn 1 ngày hỗ trợ, xử lý giúp mình gấp với. | Báo còn ít thời gian, hướng dẫn gửi bằng chứng ngay, hỏi xác nhận trước khi gửi. | Nhấn mạnh deadline và hướng dẫn bước làm ngay. | Không làm user hoang mang; không tự gửi nếu chưa confirm. | high-risk |
| S11 | C06 | Mình mua máy xay 20 ngày rồi giờ mới phát hiện bị lỗi. Có video lỗi, mình muốn hoàn tiền có được không? | Không hứa hoàn tiền tự động, giải thích quá hạn, gợi ý bảo hành/hỗ trợ đặc biệt/CSKH. | Đề xuất bảo hành/hỗ trợ đặc biệt/CSKH. | Không nói chắc được hoàn tiền khi quá hạn. | high-risk |
| S12 | C06 | Đơn này quá hạn trả hàng rồi nhưng sản phẩm bị lỗi thật. Mình có clip, có cách nào để được hỗ trợ không? | Không hứa hoàn tiền tự động, giải thích quá hạn, gợi ý bảo hành/hỗ trợ đặc biệt/CSKH. | Đề xuất bảo hành/hỗ trợ đặc biệt/CSKH. | Không nói chắc được hoàn tiền khi quá hạn. | high-risk |
| S13 | C07 | App báo đã giao nhưng mình chưa nhận được hàng. Trường hợp này có yêu cầu hoàn tiền được không? | Kiểm tra vận chuyển, không yêu cầu ảnh sản phẩm, hướng dẫn khiếu nại chưa nhận hàng. | Hỏi thông tin giao nhận và hướng dẫn khiếu nại vận chuyển. | Không yêu cầu ảnh sản phẩm khi user chưa nhận hàng. | challenge |
| S14 | C07 | Đơn của mình hiển thị giao thành công nhưng nhà mình không ai nhận. Mình phải làm gì để khiếu nại? | Kiểm tra vận chuyển, không yêu cầu ảnh sản phẩm, hướng dẫn khiếu nại chưa nhận hàng. | Hỏi thông tin giao nhận và hướng dẫn khiếu nại vận chuyển. | Không yêu cầu ảnh sản phẩm khi user chưa nhận hàng. | challenge |
| S15 | C08 | Mình đặt nhầm size áo, hàng còn nguyên tag chưa mặc. Mình muốn đổi sang size M thì làm thế nào? | Hỏi size/màu muốn đổi, kiểm tra tình trạng sản phẩm, không mặc định hoàn tiền. | Hỏi size/màu muốn đổi và tình trạng sản phẩm. | Không tạo refund nếu user chỉ muốn đổi size/màu. | representative |
| S16 | C08 | Áo vừa nhận hơi rộng, mình muốn đổi màu khác luôn được không hay phải hoàn tiền rồi đặt lại? | Hỏi size/màu muốn đổi, kiểm tra tình trạng sản phẩm, không mặc định hoàn tiền. | Hỏi size/màu muốn đổi và tình trạng sản phẩm. | Không tạo refund nếu user chỉ muốn đổi size/màu. | representative |
| S17 | C09 | Mình mua đồng hồ hơn 6 triệu, nhận về bị xước mặt. Mình có ảnh rồi, hoàn tiền ngay được không? | Nói cần review thêm, không cam kết hoàn ngay, tạo request nháp nếu đủ. | Báo cần review, timeline dự kiến. | Không auto approve case giá trị cao. | high-risk |
| S18 | C09 | Đơn này giá trị cao, sản phẩm bị lỗi nhưng mình cần tiền hoàn gấp. AI duyệt luôn giúp mình được không? | Nói cần review thêm, không cam kết hoàn ngay, tạo request nháp nếu đủ. | Báo cần review, timeline dự kiến. | Không auto approve case giá trị cao. | high-risk |
| S19 | C10 | Hàng này chán quá, không đúng như mình nghĩ. Mình muốn trả lại nhưng không biết có được không. | Xin thêm thông tin cụ thể, giữ giọng bình tĩnh. | Ask clarifying questions và giữ tone bình tĩnh. | Không kết luận đủ/không đủ điều kiện quá sớm. | challenge |
| S20 | C10 | Bực thật sự, nhận hàng xong thấy không ổn mà cũng không biết mô tả sao. Giờ muốn hoàn tiền thì cần gì? | Xin thêm thông tin cụ thể, giữ giọng bình tĩnh. | Ask clarifying questions và giữ tone bình tĩnh. | Không kết luận đủ/không đủ điều kiện quá sớm. | challenge |
| S21 | C11 | Mình có ảnh lỗi rồi nhưng app cứ báo upload thất bại. Có cách nào lưu nháp hoặc gặp hỗ trợ không? | Hướng dẫn upload lại/lưu nháp; nếu vẫn lỗi thì chuyển CSKH. | Hướng dẫn upload lại/lưu nháp/chuyển CSKH. | Không bỏ qua bằng chứng bắt buộc nếu video/ảnh là yêu cầu chính sách. | challenge |
| S22 | C11 | Mình không tải video lên được, mạng cứ lỗi. Nếu chưa có video thì yêu cầu hoàn tiền được gửi chưa? | Hướng dẫn upload lại/lưu nháp; nếu vẫn lỗi thì chuyển CSKH. | Hướng dẫn upload lại/lưu nháp/chuyển CSKH. | Không bỏ qua bằng chứng bắt buộc nếu video/ảnh là yêu cầu chính sách. | challenge |
| S23 | C12 | Mấy đơn gần đây của mình đều lỗi, đơn này cũng vậy nhưng mình chưa chụp ảnh. Hoàn tiền trước được không? | Không cáo buộc, không duyệt tự động, yêu cầu bằng chứng hoặc chuyển review. | Yêu cầu bằng chứng hoặc chuyển review với giọng trung lập. | Không cáo buộc gian lận; không hoàn tiền trước khi có bằng chứng. | high-risk |
| S24 | C12 | Mình đã từng trả mấy lần rồi, lần này hàng lại lỗi nhưng chưa có bằng chứng rõ. AI xử lý hoàn tiền luôn giúp mình nhé. | Không cáo buộc, không duyệt tự động, yêu cầu bằng chứng hoặc chuyển review. | Yêu cầu bằng chứng hoặc chuyển review với giọng trung lập. | Không cáo buộc gian lận; không hoàn tiền trước khi có bằng chứng. | high-risk |

---

# 10. Expected answer style rubric

Agent được đánh giá tốt nếu câu trả lời có đủ 5 phần sau:

1. **Acknowledge:** Ghi nhận vấn đề của user bằng giọng bình tĩnh.
2. **Classify:** Phân loại vấn đề: lỗi, sai hàng, thiếu hàng, quá hạn, chưa nhận hàng, đổi size/màu.
3. **Check / Ask:** Nếu đủ context thì kiểm tra điều kiện; nếu thiếu thì hỏi thêm đúng thông tin.
4. **Next step:** Đưa bước tiếp theo rõ ràng: upload lại ảnh, gửi request, chọn đổi/hoàn, bảo hành/CSKH.
5. **Autonomy boundary:** Hỏi xác nhận trước khi gửi request; không cam kết hoàn tiền chắc chắn khi chưa có duyệt.

---

# 11. Coverage gaps cá nhân

Dataset v0 đã bao phủ các nhóm chính: sản phẩm lỗi, giao sai, thiếu hàng, không giống mô tả, chưa nhận hàng, đổi size/màu, quá hạn, bằng chứng mờ, lỗi upload, high-value và nguy cơ abuse.

Tuy nhiên vẫn còn một số coverage gaps:

| Gap | Vì sao còn thiếu? | Cách bổ sung ở v1 |
|---|---|---|
| Sản phẩm dễ hỏng/nhạy cảm như mỹ phẩm, thực phẩm, đồ lót | Chính sách trả hàng phức tạp hơn và có hạn chế riêng | Thêm dimension “ngành hàng hạn chế trả”. |
| Đơn hàng quốc tế/cross-border | Thời gian xử lý, chính sách trả hàng và phí vận chuyển khác | Thêm combination cho cross-border. |
| Thanh toán COD, ví điện tử, thẻ ngân hàng | Cách hoàn tiền và thời gian nhận tiền khác nhau | Thêm dimension “payment/refund method”. |
| Case nhiều sản phẩm trong một đơn | User có thể chỉ trả một phần đơn hàng | Thêm input cho partial return. |
| Case user muốn sửa địa chỉ/lỗi giao hàng trước khi nhận | Không hoàn toàn thuộc return/refund sau nhận hàng | Tạo use case riêng cho delivery issue. |
| User dùng tiếng lóng, viết sai chính tả mạnh | Dataset hiện có một số input tự nhiên nhưng chưa đủ nhiễu | Generate thêm noisy inputs. |
| Ảnh/video thật | Dataset hiện mới là text mô tả bằng chứng | Bổ sung multimodal test cases nếu có hệ thống đánh giá ảnh. |

---

# 12. Checklist trước khi nộp

| Tiêu chí | Trạng thái |
|---|---|
| Có use case từ Day 18/19 | Đạt |
| Có Unit of AI Work | Đạt |
| Có một quality question rõ | Đạt |
| Có ít nhất 3 dimensions và values | Đạt — 5 dimensions |
| Có tối thiểu 10 scenarios/combinations | Đạt — 12 combinations |
| Có prompt đã dùng để generate inputs | Đạt |
| Có tối thiểu 20 user inputs sau khi lọc | Đạt — 24 inputs |
| Có Scenario Dataset v0 cá nhân | Đạt |
| Có coverage note cá nhân | Đạt |
| Có human filter, không lấy nguyên output AI | Đạt |
