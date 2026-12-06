.. SPDX-License-Identifier: GPL-2.0

.. _vi_VN_submittingpatches:

======================================================================
Tóm tắt: Gửi bản vá, hướng dẫn thiết yếu để đưa mã của bạn vào nhân
======================================================================

.. note::

   Đây là bản **tóm tắt** bằng tiếng Việt, không phải bản dịch đầy đủ của
   :ref:`submittingpatches`. Bản gốc có nhiều ví dụ và quy tắc chi tiết (nhất
   là về các thẻ và định dạng bản vá); khi cần hãy đọc bản tiếng Anh, là bản
   chính thức duy nhất.

Tài liệu gốc là tập hợp các gợi ý giúp tăng đáng kể khả năng thay đổi của bạn
được chấp nhận. Nó giả định bạn dùng ``git`` để chuẩn bị bản vá. Xem thêm
``Documentation/process/development-process.rst`` và
``Documentation/process/submit-checklist.rst``; riêng bản vá device tree bindings
xem ``Documentation/devicetree/bindings/submitting-patches.rst``.

Lấy cây mã nguồn hiện tại
=========================

Bắt đầu từ kho mainline
(``git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git``),
nhưng lưu ý rằng nhiều người duy trì phân hệ muốn thấy bản vá được chuẩn bị
trên cây của họ. Tìm mục **T:** của phân hệ trong tệp MAINTAINERS, hoặc hỏi
trực tiếp người duy trì.

Mô tả thay đổi của bạn
======================

Phần mô tả (changelog) cần: nêu vấn đề bạn đang giải quyết và thuyết phục người
xét duyệt rằng nó đáng sửa; mô tả tác động đến người dùng (nhiều bản nhân chạy
thực tế chỉ chọn lọc một số bản vá từ upstream, nên hãy ghi mọi thông tin giúp
định tuyến thay đổi của bạn); với vấn đề hiệu năng hãy đưa số liệu đo; mô tả
giải pháp, tốt nhất theo thể mệnh lệnh ("make xyzzy do frotz", chứ không phải
"This patch makes..."); và tham chiếu commit bằng 12 ký tự đầu của mã băm cùng
tiêu đề của nó. Mô tả được ngắt dòng ở 75 cột (trừ các thẻ). Không nên chỉ
dùng đường dẫn tới tài liệu bên ngoài mà không tóm tắt lại trong commit message.

Tách các thay đổi
=================

Mỗi thay đổi logic riêng tách thành một bản vá riêng, mỗi bản vá phải đúng và
biên dịch được độc lập, để dễ xét duyệt và dễ dùng ``git bisect``. Nhưng nếu
nhiều thay đổi cùng làm việc thì phải gộp lại thành một bản vá. Đừng trộn việc
sửa phong cách, chuyển mã, hay thay đổi chức năng vào cùng một bản vá.

Kiểm tra phong cách thay đổi
============================

Kiểm tra bằng ``scripts/checkpatch.pl``. Công cụ này không phải lúc nào cũng
đúng, hãy dùng phán đoán của bạn, nhưng bạn phải có khả năng biện minh cho mọi
vi phạm còn sót lại. Xem ``Documentation/process/coding-style.rst``.

Chọn người nhận bản vá
======================

Dùng ``scripts/get_maintainer.pl`` (truyền đường dẫn các bản vá làm đối số) để
tìm người duy trì và danh sách thư cần gửi tới. Luôn CC danh sách thư liên quan.
Nếu không chắc, gửi tới ``linux-kernel@vger.kernel.org``. Với bản vá có hàm ý bảo mật, trước hết đọc ``Documentation/process/security-bugs.rst`` để biết lỗi nào phải xử lý riêng tư. Phần lớn bản vá như vậy vẫn đăng công khai bình thường; chỉ chương trình tái hiện và mã khai thác là tuyệt đối không đăng công khai. Bản vá có tác
động tới giao diện không gian người dùng nên được CC tới
``linux-api@vger.kernel.org``.

