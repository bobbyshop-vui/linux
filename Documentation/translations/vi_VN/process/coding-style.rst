.. SPDX-License-Identifier: GPL-2.0

.. _vi_VN_codingstyle:

Phong cách lập trình của nhân Linux
===================================

.. note::

   Đây là bản dịch **một phần**: các mục quan trọng nhất của
   :ref:`vi_VN_codingstyle` được dịch đầy đủ (mục 1, 2, 3, 4, 6, 7, 8, 14, 16 và
   22). Các mục còn lại (5, 9, 10 đến 13, 15, 17 đến 21) hiện chỉ có bản tóm
   tắt ngắn trong tài liệu này; khi cần, hãy đọc bản tiếng Anh. Bản tiếng Anh
   là bản chính thức duy nhất.

Tài liệu này mô tả phong cách lập trình được ưa dùng của nhân Linux. Phong cách
mang tính cá nhân và tác giả không ép buộc ai, nhưng đây là những quy tắc áp
dụng cho mọi mã mà tác giả phải duy trì, và tác giả mong muốn chúng được dùng
rộng rãi. Hãy ít nhất cân nhắc các điểm nêu ở đây.

1) Thụt lề
----------

Tab rộng 8 ký tự, nên thụt lề cũng là 8 ký tự. Có những phong trào cố làm
thụt lề 4 hoặc thậm chí 2 ký tự, nhưng điều đó giống như định nghĩa số PI bằng 3.

Lý do: ý nghĩa của thụt lề là làm rõ một khối lệnh bắt đầu và kết thúc ở đâu.
Khi bạn đã nhìn màn hình suốt 20 giờ liền, thụt lề lớn sẽ giúp bạn thấy cấu
trúc dễ hơn nhiều.

Có người nói thụt lề 8 ký tự làm mã dạt quá sang phải, khó đọc trên màn hình
80 cột. Câu trả lời là: nếu bạn cần hơn 3 cấp thụt lề thì chương trình của bạn
đã có vấn đề và nên sửa lại. Thụt lề 8 ký tự giúp mã dễ đọc, đồng thời cảnh
báo bạn khi lồng hàm quá sâu. Hãy nghe theo cảnh báo đó.

Để giảm bớt thụt lề nhiều cấp trong ``switch``, hãy căn ``switch`` và các nhãn
``case`` cùng một cột, thay vì thụt hai lần các nhãn ``case``:

.. code-block:: c

    switch (suffix) {
    case 'G':
    case 'g':
            mem <<= 30;
            break;
    case 'M':
    case 'm':
            mem <<= 20;
            break;
    case 'K':
    case 'k':
            mem <<= 10;
            fallthrough;
    default:
            break;
    }

Không đặt nhiều câu lệnh trên một dòng trừ khi bạn có điều gì đó cần giấu:

.. code-block:: c

    if (condition) do_this;
      do_something_everytime;

Không dùng dấu phẩy để tránh dùng dấu ngoặc nhọn:

.. code-block:: c

    if (condition)
            do_this(), do_that();

Khi có nhiều câu lệnh thì luôn dùng dấu ngoặc nhọn:

.. code-block:: c

    if (condition) {
            do_this();
            do_that();
    }

Cũng đừng đặt nhiều phép gán trên một dòng. Phong cách của nhân rất đơn giản.
Tránh các biểu thức khó hiểu.

Ngoài phần chú thích, tài liệu và Kconfig, không bao giờ dùng khoảng trắng để
thụt lề. Ví dụ trên được cố ý viết sai để minh họa điều này.

Hãy dùng một trình soạn thảo tử tế và đừng để khoảng trắng thừa ở cuối dòng.

2) Ngắt dòng dài và chuỗi dài
-----------------------------

Giới hạn ưa dùng cho một dòng là 80 cột. Câu lệnh dài hơn 80 cột nên được ngắt
thành các đoạn hợp lý, trừ khi vượt quá 80 cột giúp dễ đọc hơn đáng kể và
không che giấu thông tin.

