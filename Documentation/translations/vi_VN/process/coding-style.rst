.. SPDX-License-Identifier: GPL-2.0

.. _vi_VN_codingstyle:

===============================================
Tóm tắt: Phong cách lập trình của nhân Linux
===============================================

.. note::

   Đây là bản **tóm tắt** bằng tiếng Việt, không phải bản dịch đầy đủ của
   :ref:`codingstyle`. Bản gốc có nhiều ví dụ mã và phần giải thích; khi cần
   chi tiết hãy đọc bản tiếng Anh, là bản chính thức duy nhất. Công cụ
   ``scripts/checkpatch.pl`` giúp phát hiện phần lớn vi phạm.

Tài liệu gốc mô tả phong cách lập trình ưa dùng của nhân. Phong cách mang tính
cá nhân, tác giả không ép buộc ai, nhưng đó là điều áp dụng cho mọi mã mà ông
phải duy trì, nên hãy ít nhất cân nhắc các điểm dưới đây.

1) Thụt lề
==========

Dùng ký tự tab, rộng 8 ký tự. Không dùng khoảng trắng để thụt lề. Thụt lề rộng
giúp nhìn rõ khối mã bắt đầu và kết thúc ở đâu; nếu thấy mã bị thụt quá sâu
(quá 3 cấp) thì đó là dấu hiệu nên viết lại hàm. Trong ``switch``, đặt nhãn
``case`` thẳng hàng với ``switch`` thay vì thụt vào. Không đặt nhiều câu lệnh
hoặc nhiều phép gán trên một dòng, và không để khoảng trắng thừa ở cuối dòng.

2) Ngắt dòng dài và chuỗi dài
=============================

Giới hạn ưa dùng cho độ dài một dòng là 80 cột. Câu lệnh dài hơn nên được ngắt
thành các đoạn hợp lý, trừ khi vượt 80 cột giúp dễ đọc hơn đáng kể và không
che giấu thông tin. Phần ngắt ra phải ngắn hơn và thụt vào đáng kể. Không ngắt
các chuỗi mà người dùng nhìn thấy (như thông điệp ``printk``) vì làm vậy gây
khó khăn khi tìm kiếm chuỗi bằng grep.

3) Đặt dấu ngoặc nhọn và khoảng trắng
=====================================

Dấu ``{`` mở khối đặt cuối dòng của câu lệnh (kiểu K&R), dấu ``}`` đóng đứng
một mình trên dòng, trừ khi theo sau là phần tiếp của cùng câu lệnh (ví dụ
``else`` hay ``while`` của ``do``). Riêng định nghĩa hàm thì dấu ``{`` mở nằm
trên dòng riêng. Không dùng dấu ngoặc nhọn cho một câu lệnh đơn, nhưng nếu một
nhánh của ``if`` cần ngoặc thì dùng cho cả hai nhánh.

Về khoảng trắng: đặt một khoảng trắng sau các từ khóa ``if``, ``switch``,
``case``, ``for``, ``do``, ``while`` (nhưng không sau ``sizeof``, ``typeof``,
``alignof``, ``__attribute__``); không có khoảng trắng bên trong ngoặc đơn; khi
khai báo con trỏ, dấu ``*`` dính vào tên biến hoặc hàm chứ không dính vào kiểu;
đặt một khoảng trắng quanh hầu hết toán tử hai ngôi và tam ngôi, nhưng không
đặt sau toán tử một ngôi hay quanh ``.`` và ``->``.

4) Đặt tên
==========

Tên phải ngắn gọn và rõ nghĩa. Dùng chữ thường với dấu gạch dưới để phân tách
từ; không dùng kiểu CamelCase hay ký pháp Hungary (mã hóa kiểu vào tên). Biến
cục bộ dùng tên ngắn (``i`` cho biến đếm vòng lặp, ``tmp``), biến toàn cục và
hàm toàn cục cần tên mô tả đầy đủ. Tránh dùng từ "master/slave" và
"blacklist/whitelist" trong tên mới.

5) Typedef
==========

Nói chung đừng dùng typedef cho struct và con trỏ, vì nó che giấu kiểu thật.
Typedef chỉ hợp lý trong một số trường hợp, như các đối tượng thật sự mờ
(opaque) mà người dùng không được truy cập trực tiếp, các kiểu số nguyên cần
tránh nhầm lẫn, hoặc kiểu theo chuẩn C99 như ``u8``/``u16``/``u32``/``u64``.

6) Hàm
======

