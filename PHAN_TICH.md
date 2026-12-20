# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(text)` | `text: str` (chuỗi mã khách hoặc mã khuyến mãi, có thể lẫn chữ thường và khoảng trắng hai đầu) | `str`: chuỗi đã bỏ khoảng trắng hai đầu và viết in hoa | Bẫy 3 (viết khác kiểu): `" kh001 "` $\rightarrow$ `"KH001"`, `" xanh50"` $\rightarrow$ `"XANH50"` |
| `PromoBook.add_code(code, max_uses)` | `code: str`, `max_uses: int` | `str`: `"Đã thêm mã <CODE> (<max_uses> lượt)"` (lưu `CODE` đã chuẩn hóa với `max_uses` lượt) | - Bẫy 3 & 4 (mã đã tồn tại, kể cả khác hoa/thường hoặc có khoảng trắng): `"Mã đã tồn tại: <CODE>"` (không ghi đè số lượt).<br>- Bẫy 4 (số lượt `< 1`, ví dụ `0` hoặc số âm): `"Số lượt không hợp lệ: <max_uses>"` (không thêm mã). |
| `PromoBook.use(customer, code)` | `customer: str`, `code: str` | `str`: `"Áp dụng <CODE> cho <CUSTOMER> (còn <n> lượt)"` (giảm 1 lượt và ghi nhận cặp `(CUSTOMER, CODE)`) | - Mã chưa tồn tại: `"Mã không tồn tại: <CODE>"` (không đổi dữ liệu).<br>- Bẫy 1 & 3 (cùng khách dùng lại cùng mã, kể cả khác kiểu viết): `"<CUSTOMER> đã dùng mã <CODE>"` (không trừ lượt; dùng mã khác vẫn hợp lệ).<br>- Bẫy 2 (mã đã về 0 lượt): `"Mã <CODE> đã hết lượt"` (số lượt giữ nguyên 0, không âm).<br>- Bẫy 5 (100.000 lượt): xử lý đúng thứ tự kiểm tra trong `< 2` giây. |
| `PromoBook.remaining(code)` | `code: str` | `int`: số lượt còn lại (`>= 0`) của mã (sau khi chuẩn hóa `code`) | - Mã không tồn tại (hoặc bị từ chối khi thêm do số lượt `< 1`): trả về `-1`.<br>- Bẫy 2 (mã đã dùng hết): trả về `0`.<br>- Bẫy 3 (viết khác kiểu): chuẩn hóa trước khi tra nên vẫn trả đúng số lượt. |

## 2. Chạy tay `use` của kịch bản

Trước các lệnh `use`, ba lệnh `add_code` trong kịch bản khởi tạo trạng thái:
- `add_code("XANH50", 2)` $\rightarrow$ `"Đã thêm mã XANH50 (2 lượt)"` (`_remaining = {'XANH50': 2}`, `_used = set()`).
- `add_code("xanh50 ", 5)` $\rightarrow$ `"Mã đã tồn tại: XANH50"` (không đổi trạng thái).
- `add_code("SANBAY", 0)` $\rightarrow$ `"Số lượt không hợp lệ: 0"` (không đổi trạng thái).

Diễn biến từng lệnh `use` và lệnh `remaining` của kịch bản (`luot_dung_ma.py`):

| STT | Lệnh | Lượt còn lại `XANH50` | Các cặp `(khách, mã)` đã dùng (`_used`) | Thông báo / Kết quả |
|---|---|---|---|---|
| 0 | *(Sau 3 lệnh `add_code`)* | `2` | `set()` | — |
| 1 | `use("KH001", "XANH50")` | `1` | `{('KH001', 'XANH50')}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| 2 | `use("kh001", " xanh50")` | `1` | `{('KH001', 'XANH50')}` | `KH001 đã dùng mã XANH50` |
| 3 | `use("KH002", "XANH50")` | `0` | `{('KH001', 'XANH50'), ('KH002', 'XANH50')}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| 4 | `use("KH003", "XANH50")` | `0` | `{('KH001', 'XANH50'), ('KH002', 'XANH50')}` | `Mã XANH50 đã hết lượt` |
| 5 | `use("KH003", "TET2026")` | `0` | `{('KH001', 'XANH50'), ('KH002', 'XANH50')}` | `Mã không tồn tại: TET2026` |
| 6 | `remaining("XANH50")`, `remaining("TET2026")` | `0` | `{('KH001', 'XANH50'), ('KH002', 'XANH50')}` | `Còn lại: 0 -1` |

