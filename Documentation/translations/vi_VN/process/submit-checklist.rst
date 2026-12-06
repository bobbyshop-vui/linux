.. SPDX-License-Identifier: GPL-2.0

.. _vi_VN_submitchecklist:

========================================================
Danh sách kiểm tra khi gửi bản vá (patch) cho nhân Linux
========================================================

Dưới đây là một số việc cơ bản mà nhà phát triển nên làm nếu muốn bản vá nhân
của mình được chấp nhận nhanh hơn.

Tất cả những việc này nằm ngoài và bổ sung cho tài liệu được cung cấp trong
:ref:`Documentation/translations/vi_VN/process/submitting-patches.rst <vi_VN_submittingpatches>` và ở
những nơi khác về việc gửi bản vá nhân Linux.

Xem lại mã của bạn
==================

1) Nếu bạn dùng một tiện ích nào đó thì hãy ``#include`` tệp định nghĩa/khai
   báo tiện ích đó. Đừng dựa vào việc các tệp header khác kéo theo những tệp
   mà bạn dùng.

2) Kiểm tra bản vá của bạn về phong cách chung như mô tả chi tiết trong
   :ref:`Documentation/translations/vi_VN/process/coding-style.rst <vi_VN_codingstyle>`.

3) Mọi rào cản bộ nhớ (memory barrier) {ví dụ ``barrier()``, ``rmb()``,
   ``wmb()``} đều cần một chú thích trong mã nguồn giải thích logic của chúng
   và lý do dùng chúng.

Xem lại các thay đổi Kconfig
============================

1) Mọi tùy chọn ``CONFIG`` mới hoặc được sửa đổi không làm rối menu cấu hình
   và mặc định là tắt, trừ khi chúng đáp ứng tiêu chí ngoại lệ được ghi trong
   ``Documentation/kbuild/kconfig-language.rst``, mục Menu attributes: default
   value.

2) Mọi tùy chọn ``Kconfig`` mới đều có văn bản trợ giúp (help).

3) Đã được xem xét cẩn thận đối với các tổ hợp ``Kconfig`` liên quan. Rất khó
   làm đúng việc này chỉ bằng kiểm thử---ở đây suy nghĩ kỹ sẽ mang lại hiệu
   quả.

Cung cấp tài liệu
=================

1) Dùng :ref:`kernel-doc <kernel_doc>` để ghi tài liệu cho các API toàn cục
   của nhân. (Không bắt buộc với hàm static, nhưng dùng cũng không sao.)

2) Mọi mục ``/proc`` mới đều được ghi tài liệu trong ``Documentation/``

3) Mọi tham số khởi động nhân mới đều được ghi tài liệu trong
   ``Documentation/admin-guide/kernel-parameters.rst``.

4) Mọi tham số module mới đều được ghi tài liệu bằng ``MODULE_PARM_DESC()``

5) Mọi giao diện không gian người dùng mới đều được ghi tài liệu trong
   ``Documentation/ABI/``. Xem Documentation/admin-guide/abi.rst (hoặc
   ``Documentation/ABI/README``) để biết thêm thông tin. Các bản vá thay đổi
   giao diện không gian người dùng nên được gửi CC tới
   linux-api@vger.kernel.org.

6) Nếu bản vá thêm bất kỳ ioctl nào, thì cũng hãy cập nhật
   ``Documentation/userspace-api/ioctl/ioctl-number.rst``.

Kiểm tra mã của bạn bằng công cụ
================================

1) Kiểm tra các vi phạm nhỏ bằng công cụ kiểm tra phong cách bản vá trước khi
   gửi (``scripts/checkpatch.pl``). Bạn phải có khả năng biện minh cho mọi vi
   phạm còn lại trong bản vá của mình.

2) Kiểm tra sạch với sparse.

3) Dùng ``make checkstack`` và sửa mọi vấn đề mà nó tìm thấy. Lưu ý rằng
   ``checkstack`` không chỉ ra vấn đề một cách tường minh, nhưng bất kỳ hàm
   nào dùng quá 512 byte trên ngăn xếp (stack) đều là ứng viên cần thay đổi.

