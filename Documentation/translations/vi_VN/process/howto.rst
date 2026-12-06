.. SPDX-License-Identifier: GPL-2.0

.. _vi_VN_process_howto:

=====================================================
Tóm tắt: Hướng dẫn phát triển nhân Linux (HOWTO)
=====================================================

.. note::

   Đây là bản **tóm tắt** bằng tiếng Việt, không phải bản dịch đầy đủ của
   :ref:`vi_VN_process_howto`. Khi cần chi tiết hoặc có điểm chưa rõ, hãy đọc bản
   tiếng Anh, là bản chính thức duy nhất.

Tài liệu gốc hướng dẫn cách trở thành nhà phát triển nhân Linux và cách làm
việc với cộng đồng phát triển nhân. Nó cố ý không bàn về khía cạnh kỹ thuật
của lập trình nhân, mà chỉ chỉ hướng cho bạn.

Kiến thức nền
=============

Nhân được viết chủ yếu bằng C, một số phần phụ thuộc kiến trúc viết bằng hợp
ngữ. Bạn cần hiểu tốt C; chỉ cần hợp ngữ nếu làm việc mức thấp cho một kiến
trúc cụ thể. Nhân dùng GNU C và bộ công cụ GNU, tuân theo ISO C11 nhưng dùng
thêm nhiều phần mở rộng. Nhân là môi trường C độc lập (freestanding), không
dựa vào thư viện C chuẩn, nên phép chia long long tùy ý và số thực dấu phẩy
động không được phép dùng. Cộng đồng đa dạng và có chuẩn mực cao về mã, phong
cách và quy trình; hãy tìm hiểu các chuẩn mực này trước, đừng mong người khác
thích nghi theo cách làm của bạn hay công ty bạn.

Vấn đề pháp lý
==============

Mã nguồn nhân phát hành theo GPL (xem tệp COPYING). Quy tắc cấp phép và cách
dùng mã định danh SPDX nằm trong ``Documentation/process/license-rules.rst``.
Nếu có thắc mắc về giấy phép, hãy hỏi luật sư, đừng hỏi trên danh sách thư của
nhân vì những người ở đó không phải luật sư.

Tài liệu cần đọc
================

Tài liệu gốc liệt kê các tài liệu bắt buộc đọc trong cây mã nguồn:

* ``Documentation/admin-guide/README.rst``: bối cảnh ngắn về nhân và cách cấu
  hình, biên dịch nhân. Người mới nên bắt đầu từ đây.
* ``Documentation/process/changes.rst``: phiên bản tối thiểu của các gói phần
  mềm cần để biên dịch và chạy nhân.
* ``Documentation/translations/vi_VN/process/coding-style.rst``: phong cách lập trình của nhân.
  Mọi mã mới phải tuân theo.
* ``Documentation/translations/vi_VN/process/submitting-patches.rst``: cách tạo và gửi bản vá.
* ``Documentation/process/stable-api-nonsense.rst``: lý do nhân cố ý không có
  API ổn định bên trong.
* ``Documentation/process/security-bugs.rst``: cách báo lỗi bảo mật.
* ``Documentation/process/management-style.rst``: cách những người duy trì nhân
  làm việc.
* ``Documentation/process/stable-kernel-rules.rst``: quy tắc về các bản phát
  hành stable.
* ``Documentation/process/kernel-docs.rst``: danh sách tài liệu bên ngoài.
* ``Documentation/process/applying-patches.rst``: bản vá là gì và cách áp dụng.

Tài liệu có thể dựng thành PDF hoặc HTML bằng ``make pdfdocs`` và
``make htmldocs`` từ thư mục gốc của mã nguồn nhân.

Trở thành nhà phát triển nhân
=============================