Chỉ văn bản thuần: không MIME, không liên kết, không nén, không đính kèm
========================================================================

Bản vá phải nằm trong thân thư, ở dạng văn bản thuần, để người xét duyệt có thể
trích dẫn và bình luận từng dòng. Chương trình thư không được làm hỏng khoảng
trắng hay ngắt dòng. Có thể dùng ``git send-email`` để gửi. Chi tiết xem
``Documentation/process/email-clients.rst``.

Trả lời các bình luận xét duyệt
===============================

Hầu như chắc chắn bạn sẽ nhận được bình luận. Hãy phản hồi từng bình luận, sửa
mã nếu bình luận đúng, hoặc giải thích rõ ràng vì sao không sửa. Ghi chú trong
bản vá các thay đổi giữa các phiên bản. Đừng bực bội và đừng bỏ qua bình luận.
Người xét duyệt tốn công sức, hãy cảm ơn họ.

Dùng trả lời xen kẽ đã cắt gọn trong thảo luận qua thư
======================================================

Trích dẫn vừa đủ phần đang trả lời và viết câu trả lời ngay bên dưới phần trích
đó, thay vì viết lên đầu thư (top-posting); xóa các phần không còn liên quan.

Đừng nản lòng, cũng đừng nóng vội
=================================

Nếu bạn không nhận được phản hồi trong vài tuần (thường 2-3 tuần), hãy kiểm tra
lại bạn đã gửi đúng người và đúng danh sách chưa. Chờ ít nhất một tuần trước khi
gửi lại hoặc nhắc người xét duyệt (trừ trường hợp khẩn cấp), và có thể gửi lại
với từ "RESEND" trong dòng tiêu đề nếu bản vá không có thay đổi nào.

Ghi PATCH trong dòng tiêu đề
============================

Dòng tiêu đề thư nên có tiền tố ``[PATCH]`` (hoặc ``[PATCH v2]``, ``[PATCH
v2 3/5]``...) để người duy trì phân biệt bản vá với các thư thảo luận khác.
``git format-patch`` làm việc này giúp bạn. Dùng ``RFC`` để đánh dấu đây là yêu
cầu bình luận chứ chưa phải bản vá để áp dụng.

Ký tên cho công việc của bạn: Developer's Certificate of Origin
===============================================================

Để theo dõi nguồn gốc bản vá, nhân dùng thẻ ``Signed-off-by:``, thể hiện bạn
đã đọc và đồng ý với Developer's Certificate of Origin (DCO). Về cơ bản, DCO
xác nhận rằng bạn có quyền nộp đóng góp theo giấy phép của dự án: tự bạn viết
nó, hoặc nó dựa trên mã có giấy phép tương thích, hoặc nó do người khác cung
cấp cho bạn với chứng nhận đó; và bạn hiểu rằng đóng góp (kể cả tên và địa chỉ
thư của bạn) được lưu công khai. Dùng ``git commit -s`` để thêm thẻ. Chỉ con
người mới ký được DCO. Cần dùng tên thật (không dùng biệt danh hay tên ẩn
danh).

Khi nào dùng Acked-by:, Cc: và Co-developed-by:
===============================================

* ``Acked-by:`` thể hiện người được nêu tên (thường là người duy trì phần mã bị
  ảnh hưởng) đồng ý với bản vá, nhưng không phải là xét duyệt kỹ.
* ``Cc:`` là người nhận bản vá để họ biết và có cơ hội bình luận.
* ``Co-developed-by:`` ghi nhận người cùng viết bản vá, và phải đi kèm thẻ
  ``Signed-off-by:`` của chính người đó, ngay sau thẻ Co-developed-by.

Dùng Reported-by:, Tested-by:, Reviewed-by:, Suggested-by: và Fixes:
=====================================================================