## 3. Thiết kế dữ liệu, khóa tuple

Để trả lời đồng thời **"mã còn mấy lượt"** và **"khách đã dùng mã này chưa"** trong **O(1) trung bình**, lớp `PromoBook` dùng hai cấu trúc bảng băm dựng sẵn của Python:

1. `self._remaining: dict[str, int]` — ánh xạ `mã đã chuẩn hóa -> số lượt còn lại`.
   - Kiểm tra mã có tồn tại (`norm_code in self._remaining`), đọc số lượt (`self._remaining.get(norm_code, -1)`), và giảm lượt (`self._remaining[norm_code] -= 1`) đều tốn **O(1) trung bình**.
2. `self._used: set[tuple[str, str]]` — tập hợp các cặp `(khách đã chuẩn hóa, mã đã chuẩn hóa)` đã áp dụng thành công.
   - Kiểm tra khách đã dùng mã này chưa (`(norm_customer, norm_code) in self._used`) và ghi nhận (`self._used.add(...)`) đều tốn **O(1) trung bình**.

**Vì sao cặp `(khách, mã)` phải là `tuple`?**
- Phần tử của `set` (bảng băm) bắt buộc phải **băm được (hashable)**, tức có giá trị băm cố định trong suốt vòng đời.
- `tuple` gồm các chuỗi `str` là kiểu **bất biến (immutable)** nên hashable và dùng trực tiếp làm phần tử trong `set`. Ngược lại, `list` là kiểu khả biến (mutable), không hashable (đưa vào `set` sẽ gây `TypeError: unhashable type: 'list'`).
- Dùng `tuple` hai phần tử `(norm_customer, norm_code)` cũng an toàn hơn ghép chuỗi bằng ký tự phân tách (tránh xung đột kiểu `("A_B", "C")` trùng với `("A", "B_C")` nếu ghép bằng `"_"`).

## 4. Thứ tự kiểm tra

Đặc tả quy định thứ tự kiểm tra trong `use(customer, code)`:
1. Mã có tồn tại không (`norm_code not in self._remaining`).
2. Khách đã dùng mã này chưa (`(norm_customer, norm_code) in self._used`).
3. Mã còn lượt không (`self._remaining[norm_code] <= 0`).

Thứ tự này quyết định trực tiếp **lý do từ chối** khi một yêu cầu đồng thời vi phạm nhiều điều kiện, giúp hệ thống thống kê chính xác số lượt bị chặn theo từng nguyên nhân.

**Ví dụ đổi thứ tự giữa "đã dùng" (2) và "hết lượt" (3):**
- Cho mã `"A"` có `1` lượt: `add_code("A", 1)`.
- Khách `KH1` dùng thành công: `use("KH1", "A")` $\rightarrow$ `"Áp dụng A cho KH1 (còn 0 lượt)"`. Lúc này mã `"A"` vừa hết lượt (`0`), vừa đã được `KH1` sử dụng.
- Khách `KH1` tiếp tục gọi `use("KH1", "A")`:
  - **Đúng thứ tự (kiểm tra "đã dùng" trước "hết lượt"):** trả về `"KH1 đã dùng mã A"`.
  - **Nếu đảo thứ tự (kiểm tra "hết lượt" trước "đã dùng"):** trả về `"Mã A đã hết lượt"`.

Hai thông báo khác nhau hoàn toàn và sẽ làm sai test `test_khach_da_dung_bao_truoc_het_luot` cũng như kết quả phần tử cuối của `test_100000_luot`.

## 5. Chi phí nếu dùng list

Giả sử thay vì `set`, ta lưu danh sách khách đã dùng của mỗi mã bằng một `list` (`used_by_code[code]`). Khi đó, mỗi lần kiểm tra `customer in used_by_code[code]` phải duyệt tuần tự tuyến tính qua các phần tử trong `list`.

Xét kịch bản Bẫy 5: **100.000 yêu cầu** của **80.000 khách** (`KH000000` đến `KH079999`, lặp theo `i % 80000`) cho một mã có **60.000 lượt**:
- **60.000 yêu cầu đầu tiên** (`i = 0 .. 59.999`): mỗi khách đều mới, phải duyệt hết toàn bộ danh sách hiện có (độ dài tăng từ $0$ đến $59.999$) mới biết khách chưa dùng:
  $$\sum_{i=0}^{59999} i = \frac{59999 \times 60000}{2} = 1.799.970.000 \approx 1{,}8 \times 10^9 \text{ phép so sánh.}$$
