.. SPDX-License-Identifier: GPL-2.0

.. _vi_VN_coding_assistants:

Trợ lý lập trình AI
+++++++++++++++++++

Tài liệu này đưa ra hướng dẫn cho các công cụ AI và nhà phát triển có dùng sự
hỗ trợ của AI khi đóng góp cho nhân Linux.

Các công cụ AI hỗ trợ phát triển nhân Linux nên tuân theo quy trình phát triển
nhân tiêu chuẩn:

* Documentation/translations/vi_VN/process/development-process.rst
* Documentation/translations/vi_VN/process/coding-style.rst
* Documentation/translations/vi_VN/process/submitting-patches.rst

Để biết hướng dẫn về nội dung do các trợ lý lập trình AI sinh ra, xem:

* Documentation/translations/vi_VN/process/generated-content.rst

Yêu cầu về giấy phép và pháp lý
===============================

Mọi đóng góp phải tuân thủ các yêu cầu về giấy phép của nhân:

* Mọi mã phải tương thích với GPL-2.0-only
* Dùng mã định danh SPDX phù hợp
* Xem Documentation/process/license-rules.rst để biết chi tiết

Signed-off-by và Developer Certificate of Origin
================================================

Các tác tử AI (AI agent) KHÔNG ĐƯỢC thêm thẻ Signed-off-by. Chỉ con người mới
có thể chứng nhận Developer Certificate of Origin (DCO) một cách hợp pháp.
Người gửi là con người chịu trách nhiệm về:

* Xem lại toàn bộ mã do AI sinh ra
* Bảo đảm tuân thủ các yêu cầu về giấy phép
* Tự thêm thẻ Signed-off-by của mình để chứng nhận DCO
* Chịu hoàn toàn trách nhiệm về đóng góp

Quy trình tìm và sửa lỗi
========================

Khi một trợ lý AI được dùng để tìm và sửa lỗi, nó **PHẢI** tuân theo ít nhất
các bước sau:

1. Trước khi bắt đầu, đọc toàn bộ tài liệu về quy trình được liệt kê ở trên,
   cũng như mọi tài liệu khác được nhắc đến trong yêu cầu. Không dựa vào các
   đoạn rời rạc tìm được bằng cách tìm theo từ khóa.
2. Ghi lại mã định danh commit và xác định vị trí lỗi theo hướng dẫn.
3. Với mọi lỗi tìm thấy mà không đơn giản, hãy xác minh rằng nó có vẻ có thật
   bằng cách thử tạo một chương trình tái hiện (reproducer) để chứng minh. Thiếu
   nó có thể khiến báo cáo bị bỏ qua, vì nhiều báo cáo lỗi chưa được xác minh
   gửi cho người duy trì hóa ra không hợp lệ. Dừng ở đây nếu cuối cùng lỗi có
   vẻ là sai.
4. Viết bản sửa cho lỗi. Phần này không phải tùy chọn: ngoại trừ một vài
   trường hợp rất hiếm, một trợ lý AI có khả năng tìm ra lỗi thì cũng có khả
   năng sửa nó. Lưu ý rằng các bản sửa viết trong cùng phiên đã dùng để tìm lỗi
   nhìn chung sẽ tốt hơn và chính xác hơn vì ngữ cảnh suy luận của LLM vẫn còn.
5. Biên dịch và xác minh rằng bản sửa hoạt động, bằng chương trình tái hiện
   hoặc bằng cách chạy lại một phân tích đầy đủ; bỏ mọi bản sửa không hoạt động
   và thử bản khác. Bản sửa không được thêm cảnh báo biên dịch và phải qua các
   kiểm tra của checkpatch.pl (xem submitting-patches.rst).
6. Commit bản sửa đã hoạt động với thông điệp chi tiết mô tả vấn đề, giải pháp
   và thẻ Fixes. Không thêm thẻ Signed-off-by.
7. Xác định người duy trì và danh sách thư bằng scripts/get_maintainer.pl.
   Documentation/process/security-bugs.rst chỉ cách làm việc đó.
8. Nêu rõ những gì chưa làm được. Nếu không thể biên dịch hoặc kiểm thử bản
   sửa, hoặc không tạo được chương trình tái hiện, hãy nói rõ ràng: hiện nay
   người duy trì tốn quá nhiều thời gian phân tích các báo cáo chưa được xác
   minh và các bản sửa chưa được kiểm thử.
9. Đọc Documentation/process/threat-model.rst để xác định lỗi là một lỗ hổng
   bảo mật hay một lỗi thông thường, và để người báo cáo tự xem xét kết quả
   (trợ lý tuyệt đối không được tự gửi bất cứ thứ gì). Lỗi thông thường được gửi
   như mô tả trong Documentation/translations/vi_VN/process/submitting-patches.rst, lỗ hổng bảo
   mật như mô tả trong Documentation/process/security-bugs.rst.