* ``Reported-by:`` ghi nhận người đã báo lỗi mà bản vá sửa (cần được phép nếu
  báo lỗi riêng tư); nên kèm thẻ ``Closes:`` có liên kết tới báo cáo.
* ``Tested-by:`` ghi nhận người đã kiểm thử bản vá.
* ``Reviewed-by:`` thể hiện người xét duyệt đã tuyên bố theo Reviewer's
  statement of oversight (đã xem xét kỹ về mặt kỹ thuật).
* ``Suggested-by:`` ghi nhận người đề xuất ý tưởng.
* ``Fixes:`` chỉ ra commit mà bản vá này sửa lỗi, theo định dạng 12 ký tự
  đầu mã băm kèm tiêu đề trong ngoặc kép; nó giúp đưa bản sửa vào các nhánh
  stable.

Khi gắn thẻ cho một người, cần được sự cho phép rõ ràng của họ, trừ Cc:, Reported-by: và Suggested-by:. Với ba thẻ này, được ngầm cho phép nếu người đó từng đóng góp cho nhân bằng đúng tên và địa chỉ thư (theo lore hoặc lịch sử commit); riêng Reported-by: và Suggested-by: thì báo cáo hoặc đề xuất phải được đưa ra công khai. Bugzilla.kernel.org là nơi công khai nhưng địa chỉ thư ở đó là riêng tư, không đưa vào thẻ trừ khi người đó đã dùng địa chỉ ấy trong các đóng góp trước.

Định dạng bản vá chuẩn
======================

Một bản vá chuẩn gồm: dòng ``From:`` (tác giả), dòng ``Subject:`` có dạng
``[PATCH] phân hệ: tóm tắt ngắn gọn``, phần thân mô tả đã ngắt ở 75 cột, các thẻ
(``Signed-off-by:``, ``Fixes:``...), một dòng ``---`` rồi đến ghi chú (không
đưa vào commit, ví dụ thay đổi giữa các phiên bản) và nội dung diff theo định
dạng unified (``diff -up`` hoặc ``git diff``), tính từ thư mục gốc của mã nguồn
nhân. Với loạt nhiều bản vá, gửi thêm một thư giới thiệu (cover letter) đánh số
0/N.

In-Reply-To tường minh
======================

Khi gửi loạt bản vá hoặc phiên bản mới, có thể thêm tiêu đề In-Reply-To: tường minh
(ví dụ khi dùng git send-email) để liên kết bản vá với thảo luận trước đó, chẳng hạn
liên kết bản sửa lỗi với báo cáo lỗi. Tuy nhiên, với loạt nhiều bản vá nên tránh dùng
In-Reply-To: để nối tới các phiên bản cũ của loạt đó, để tránh một rừng tham chiếu khó
quản lý trong trình đọc thư. Nếu cần liên kết tới phiên bản cũ, hãy dùng dịch vụ chuyển
hướng https://lore.kernel.org/ trong nội dung thư giới thiệu.

Cung cấp thông tin cây cơ sở
============================

Khi gửi loạt bản vá, hãy cho biết chúng dựa trên cây cơ sở nào (ví dụ bằng
``git format-patch --base``), để người xét duyệt và công cụ kiểm thử tự động áp
dụng được chính xác.

Công cụ
=======

Có nhiều công cụ giúp tạo, kiểm tra và gửi bản vá (``git``, ``checkpatch.pl``,
``get_maintainer.pl``, ``b4``...). Một số người duy trì có thể có hướng dẫn riêng,
xem ``Documentation/process/maintainer-handbooks.rst``.

Tài liệu tham khảo
==================

Bản gốc dẫn tới các tài liệu bổ sung, ví dụ "The Perfect Patch" của Andrew
Morton, "Linux kernel patch submission format" của Jeff Garzik và các hướng
dẫn về cách ghi thông điệp commit. Xem bản tiếng Anh để biết danh sách đầy đủ.