Phần con (các đoạn được ngắt ra) luôn ngắn hơn nhiều so với phần cha và được
đặt lùi sang phải đáng kể. Cách hay được dùng là căn các phần con thẳng hàng
với dấu ngoặc mở của hàm. Cùng quy tắc này áp dụng cho dòng khai báo hàm có
danh sách tham số dài.

Tuy nhiên, đừng bao giờ ngắt các chuỗi mà người dùng nhìn thấy, như thông báo
``printk``, vì làm vậy sẽ khiến bạn khó tìm kiếm chuỗi đó bằng ``grep``.

3) Đặt dấu ngoặc nhọn và khoảng trắng
-------------------------------------

Phong cách ngoặc nhọn ưu tiên đặt dấu ``{`` mở ở cuối dòng và dấu ``}`` đóng ở
đầu dòng, như sau:

.. code-block:: c

    if (x is true) {
            we do y
    }

Quy tắc này áp dụng cho mọi khối lệnh không phải hàm (``if``, ``switch``,
``for``, ``while``, ``do``).

Riêng hàm thì dấu ``{`` mở nằm ở đầu dòng tiếp theo:

.. code-block:: c

    int function(int x)
    {
            body of function
    }

Dấu ``}`` đóng chỉ nằm một mình trên dòng, **trừ khi** theo sau nó là phần
tiếp theo của cùng câu lệnh, như ``while`` của ``do`` hoặc ``else`` của ``if``:

.. code-block:: c

    do {
            body of do-loop
    } while (condition);

và

.. code-block:: c

    if (x == y) {
            ..
    } else if (x > y) {
            ...
    } else {
            ....
    }

Lý do: đây là kiểu K&R. Ngoài ra cách đặt ngoặc này còn giảm số dòng trống hoặc
gần trống, và trên màn hình chỉ có vài chục dòng thì dòng trống là tài nguyên
quý giá để dùng cho chú thích.

Đừng dùng dấu ngoặc nhọn khi một câu lệnh đơn là đủ:

.. code-block:: c

    if (condition)
            action();

Nếu chỉ một nhánh của câu lệnh điều kiện là một câu lệnh đơn thì phải dùng
ngoặc nhọn cho cả hai nhánh:

.. code-block:: c

    if (condition) {
            do_this();
            do_that();
    } else {
            otherwise();
    }

Cũng dùng dấu ngoặc nhọn khi vòng lặp chứa nhiều hơn một câu lệnh đơn giản.

**Về khoảng trắng (3.1):** dùng một khoảng trắng sau các từ khóa ``if``,
``switch``, ``case``, ``for``, ``do``, ``while``, nhưng không dùng với
``sizeof``, ``typeof``, ``alignof`` và ``__attribute__``, vì chúng giống hàm.
Không thêm khoảng trắng bên trong dấu ngoặc đơn. Với con trỏ, dấu ``*`` đặt sát
tên biến hoặc tên hàm, không đặt sát kiểu:

.. code-block:: c

    char *linux_banner;
    unsigned long long memparse(char *ptr, char **retptr);

Dùng một khoảng trắng hai bên hầu hết các toán tử hai ngôi và toán tử ba ngôi.
Không có khoảng trắng sau toán tử một ngôi, và không có khoảng trắng quanh
``.`` và ``->``.

Không để khoảng trắng thừa ở cuối dòng. Git sẽ cảnh báo về các bản vá có khoảng
trắng cuối dòng.

4) Đặt tên
----------

C là ngôn ngữ tối giản, và cách đặt tên cũng nên như vậy. Lập trình viên C không
dùng những cái tên kiểu ``ThisVariableIsATemporaryCounter``; họ đặt tên biến
đó là ``tmp``, vừa ngắn gọn vừa dễ hiểu.

Tuy nhiên, biến toàn cục cần có tên mô tả rõ ràng, và hàm toàn cục cũng vậy.
Đặt tên một hàm toàn cục là ``foo`` là một lỗi nghiêm trọng. Nếu một hàm đếm số
người dùng đang hoạt động, hãy gọi nó là ``count_active_users()`` hoặc tương
tự, **không** gọi là ``cntusr()``.

