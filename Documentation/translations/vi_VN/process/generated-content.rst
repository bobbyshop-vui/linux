.. SPDX-License-Identifier: GPL-2.0

.. _vi_VN_generated_content:

==============================================================
Hướng dẫn của nhân về nội dung do công cụ sinh ra
==============================================================

Mục đích
========

Những người đóng góp cho nhân đã dùng công cụ để sinh ra các đóng góp từ lâu.
Những công cụ này có thể làm tăng khối lượng đóng góp. Đồng thời, băng thông
của người xét duyệt và người duy trì là nguồn lực khan hiếm. Hiểu được phần
nào của một đóng góp đến từ con người và phần nào từ công cụ sẽ giúp bảo toàn
các nguồn lực đó và giữ cho việc phát triển nhân lành mạnh.

Mục tiêu ở đây là làm rõ kỳ vọng của cộng đồng đối với các công cụ. Điều này
giúp mọi người làm việc hiệu quả hơn, đồng thời duy trì mức độ tin cậy cao giữa
người gửi và người xét duyệt.

Ngoài phạm vi
=============

Các hướng dẫn này không áp dụng cho những công cụ chỉ chỉnh sửa nhỏ nội dung
có sẵn, cũng không áp dụng cho công cụ hỗ trợ những việc vặt. Một số ví dụ:

 - Sửa chính tả và ngữ pháp, như diễn đạt lại sang thể mệnh lệnh
 - Công cụ hỗ trợ gõ như tự hoàn thành định danh, đoạn mã mẫu thông dụng hoặc
   hoàn thành mẫu đơn giản
 - Các phép biến đổi thuần cơ học như đổi tên biến
 - Định dạng lại, như chạy Lindent, ``clang-format`` hoặc ``rust-fmt``

Ngay cả khi việc bạn dùng công cụ nằm ngoài phạm vi, bạn vẫn nên luôn cân nhắc
xem việc người xét duyệt biết về công cụ bạn đã dùng có giúp ích cho việc xét
duyệt đóng góp của bạn hay không.

Trong phạm vi
=============

Các hướng dẫn này áp dụng khi một lượng nội dung đáng kể trong đóng góp cho
nhân không do một người trong chuỗi Signed-off-by viết ra, mà do công cụ tạo
ra.

Việc phát hiện một vấn đề và kiểm thử bản sửa cho vấn đề đó cũng là một phần
của quá trình phát triển; nếu một công cụ được dùng để tìm vấn đề mà một thay
đổi giải quyết, điều đó nên được ghi trong changelog. Việc này không chỉ ghi
nhận công lao đúng chỗ mà còn giúp các nhà phát triển khác biết đến những công
cụ này.

Một số ví dụ:
 - Bất kỳ bản sửa nào do công cụ đề xuất, như ``checkpatch.pl --fix``
 - Các script Coccinelle
 - Một chatbot sinh ra một hàm mới trong bản vá của bạn để sắp xếp các phần tử
   danh sách.
 - Một tệp .c trong bản vá ban đầu do một trợ lý lập trình sinh ra nhưng được
   chỉnh sửa lại bằng tay.
 - Changelog được sinh ra bằng cách đưa bản vá cho một công cụ AI sinh nội dung
   và yêu cầu nó viết changelog.
 - Changelog được dịch từ một ngôn ngữ khác.

Nếu còn nghi ngờ, hãy chọn sự minh bạch và coi như các hướng dẫn này áp dụng
cho đóng góp của bạn.

Hướng dẫn
=========

Trước hết, hãy đọc Developer's Certificate of Origin:
Documentation/translations/vi_VN/process/submitting-patches.rst. Các quy tắc của nó đơn giản và đã
có hiệu lực từ lâu. Chúng đã bao quát nhiều đóng góp do công cụ sinh ra. Hãy
bảo đảm rằng bạn hiểu toàn bộ phần mình gửi và sẵn sàng trả lời các bình luận
xét duyệt.

Thứ hai, khi đóng góp, hãy minh bạch về nguồn gốc của nội dung trong thư giới
thiệu (cover letter) và changelog. Bạn có thể minh bạch hơn bằng cách bổ sung
những thông tin như sau:

 - Đã dùng những công cụ nào?
 - Đầu vào của các công cụ bạn đã dùng, như script nguồn Coccinelle.
 - Nếu mã phần lớn được sinh ra từ một hoặc một nhóm ngắn các prompt, hãy kèm
   các prompt đó. Với những phiên dài hơn, hãy kèm bản tóm tắt các prompt và
   bản chất của sự hỗ trợ nhận được.
 - Những phần nào của nội dung bị công cụ đó tác động?
 - Phần gửi được kiểm thử thế nào và đã dùng công cụ nào để kiểm thử bản sửa?

Như với mọi đóng góp, từng người duy trì có toàn quyền quyết định cách xử lý
đóng góp đó. Ví dụ, họ có thể:

 - Đối xử với nó như mọi đóng góp khác.
 - Từ chối thẳng.
 - Đối xử đặc biệt với đóng góp, ví dụ yêu cầu kiểm thử thêm, xét duyệt kỹ
   hơn, hoặc xét duyệt với mức ưu tiên thấp hơn nội dung do con người tạo ra.
 - Yêu cầu một số bước đặc biệt khác, như đề nghị người đóng góp giải thích
   thêm về cách công cụ hoặc mô hình được huấn luyện.
 - Yêu cầu người gửi giải thích chi tiết hơn về đóng góp để người duy trì yên
   tâm rằng người gửi hiểu đầy đủ mã hoạt động ra sao.
 - Gợi ý một prompt tốt hơn thay vì gợi ý những thay đổi mã cụ thể.

Nếu công cụ cho phép bạn tạo đóng góp một cách tự động, hãy chờ đợi sự xem xét
kỹ hơn tương ứng với mức độ nó được sinh ra.

Như với đầu ra của mọi công cụ, kết quả có thể sai hoặc không phù hợp. Bạn
được kỳ vọng phải hiểu và bảo vệ được mọi thứ bạn gửi. Nếu bạn không làm được,
đừng gửi những thay đổi đó.

Nếu vẫn làm vậy, người duy trì có quyền từ chối loạt bản vá của bạn mà không
cần xét duyệt chi tiết.

Tham khảo
=========

Để biết hướng dẫn cụ thể về các trợ lý lập trình AI, xem:

* Documentation/translations/vi_VN/process/coding-assistants.rst