- **20.000 yêu cầu tiếp theo** (`i = 60.000 .. 79.999`): khách mới hoàn toàn (chưa nằm trong list 60.000 phần tử), mỗi yêu cầu phải duyệt hết cả 60.000 phần tử trước khi kiểm tra thấy hết lượt:
  $$20.000 \times 60.000 = 1.200.000.000 = 1{,}2 \times 10^9 \text{ phép so sánh.}$$
- **20.000 yêu cầu cuối cùng** (`i = 80.000 .. 99.999`): tương ứng `KH000000` .. `KH019999` (nằm ở vị trí $0$ đến $19.999$ trong list), cần trung bình $\approx 10.000$ phép so sánh mỗi yêu cầu:
  $$\sum_{i=1}^{20000} i = \frac{20000 \times 20001}{2} = 200.010.000 \approx 0{,}2 \times 10^9 \text{ phép so sánh.}$$

**Tổng cộng:** khoảng **$3{,}2 \times 10^9$ (3,2 tỷ) phép so sánh** (độ phức tạp $O(N \cdot M)$ với $N$ yêu cầu và $M$ lượt tối đa). Trong Python, 3,2 tỷ phép so sánh chuỗi sẽ mất hàng chục giây đến hàng phút, chắc chắn vi phạm giới hạn 2 giây. Ngược lại, dùng `set` chỉ cần 100.000 lần tra cứu bảng băm $O(1)$ và chạy thực tế chỉ mất ~0,16 giây.

## 6. Kịch bản riêng

**Mô tả kịch bản:** Tạo mã `TET50` có `2` lượt. Ba khách `KH01`, `KH02`, `KH03` cùng dùng mã, xen kẽ với việc `KH01` dùng lại mã của mình (cả khi còn lượt lẫn khi đã hết lượt, kể cả viết khác kiểu).

| Bước | Lệnh gọi | Dự đoán thông báo (trước khi chạy) | Kết quả chạy thực tế | So sánh |
|---|---|---|---|---|
| 1 | `book.add_code("TET50", 2)` | `Đã thêm mã TET50 (2 lượt)` | `Đã thêm mã TET50 (2 lượt)` | Khớp |
| 2 | `book.use("KH01", "TET50")` | `Áp dụng TET50 cho KH01 (còn 1 lượt)` | `Áp dụng TET50 cho KH01 (còn 1 lượt)` | Khớp |
| 3 | `book.use("kh01 ", " tet50")` | `KH01 đã dùng mã TET50` | `KH01 đã dùng mã TET50` | Khớp |
| 4 | `book.use("KH02", "TET50")` | `Áp dụng TET50 cho KH02 (còn 0 lượt)` | `Áp dụng TET50 cho KH02 (còn 0 lượt)` | Khớp |
| 5 | `book.use("KH01", "TET50")` | `KH01 đã dùng mã TET50` | `KH01 đã dùng mã TET50` | Khớp |
| 6 | `book.use("KH03", "TET50")` | `Mã TET50 đã hết lượt` | `Mã TET50 đã hết lượt` | Khớp |
| 7 | `book.remaining("TET50")` | `0` | `0` | Khớp |

## 7. Bộ dữ liệu thử