Hàm nên ngắn, chỉ làm một việc và làm tốt. Một hàm nên vừa trên một hoặc hai
màn hình văn bản và số biến cục bộ không nên vượt 5-10. Hàm phức tạp mà ngắn
vẫn có thể chấp nhận; hàm đơn giản nhưng dài (ví dụ ``switch`` lớn) thì được.
Khi viết nguyên mẫu hàm, kèm tên tham số có nghĩa và không dùng từ khóa
``extern``.

7) Thoát hàm tập trung
======================

Dùng ``goto`` để thoát hàm tập trung khi hàm có nhiều đường thoát và phải dọn
dẹp chung. Đặt tên nhãn theo việc nó làm (như ``out_free_buffer:``), không đặt
kiểu ``err1``. Cách này giảm lặp mã dọn dẹp và tránh lỗi quên giải phóng tài
nguyên.

8) Chú thích
============

Chú thích là tốt nhưng chú thích quá mức là có hại. Chú thích nên giải thích
mã làm gì và vì sao, không phải làm như thế nào; tránh chú thích bên trong thân
hàm. Dùng kiểu ``/* ... */``, không dùng ``//``. Chú thích nhiều dòng theo kiểu
mỗi dòng bắt đầu bằng dấu ``*`` thẳng cột. Dữ liệu cũng cần chú thích, đặc biệt
là các trường của cấu trúc và biến toàn cục. Dùng kernel-doc cho hàm và kiểu
công khai.

9) Bạn đã làm rối nó
====================

Nếu mã của bạn không theo đúng phong cách, hãy dùng công cụ như ``indent`` hoặc
``clang-format`` (kèm tệp ``.clang-format`` của nhân), và cấu hình trình soạn
thảo cho phù hợp (ví dụ chương trình Emacs trong tài liệu gốc).

10) Tệp cấu hình Kconfig
========================

Với các tệp Kconfig trong cây mã nguồn, các dòng dưới ``config`` thụt bằng một
tab, còn đoạn trợ giúp (``help``) thụt thêm hai khoảng trắng. Ví dụ:

.. code-block:: none

	config AUDIT
		bool "Auditing support"
		depends on NET
		help
		  Bật hạ tầng kiểm toán có thể dùng cùng một phân hệ khác của nhân.

Tính năng nguy hiểm (ví dụ ghi vào một số hệ thống tệp) phải nêu rõ điều đó
ngay trong chuỗi mô tả, ví dụ "ADFS write support (DANGEROUS)". Xem thêm
``Documentation/kbuild/kconfig-language.rst``.

11) Cấu trúc dữ liệu
====================

Cấu trúc dữ liệu có thể nhìn thấy ngoài luồng đã tạo ra nó phải có bộ đếm tham
chiếu (reference counter). Khóa (lock) không thay thế cho bộ đếm tham chiếu.
Khi có nhiều người dùng, hãy dùng hai mức bộ đếm tham chiếu nếu cần.

12) Macro, Enum và RTL
======================

Tên của macro định nghĩa hằng và các nhãn trong enum viết hoa. Macro giống hàm
nên được thay bằng hàm ``inline`` khi có thể. Macro nhiều câu lệnh phải được
bọc trong ``do { ... } while (0)``; tham số macro nên đặt trong ngoặc đơn; tránh
macro có tác dụng phụ và macro phụ thuộc vào biến cục bộ ma thuật. Đặt tên biến
cục bộ trong macro cẩn thận để tránh va chạm tên.

13) In thông điệp của nhân
==========================

Thông điệp của nhân nên rõ ràng, ngắn gọn, đúng chính tả và đúng ngữ pháp. Ưu
tiên các hàm ``pr_xxx()`` và ``dev_xxx()``, hoặc ``netdev_xxx()`` cho thiết bị
mạng, thay vì ``printk`` trực tiếp. Khi gỡ lỗi, dùng ``pr_debug()`` hoặc
``dev_dbg()`` để người dùng bật/tắt được bằng dynamic debug. Không in thông
điệp gỡ lỗi vô điều kiện.

14) Cấp phát bộ nhớ
===================

Nhân cung cấp các bộ cấp phát đa dụng: kmalloc(), kzalloc(), kmalloc_objs(),
kzalloc_objs(), vmalloc() và vzalloc(). Cách ưu tiên khi truyền kích thước của
struct là ``p = kmalloc_obj(*p, ...);`` thay vì viết tên struct, vì cách viết
tên struct làm giảm khả năng đọc và dễ gây lỗi khi đổi kiểu con trỏ mà quên đổi
sizeof. Với mảng, dùng ``kmalloc_objs(*p, n, ...)``; với mảng được khởi tạo về 0,
dùng ``kzalloc_objs(*p, n, ...)``. Cả hai đều kiểm tra tràn khi tính n * sizeof(...)
và trả về NULL nếu tràn. Không cần ép kiểu giá trị ``void *`` trả về.