Nếu chưa biết gì về phát triển nhân, hãy xem dự án Linux KernelNewbies
(https://kernelnewbies.org), có danh sách thư và kênh IRC. Nếu chưa biết bắt
đầu từ đâu, dự án Kernel Janitors (https://kernelnewbies.org/KernelJanitors)
liệt kê các việc dọn dẹp khá đơn giản để làm quen với việc đưa bản vá vào nhân.
Trước khi sửa mã, hãy hiểu mã đó hoạt động ra sao; có thể dùng
https://elixir.bootlin.com/ để duyệt mã nguồn.

Quy trình phát triển
====================

Có vài nhánh nhân chính và nhiều nhánh riêng cho từng phân hệ:

* **Cây mainline** do Linus Torvalds duy trì. Ngay sau khi một bản nhân được
  phát hành là cửa sổ hai tuần để người duy trì gửi các thay đổi lớn. Sau đó
  ra bản -rc1 và trọng tâm chuyển sang làm bản nhân thật ổn định, chủ yếu chỉ
  sửa hồi quy (regression). Cứ khoảng mỗi tuần lại có một bản -rc mới, cả chu
  kỳ kéo dài chừng 6 tuần. Không ai biết trước khi nào bản nhân được phát
  hành, vì nó phát hành theo tình trạng lỗi chứ không theo lịch định sẵn.
* **Các cây stable** (phiên bản gồm 3 phần) chứa các bản sửa nhỏ và quan trọng
  cho lỗi bảo mật hoặc hồi quy nghiêm trọng. Chúng do nhóm stable duy trì,
  thường phát hành mỗi hai tuần. Quy tắc nằm trong
  ``Documentation/process/stable-kernel-rules.rst``.
* **Các cây riêng của phân hệ**: người duy trì các phân hệ công bố trạng thái
  phát triển của mình trong các kho mã. Địa chỉ nằm trong tệp MAINTAINERS. Bản
  vá được xét duyệt chủ yếu qua danh sách thư, nhiều phân hệ theo dõi bằng công
  cụ patchwork (https://patchwork.kernel.org/).
* **linux-next** là cây kiểm thử tích hợp, nơi hầu hết các cây phân hệ được kéo
  vào gần như hằng ngày trước khi vào mainline.

Báo lỗi và xử lý báo cáo lỗi
============================

Cách báo lỗi nhân được mô tả trong
``Documentation/admin-guide/reporting-issues.rst``. Sửa các lỗi do người khác
báo là một cách rất tốt để rèn kỹ năng và được cộng đồng ghi nhận: hãy chọn một
phân hệ bạn quan tâm, xem trong MAINTAINERS lỗi của phân hệ đó được báo ở đâu,
tìm các báo cáo gần đây và giúp nếu có thể. Có thể xem thêm
https://bugzilla.kernel.org.

Danh sách thư
=============

Hầu hết nhà phát triển nhân cốt lõi tham gia Linux Kernel Mailing List (xem
https://subspace.kernel.org/subscribing.html; kho lưu trữ tại
https://lore.kernel.org/linux-kernel/). Hãy tìm trong kho lưu trữ trước khi
đăng một chủ đề. Mỗi phân hệ thường có danh sách thư riêng, xem MAINTAINERS.

Một số thói quen tốt khi dùng danh sách thư: đừng bỏ ai khỏi danh sách CC mà
không có lý do chính đáng; giữ nguyên ngữ cảnh và dòng ghi tên người được trích
dẫn, và trả lời xen kẽ giữa các đoạn trích thay vì viết ở đầu thư; bản vá phải
ở dạng văn bản thuần, không đính kèm hay nén; dùng chương trình thư không làm
hỏng khoảng trắng và ký tự tab (thử gửi cho chính mình rồi áp dụng bản vá).
Trên hết, hãy tôn trọng những người đăng ký khác.

Làm việc với cộng đồng
======================

Mục tiêu của cộng đồng là có được bản nhân tốt nhất có thể; bản vá của bạn
được xét duyệt chỉ dựa trên giá trị kỹ thuật. Hãy chờ đợi lời phê bình, bình
luận, yêu cầu thay đổi, yêu cầu biện minh, hoặc sự im lặng (nếu im lặng, chờ vài
ngày rồi gửi lại). Đừng mong bản vá được chấp nhận không cần hỏi, đừng phòng
thủ, đừng lờ bình luận, và đừng gửi lại mà không sửa gì. Nhận một danh sách cả
chục điều cần sửa cho bản vá đầu tiên là bình thường, không nhằm vào cá nhân bạn.

Khác biệt giữa cộng đồng nhân và cấu trúc doanh nghiệp
======================================================

Nên nói: giải quyết được nhiều vấn đề, xóa được nhiều dòng mã, đã thử trên
nhiều kiến trúc, gửi thành loạt bản vá nhỏ, cải thiện hiệu năng. Nên tránh
nói: "bên AIX/Solaris làm vậy nên là tốt", "tôi làm 20 năm rồi", "công ty tôi
cần cái này để kiếm tiền", "đây là tài liệu thiết kế 1000 trang", "bản vá 5000
dòng", hay "tôi có hạn chót nên cần áp dụng ngay". Giao tiếp qua thư điện tử và
IRC mang tính vô danh nên không có phân biệt đối xử về giới hay chủng tộc. Rào
cản ngôn ngữ có thể gây khó, nên hãy đọc lại thư để chắc chắn tiếng Anh dễ hiểu
trước khi gửi.

Chia nhỏ, biện minh và ghi tài liệu cho thay đổi
================================================

* **Chia nhỏ thay đổi.** Cộng đồng không hoan nghênh khối mã lớn đổ vào một
  lúc. Hãy đưa ra đề xuất sớm, chia thành các phần nhỏ độc lập; bản vá nhỏ dễ
  xét duyệt, dễ gỡ lỗi và dễ được áp dụng hơn. Nhưng đừng gửi 50 thư cùng lúc,
  và không chấp nhận gửi bản vá dở dang với ý định "sửa sau". Hãy viết lại, đơn
  giản hóa hoặc sắp xếp lại bản vá trước khi gửi: người xét duyệt muốn thấy lời
  giải gọn gàng, không phải quá trình thử sai của bạn.
* **Biện minh thay đổi.** Tính năng mới phải được chứng minh là cần thiết và
  hữu ích.
* **Ghi tài liệu cho thay đổi.** Phần mô tả trong thư sẽ trở thành ChangeLog
  của bản vá và được lưu mãi mãi. Nó nên nêu: vì sao cần thay đổi, cách thiết
  kế tổng thể, chi tiết triển khai và kết quả kiểm thử.

Người duy trì tài liệu gốc: Greg Kroah-Hartman.