Mã hóa kiểu của hàm vào tên (kiểu "ký pháp Hungary") là ngớ ngẩn: trình biên
dịch đã biết kiểu và có thể kiểm tra, còn ký pháp đó chỉ làm người lập trình
bối rối.

Biến cục bộ nên ngắn gọn và đi thẳng vào vấn đề. Một biến đếm vòng lặp nên gọi
là ``i``. Gọi là ``loop_counter`` là vô ích nếu không có nguy cơ hiểu nhầm.
Tương tự, ``tmp`` có thể dùng cho bất kỳ biến tạm thời nào.

Nếu bạn sợ nhầm lẫn tên biến cục bộ, đó là dấu hiệu bạn có vấn đề khác: hội
chứng mất cân bằng "hormone tăng trưởng hàm". Xem chương 6 (Hàm).

Với tên ký hiệu và tài liệu mới, tránh dùng "master / slave" (hoặc "slave"
độc lập với "master") và "blacklist / whitelist". Thay thế khuyến nghị:

* Thay cho "master / slave": ``{primary,main} / {secondary,replica,subordinate}``,
  ``{initiator,requester} / {target,responder}``, ``{controller,host} / {device,worker,proxy}``,
  ``leader / follower``, ``director / performer``.
* Thay cho "blacklist / whitelist": ``denylist / allowlist`` hoặc
  ``blocklist / passlist``.

Ngoại lệ: khi cần giữ tương thích ABI/API của không gian người dùng, hoặc khi
cập nhật mã theo một đặc tả phần cứng hay giao thức đã dùng các thuật ngữ đó
(tính đến năm 2020).

6) Hàm
------

Hàm nên ngắn gọn và chỉ làm một việc, làm thật tốt. Một hàm nên vừa một hoặc hai
màn hình văn bản. Nếu hàm đơn giản nhưng dài (ví dụ một ``switch`` lớn xử lý
nhiều trường hợp nhỏ) thì có thể chấp nhận. Nhưng nếu hàm phức tạp, hãy tuân
thủ giới hạn chặt hơn và tách thành các hàm phụ có tên mô tả rõ ràng. Trình
biên dịch có thể tự động inline chúng nếu cần hiệu năng, thường làm tốt hơn bạn.

Số biến cục bộ không nên vượt quá khoảng 5 đến 10. Nếu vượt, hãy xem lại và
tách hàm. Bộ não con người thường chỉ theo dõi được khoảng 7 thứ cùng lúc.

Trong tệp nguồn, các hàm cách nhau bằng một dòng trống. Nếu hàm được xuất ra
ngoài (export), macro ``EXPORT_SYMBOL`` đặt ngay sau dấu ``}`` đóng hàm.

**6.1) Nguyên mẫu hàm:** khi khai báo nguyên mẫu, hãy kèm tên tham số có ý nghĩa
cùng kiểu. Không dùng từ khóa ``extern`` với khai báo hàm vì nó làm dòng dài
hơn và không thực sự cần thiết. Giữ thứ tự các thành phần của khai báo hàm
nhất quán theo tài liệu tiếng Anh.

7) Thoát hàm tập trung
----------------------

Dù một số người không thích, ``goto`` vẫn được trình biên dịch dùng rất nhiều
dưới dạng lệnh nhảy vô điều kiện. ``goto`` hữu ích khi hàm có nhiều điểm thoát
và cần dọn dẹp chung. Nếu không cần dọn dẹp thì cứ ``return`` trực tiếp.

Đặt tên nhãn theo việc nó làm hoặc lý do tồn tại, ví dụ ``out_free_buffer:``
nếu nhãn đó giải phóng ``buffer``. Tránh tên kiểu ``err1:``, ``err2:``, vì khi
thêm hoặc bớt đường thoát bạn sẽ phải đánh số lại, và khó kiểm chứng tính đúng.

Lý do dùng ``goto``:

* Lệnh nhảy vô điều kiện dễ hiểu và dễ theo dõi hơn.
* Giảm số lần lồng nhau.
* Tránh lỗi quên cập nhật một điểm thoát khi sửa mã.
* Giúp trình biên dịch khỏi phải tối ưu hóa mã thừa.

.. code-block:: c

    int fun(int a)
    {
            int result = 0;
            char *buffer;

            buffer = kmalloc(SIZE, GFP_KERNEL);
            if (!buffer)
                    return -ENOMEM;

            if (condition1) {
                    while (loop1) {
                            ...
                    }
                    result = 1;
                    goto out_free_buffer;
            }
            ...
    out_free_buffer:
            kfree(buffer);
            return result;
    }

Một loại lỗi thường gặp là "lỗi một nhãn" (one err bug):

.. code-block:: c

    err:
            kfree(foo->bar);
            kfree(foo);
            return ret;

Lỗi ở đây là trên một số đường thoát ``foo`` có thể là NULL. Cách sửa thường là
tách thành hai nhãn ``err_free_bar:`` và ``err_free_foo:``:

.. code-block:: c

    err_free_bar:
            kfree(foo->bar);
    err_free_foo:
            kfree(foo);
            return ret;

Lý tưởng là bạn nên mô phỏng lỗi để kiểm thử mọi đường thoát.

8) Chú thích
------------

Chú thích thì tốt, nhưng chú thích quá nhiều thì có hại. Đừng bao giờ giải thích
mã *làm như thế nào* bằng chú thích. Tốt hơn là viết mã sao cho cách hoạt động
đã rõ ràng; giải thích mã viết dở là phí thời gian.

Nói chung, chú thích nên nói mã *làm gì*, không phải *làm thế nào*. Hạn chế đặt
chú thích trong thân hàm. Nếu hàm phức tạp đến mức phải chú thích từng phần thì
có lẽ bạn nên quay lại chương 6. Chú thích ngắn để lưu ý điều gì đó đặc biệt
khéo léo hoặc xấu xí thì được, nhưng đừng lạm dụng. Thay vào đó, hãy đặt chú
thích ở đầu hàm, nói hàm làm gì và có thể nói thêm vì sao nó làm vậy.

Khi chú thích các hàm API của nhân, hãy dùng định dạng kernel-doc (xem
``Documentation/doc-guide/`` và ``tools/docs/kernel-doc``). Đừng viết kernel-doc
lặp lại điều hiển nhiên từ chữ ký hàm.

Kiểu chú thích nhiều dòng ưa dùng:

.. code-block:: c

    /*
     * This is the preferred style for multi-line
     * comments in the Linux kernel source code.
     * Please use it consistently.
     *
     * Description:  A column of asterisks on the left side,
     * with beginning and ending almost-blank lines.
     */

Dữ liệu cũng cần chú thích, dù là kiểu cơ bản hay kiểu dẫn xuất. Mỗi dòng chỉ
khai báo một dữ liệu (không dùng dấu phẩy để khai báo nhiều biến), để bạn có
chỗ viết chú thích ngắn cho từng mục.

14) Cấp phát bộ nhớ
-------------------

Nhân cung cấp các bộ cấp phát đa dụng: ``kmalloc()``, ``kzalloc()``,
``kmalloc_objs()``, ``kzalloc_objs()``, ``vmalloc()`` và ``vzalloc()``. Xem tài
liệu API để biết thêm (``Documentation/core-api/memory-allocation.rst``).

Cách ưu tiên khi truyền kích thước của một struct:

.. code-block:: c

    p = kmalloc_obj(*p, ...);

Viết tên struct ra đầy đủ làm giảm khả năng đọc, và tạo cơ hội gây lỗi khi đổi
kiểu con trỏ mà quên đổi ``sizeof`` tương ứng.

Ép kiểu giá trị trả về ``void *`` là thừa. Việc chuyển từ ``void *`` sang kiểu
con trỏ khác được ngôn ngữ C bảo đảm.

Cách ưu tiên khi cấp phát một mảng:

.. code-block:: c

    p = kmalloc_objs(*p, n, ...);

Cách ưu tiên khi cấp phát một mảng đã được khởi tạo về 0:

.. code-block:: c

    p = kzalloc_objs(*p, n, ...);

Cả hai dạng đều kiểm tra tràn số khi tính ``n * sizeof(...)`` và trả về NULL
nếu xảy ra tràn.

Các hàm cấp phát đa dụng này đều in stack dump khi thất bại (nếu không có
``__GFP_NOWARN``), nên không cần in thêm thông báo lỗi khi nhận được NULL.

16) Giá trị và tên trả về của hàm
---------------------------------

Hàm có thể trả về nhiều loại giá trị. Một trong những loại phổ biến nhất là giá
trị cho biết hàm thành công hay thất bại. Giá trị đó có thể là số nguyên mã lỗi
(âm là thất bại, 0 là thành công) hoặc một boolean "thành công" (0 là thất bại,
khác 0 là thành công).

Nhầm lẫn giữa hai cách biểu diễn này là nguồn gốc của nhiều lỗi khó tìm. Vì
ngôn ngữ C không phân biệt mạnh giữa số nguyên và boolean, hãy luôn tuân theo
quy ước sau:

    Nếu tên hàm là một hành động hoặc một mệnh lệnh, hàm nên trả về mã lỗi dạng
    số nguyên. Nếu tên là một vị từ (câu khẳng định đúng hoặc sai), hàm nên trả
    về boolean "thành công".

Ví dụ, "thêm công việc" là một mệnh lệnh, nên ``add_work()`` trả về 0 khi thành
công hoặc ``-EBUSY`` khi thất bại. "Thiết bị PCI có mặt" là một vị từ, nên
``pci_dev_present()`` trả về 1 nếu tìm thấy thiết bị khớp, và 0 nếu không.

Mọi hàm được EXPORT và mọi hàm công khai đều phải tuân theo quy ước này. Hàm
private (``static``) không bắt buộc, nhưng nên làm vậy.

Hàm mà giá trị trả về là kết quả của một phép tính (chứ không phải để báo thành
công hay không) không thuộc quy tắc này. Thường chúng báo lỗi bằng một giá trị
nằm ngoài miền hợp lệ, ví dụ các hàm trả về con trỏ dùng ``NULL`` hoặc cơ chế
``ERR_PTR``.

22) Đừng làm sập nhân
---------------------

Nói chung, quyết định làm sập nhân thuộc về người dùng, không phải lập trình viên
nhân.

**Tránh panic().** ``panic()`` nên được dùng thận trọng, chủ yếu trong lúc khởi
động hệ thống. Ví dụ, chấp nhận được khi hết bộ nhớ trong lúc khởi động và không
thể tiếp tục.

**Dùng WARN() thay vì BUG().** Đừng thêm mã mới dùng bất kỳ biến thể nào của
``BUG()``, như ``BUG()``, ``BUG_ON()`` hoặc ``VM_BUG_ON()``. Hãy dùng biến thể
``WARN*()``, tốt nhất là ``WARN_ON_ONCE()``, kèm mã phục hồi nếu có thể. Mã phục
hồi không bắt buộc nếu không có cách hợp lý để phục hồi ít nhất một phần.

"Tôi quá lười xử lý lỗi" không phải là lý do để dùng ``BUG()``. Chỉ những hỏng
hóc nội bộ nghiêm trọng, không thể tiếp tục, mới có thể dùng ``BUG()``, và cần
có lời biện minh tốt.

**Dùng WARN_ON_ONCE() thay vì WARN() hoặc WARN_ON().** Thường một điều kiện cảnh
báo, nếu xảy ra, sẽ xảy ra nhiều lần. Điều này có thể làm đầy và cuộn vòng nhật
ký của nhân, thậm chí làm hệ thống chậm đến mức việc ghi nhật ký quá mức trở
thành một vấn đề mới.

