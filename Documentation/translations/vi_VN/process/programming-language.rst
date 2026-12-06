.. SPDX-License-Identifier: GPL-2.0

.. _vi_VN_programming_language:

Ngôn ngữ lập trình
==================

Nhân Linux được viết bằng ngôn ngữ lập trình C [vi-c-language]_. Chính xác hơn,
nó thường được biên dịch bằng ``gcc`` [vi-gcc]_ với tùy chọn ``-std=gnu11``
[vi-gcc-c-dialect-options]_: phương ngữ GNU của ISO C11. ``clang`` [vi-clang]_ cũng
được hỗ trợ; xem tài liệu về
:ref:`Biên dịch nhân Linux bằng Clang/LLVM <kbuild_llvm>`.

Phương ngữ này chứa nhiều phần mở rộng của ngôn ngữ [vi-gnu-extensions]_, và
nhiều phần trong số đó được dùng trong nhân như một điều hiển nhiên.

Thuộc tính (attribute)
----------------------

Một trong những phần mở rộng phổ biến được dùng khắp nhân là các thuộc tính
[vi-gcc-attribute-syntax]_. Thuộc tính cho phép đưa vào ngữ nghĩa do cài đặt quy
định cho các thực thể của ngôn ngữ (như biến, hàm hoặc kiểu) mà không cần thay
đổi đáng kể cú pháp của ngôn ngữ (ví dụ thêm một từ khóa mới) [vi-n2049]_.

Trong một số trường hợp, thuộc tính là tùy chọn (tức là trình biên dịch không
hỗ trợ chúng vẫn phải sinh ra mã đúng, dù có thể chậm hơn hoặc thực hiện ít
kiểm tra/chẩn đoán lúc biên dịch hơn).

Nhân định nghĩa các từ khóa giả (ví dụ ``__pure``) thay vì dùng trực tiếp cú
pháp thuộc tính của GNU (ví dụ ``__attribute__((__pure__))``), nhằm phát hiện
tính năng nào có thể dùng và/hoặc để rút ngắn mã.

Xem ``include/linux/compiler_attributes.h`` để biết thêm thông tin.

Rust
----

Nhân hỗ trợ ngôn ngữ lập trình Rust [vi-rust-language]_ thông qua
``CONFIG_RUST``. Mã được biên dịch bằng ``rustc`` [vi-rustc]_ với
``--edition=2021`` [vi-rust-editions]_. Edition là cách đưa vào những thay đổi
nhỏ của ngôn ngữ mà không tương thích ngược.

Ngoài ra, nhân còn dùng một số tính năng chưa ổn định
[vi-rust-unstable-features]_. Các tính năng chưa ổn định có thể thay đổi trong
tương lai, vì vậy một mục tiêu quan trọng là đạt tới trạng thái chỉ còn dùng
các tính năng ổn định.

Xem Documentation/rust/index.rst để biết thêm thông tin.

.. [vi-c-language] http://www.open-std.org/jtc1/sc22/wg14/www/standards
.. [vi-gcc] https://gcc.gnu.org
.. [vi-clang] https://clang.llvm.org
.. [vi-gcc-c-dialect-options] https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html
.. [vi-gnu-extensions] https://gcc.gnu.org/onlinedocs/gcc/C-Extensions.html
.. [vi-gcc-attribute-syntax] https://gcc.gnu.org/onlinedocs/gcc/Attribute-Syntax.html
.. [vi-n2049] http://www.open-std.org/jtc1/sc22/wg14/www/docs/n2049.pdf
.. [vi-rust-language] https://www.rust-lang.org
.. [vi-rustc] https://doc.rust-lang.org/rustc/
.. [vi-rust-editions] https://doc.rust-lang.org/edition-guide/editions/
.. [vi-rust-unstable-features] https://github.com/Rust-for-Linux/linux/issues/2