Các hàm cấp phát này đều in stack dump khi thất bại nếu không có __GFP_NOWARN,
nên không cần in thêm thông báo lỗi khi nhận NULL.

15) "Bệnh" inline
=================

Đừng lạm dụng ``inline``. Chỉ nên dùng cho hàm nhỏ, tối đa khoảng 3 dòng mã
(trừ trường hợp có hằng số đã biết lúc biên dịch giúp loại bỏ phần lớn mã).
Hàm ``static`` được dùng đúng một lần thì trình biên dịch tự quyết định inline.

16) Giá trị và tên trả về của hàm
=================================

Hàm có tên là một hành động hoặc câu lệnh mệnh lệnh nên trả về mã lỗi kiểu số
nguyên: 0 nếu thành công, ``-E...`` nếu thất bại. Hàm có tên là một vị từ
(predicate) như "is...", "has..." nên trả về boolean: 0 là sai, khác 0 là
đúng. Hàm trả về con trỏ dùng ``NULL``, ``ERR_PTR()`` và ``IS_ERR()`` theo quy
ước tài liệu gốc.

17) Dùng bool
=============

Có thể dùng kiểu ``bool`` cho giá trị đúng/sai. Tránh dùng ``bool`` trong cấu
trúc dữ liệu cần tiết kiệm bộ nhớ hoặc có yêu cầu bố cục chặt, và cần chú ý
nếu thao tác với ``bool`` trong mảng hay cấu trúc quan trọng về cache.

18) Đừng phát minh lại macro của nhân
=====================================

Hãy dùng các macro và hàm đã có trong ``include/linux/`` như ``ARRAY_SIZE()``,
``min()``, ``max()``, ``swap()``, ``container_of()`` thay vì tự viết lại.

19) Dòng chỉnh sửa của trình soạn thảo và những thứ thừa khác
==============================================================

Không đưa vào mã nguồn các dòng cấu hình riêng cho trình soạn thảo (modeline),
vì mỗi người có cấu hình riêng và việc đó làm rác mã.

20) Hợp ngữ nội tuyến (inline assembly)
=======================================

Hợp ngữ nội tuyến chỉ dùng khi cần thiết và nên gói trong hàm hoặc macro
riêng, theo từng kiến trúc, trong các tệp phụ thuộc kiến trúc. Gom nhiều dòng
hợp ngữ vào cùng một khối ``asm`` khi cần giữ nguyên thứ tự.

21) Biên dịch có điều kiện
==========================

Hạn chế ``#ifdef`` trong tệp ``.c``; ưu tiên đặt điều kiện trong tệp tiêu đề
(header) và dùng hàm rỗng trong trường hợp bị tắt, để mã dùng chúng không cần
``#ifdef``. Dùng ``IS_ENABLED()`` thay cho ``#ifdef CONFIG_...`` khi có thể
để trình biên dịch vẫn kiểm tra cú pháp của mã bị tắt. Ghi chú sau ``#endif``
để biết nó đóng điều kiện nào.

22) Không làm sập nhân
======================

* Tránh dùng ``panic()``. Hầu như không bao giờ nên dùng; trừ khi thật sự
  không còn cách tiếp tục an toàn.
* Dùng ``WARN()`` thay vì ``BUG()``. ``BUG()`` hầu như luôn là sai; hãy báo
  lỗi bằng ``WARN()`` rồi xử lý lỗi một cách êm thấm nếu có thể.
* Dùng ``WARN_ON_ONCE()`` thay vì ``WARN()`` hay ``WARN_ON()`` để tránh tràn
  nhật ký.
* Đừng dùng ``WARN`` tùy tiện: chỉ dùng cho tình huống thật sự bất ngờ và
  không nên xảy ra, không phải để báo lỗi người dùng gây ra.
* Đừng lo về những người dùng ``panic_on_warn``. Họ đã chủ động yêu cầu nhân
  sập khi có ``WARN*()``, nên không phải lý do để né ``WARN*()``.
* Dùng ``BUILD_BUG_ON()`` cho các khẳng định lúc biên dịch, vì nó không ảnh
  hưởng gì lúc chạy.

Phụ lục: Tài liệu tham khảo
===========================

Bản gốc liệt kê sách *The C Programming Language* (Kernighan và Ritchie),
*The Practice of Programming* (Kernighan và Pike), các sổ tay GNU và bài nói
Kernel CodingStyle của Greg Kroah-Hartman tại OLS 2002.