**Đừng dùng WARN() một cách tùy tiện.** ``WARN*()`` chỉ dành cho những tình huống
bất ngờ, "không bao giờ nên xảy ra". Không dùng nó cho những gì mong đợi xảy ra
trong hoạt động bình thường, cũng không dùng làm khẳng định trước hoặc sau điều
kiện. Nếu có điều kiện có thể dễ dàng bị kích hoạt bởi hành động của không gian
người dùng, đừng dùng ``WARN*()``. Nếu bạn cần thông báo một vấn đề cho người
dùng, ``pr_warn_once()`` là lựa chọn thay thế.

**Đừng lo về người dùng panic_on_warn.** Tùy chọn ``panic_on_warn`` của nhân
được nhiều người bật. Đó là lý do mục "Đừng WARN tùy tiện" tồn tại. Tuy nhiên,
việc có người dùng ``panic_on_warn`` không phải là lý do để tránh dùng
``WARN*()`` một cách hợp lý. Vì ai bật ``panic_on_warn`` đã chủ động yêu cầu nhân
sập khi ``WARN*()`` kích hoạt, và họ phải sẵn sàng đối mặt với hệ quả.

**Dùng BUILD_BUG_ON() cho khẳng định lúc biên dịch.** Việc này được chấp nhận và
khuyến khích, vì đó là khẳng định lúc biên dịch, không ảnh hưởng gì khi chạy.

Các mục còn lại (chỉ tóm tắt)
-----------------------------

* **5) Typedef:** không dùng typedef cho struct và con trỏ, vì nó che giấu kiểu thật.
  Chỉ dùng typedef cho đối tượng thật sự mờ (opaque), kiểu số nguyên cần phân
  biệt rõ, hoặc các kiểu ``u8/u16/u32/u64`` và kiểu an toàn cho không gian
  người dùng.
* **9) Bạn đã làm rối nó:** dùng ``indent -kr -i8`` hoặc ``scripts/Lindent``, hoặc
  ``clang-format`` để định dạng lại mã.
* **10) Kconfig:** dòng dưới ``config`` thụt bằng một tab, đoạn ``help`` thụt thêm
  hai khoảng trắng; tính năng nguy hiểm phải nêu rõ trong chuỗi mô tả.
* **11) Cấu trúc dữ liệu:** dữ liệu có thể được nhiều luồng truy cập phải có bộ
  đếm tham chiếu. Khóa (lock) không thay thế bộ đếm tham chiếu.
* **12) Macro, enum và RTL:** tên macro hằng và nhãn enum viết hoa. Macro nhiều
  câu lệnh phải bọc trong ``do { ... } while (0)``. Tránh macro điều khiển luồng
  và macro phụ thuộc vào biến cục bộ có tên ma thuật.
* **13) In thông báo của nhân:** dùng ``pr_*()``, ``dev_*()``; dùng
  ``pr_debug()``/``dev_dbg()`` cho thông điệp gỡ lỗi, không in gỡ lỗi vô điều kiện.
* **15) Bệnh inline:** chỉ dùng ``inline`` cho hàm nhỏ (không quá khoảng 3 dòng).
* **17) Dùng bool:** ``bool`` là bí danh của ``_Bool`` trong C99. Tránh dùng
  ``bool`` trong cấu trúc khi kích thước hoặc bố cục bộ nhớ quan trọng.
* **18) Đừng phát minh lại macro của nhân:** dùng ``ARRAY_SIZE()``, ``min()``,
  ``max()``, ``container_of()`` thay vì tự viết.
* **19) Dòng cấu hình của trình soạn thảo:** không đưa vào mã nguồn.
* **20) Hợp ngữ nội tuyến:** chỉ dùng khi cần; gói trong hàm nhỏ; hàm hợp ngữ lớn
  nên đặt trong tệp ``.S``.
* **21) Biên dịch có điều kiện:** hạn chế ``#ifdef`` trong tệp ``.c``; ưu tiên
  ``IS_ENABLED()`` và hàm rỗng trong tệp tiêu đề. Ghi chú sau ``#endif`` dài.