| STT | Bẫy kiểm tra | Đầu vào | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|---|
| 1 | Bẫy 1 — Một khách, một mã, một lần (và dùng mã khác vẫn được) | `add_code("A", 2)`, `add_code("B", 1)`, `use("KH1", "A")`, `use("KH1", "A")`, `use("KH1", "B")`, `remaining("A")` | `Áp dụng A cho KH1 (còn 1 lượt)` \| `KH1 đã dùng mã A` \| `Áp dụng B cho KH1 (còn 0 lượt)` \| `remaining("A") = 1` | `Áp dụng A cho KH1 (còn 1 lượt)` \| `KH1 đã dùng mã A` \| `Áp dụng B cho KH1 (còn 0 lượt)` \| `remaining("A") = 1` |
| 2 | Bẫy 2 — Hết lượt, không âm | `add_code("X", 1)`, `use("KH1", "X")`, `use("KH2", "X")`, `remaining("X")` | `Áp dụng X cho KH1 (còn 0 lượt)` \| `Mã X đã hết lượt` \| `remaining("X") = 0` | `Áp dụng X cho KH1 (còn 0 lượt)` \| `Mã X đã hết lượt` \| `remaining("X") = 0` |
| 3 | Bẫy 3 — Viết khác kiểu & khoảng trắng | `add_code(" xAnH10 ", 2)`, `use(" kh01 ", "xanh10")`, `use("KH01", "XANH10")`, `remaining(" xanh10")` | `Áp dụng XANH10 cho KH01 (còn 1 lượt)` \| `KH01 đã dùng mã XANH10` \| `remaining = 1` | `Áp dụng XANH10 cho KH01 (còn 1 lượt)` \| `KH01 đã dùng mã XANH10` \| `remaining = 1` |
| 4 | Bẫy 4 — Thêm mã trùng & số lượt `< 1` | `add_code("SALE", 3)`, `add_code("sale ", 10)`, `add_code("FREE", 0)`, `add_code("NEG", -2)`, `remaining("SALE")`, `remaining("FREE")` | `Đã thêm mã SALE (3 lượt)` \| `Mã đã tồn tại: SALE` \| `Số lượt không hợp lệ: 0` \| `Số lượt không hợp lệ: -2` \| `remaining("SALE") = 3` \| `remaining("FREE") = -1` | `Đã thêm mã SALE (3 lượt)` \| `Mã đã tồn tại: SALE` \| `Số lượt không hợp lệ: 0` \| `Số lượt không hợp lệ: -2` \| `remaining("SALE") = 3` \| `remaining("FREE") = -1` |
| 5 | Thứ tự kiểm tra (đã dùng trước hết lượt) & mã không tồn tại | `add_code("ONE", 1)`, `use("KH1", "ONE")`, `use("KH1", "ONE")`, `use("KH2", "NONE")` | `KH1 đã dùng mã ONE` \| `Mã không tồn tại: NONE` | `KH1 đã dùng mã ONE` \| `Mã không tồn tại: NONE` |
| 6 | Bẫy 5 — Đợt Tết (100.000 yêu cầu, 80.000 khách, mã 60.000 lượt) | `add_code("TET", 60000)`, 100.000 lệnh `use("KH%06d" % (i % 80000), "TET")` | 60.000 lần áp dụng thành công, `remaining("TET") = 0`, yêu cầu cuối: `KH019999 đã dùng mã TET`, thời gian `< 2` giây | 60.000 lần áp dụng thành công, `remaining("TET") = 0`, yêu cầu cuối: `KH019999 đã dùng mã TET`, thời gian `0.158` giây |

## 8. Độ phức tạp

Gọi $L$ là độ dài chuỗi mã khách / mã khuyến mãi (trong thực tế rất nhỏ, có thể xem như hằng số), $C$ là số mã khuyến mãi hợp lệ đã thêm vào hệ thống, và $U$ là số lượt áp dụng thành công đã ghi nhận.

| Hàm / phương thức | Thời gian (trung bình) | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| `normalize(text)` | O(L) *(hoặc O(1) với độ dài mã cố định)* | O(L) | `strip()` và `upper()` duyệt toàn bộ ký tự của chuỗi và tạo chuỗi kết quả mới có độ dài tối đa $L$. |
| `PromoBook.__init__()` | O(1) | O(1) | Chỉ khởi tạo một `dict` rỗng và một `set` rỗng. |
| `PromoBook.add_code(code, max_uses)` | O(1) trung bình *(tính cả chuẩn hóa là O(L))* | O(1) *(tăng tổng `_remaining` thêm 1 mục khi hợp lệ)* | Chuẩn hóa chuỗi, kiểm tra khóa và gán vào bảng băm `dict` tốn O(1) trung bình. |
| `PromoBook.use(customer, code)` | O(1) trung bình *(tính cả chuẩn hóa là O(L))* | O(1) *(tăng tổng `_used` thêm 1 tuple khi thành công)* | Gồm tối đa 2 lần tra cứu `dict` (`_remaining`), 1 lần tra cứu `set` (`_used`), 1 lần cập nhật `dict` và 1 lần `set.add`, tất cả đều O(1) trung bình. |
| `PromoBook.remaining(code)` | O(1) trung bình *(tính cả chuẩn hóa là O(L))* | O(1) | Chuẩn hóa `code` và gọi `dict.get` trên bảng băm tốn O(1) trung bình. |
| **Tổng bộ nhớ của `PromoBook`** | — | **O(C + U)** | `_remaining` lưu $C$ mã khuyến mãi và `_used` lưu $U$ cặp `(khách, mã)` đã áp dụng thành công. |