Biên dịch mã của bạn
====================

1) Biên dịch sạch:

  a) với các tùy chọn ``CONFIG`` liên quan hoặc được sửa đổi ở ``=y``, ``=m``
     và ``=n``. Không có cảnh báo/lỗi của ``gcc``, không có cảnh báo/lỗi của
     trình liên kết (linker).

  b) Qua được ``allnoconfig``, ``allmodconfig``

  c) Biên dịch thành công khi dùng ``O=builddir``

  d) Mọi thay đổi trong Documentation/ đều biên dịch thành công mà không có
     cảnh báo/lỗi mới. Dùng ``make htmldocs`` hoặc ``make pdfdocs`` để kiểm
     tra bản dựng và sửa mọi vấn đề.

2) Biên dịch được trên nhiều kiến trúc CPU bằng công cụ biên dịch chéo cục bộ
   hoặc một hệ thống build farm nào đó. Lưu ý rằng kiểm thử trên các kiến trúc
   có kích thước từ khác nhau (32 và 64 bit) và thứ tự byte khác nhau (big và
   little endian) có hiệu quả trong việc phát hiện nhiều vấn đề về tính khả
   chuyển do những giả định sai về miền giá trị biểu diễn được, căn chỉnh dữ
   liệu hoặc thứ tự byte, cùng những vấn đề khác.

3) Mã mới thêm đã được biên dịch với ``gcc -W`` (dùng ``make KCFLAGS=-W``).
   Việc này sẽ sinh nhiều nhiễu, nhưng hữu ích để tìm các lỗi như "warning:
   comparison between signed and unsigned".

4) Nếu mã nguồn bạn sửa phụ thuộc vào hoặc dùng bất kỳ API hay tính năng nào
   của nhân liên quan đến các ký hiệu ``Kconfig`` sau, thì hãy kiểm thử nhiều
   bản dựng với các ký hiệu ``Kconfig`` liên quan bị tắt và/hoặc ở ``=m``
   (nếu tùy chọn đó có) [không phải tất cả cùng lúc, chỉ cần nhiều tổ hợp
   khác nhau/ngẫu nhiên của chúng]:

   ``CONFIG_SMP``, ``CONFIG_SYSFS``, ``CONFIG_PROC_FS``, ``CONFIG_INPUT``,
   ``CONFIG_PCI``, ``CONFIG_BLOCK``, ``CONFIG_PM``, ``CONFIG_MAGIC_SYSRQ``,
   ``CONFIG_NET``, ``CONFIG_INET=n`` (nhưng cái sau với ``CONFIG_NET=y``).

Kiểm thử mã của bạn
===================

1) Đã được kiểm thử với ``CONFIG_PREEMPT``, ``CONFIG_DEBUG_PREEMPT``,
   ``CONFIG_SLUB_DEBUG``, ``CONFIG_DEBUG_PAGEALLOC``, ``CONFIG_DEBUG_MUTEXES``,
   ``CONFIG_DEBUG_SPINLOCK``, ``CONFIG_DEBUG_ATOMIC_SLEEP``,
   ``CONFIG_PROVE_RCU`` và ``CONFIG_DEBUG_OBJECTS_RCU_HEAD`` được bật đồng
   thời.

2) Đã được kiểm thử bản dựng và khi chạy, cả có và không có ``CONFIG_SMP`` và
   ``CONFIG_PREEMPT.``

3) Mọi đường đi của mã đã được thực thi với tất cả tính năng lockdep được bật.

4) Đã được kiểm tra bằng cách chèn lỗi ít nhất cho cấp phát slab và cấp phát
   trang. Xem ``Documentation/fault-injection/``. Nếu mã mới có quy mô đáng
   kể, việc bổ sung cơ chế chèn lỗi riêng cho phân hệ có thể là phù hợp.

5) Đã được kiểm thử với thẻ (tag) mới nhất của linux-next để bảo đảm nó vẫn
   hoạt động với tất cả các bản vá khác đang xếp hàng và những thay đổi khác
   nhau trong VM, VFS và các phân hệ khác.
