# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| `q = RideQueue()` | `[]` | `None` |
| `q.join("YC01")` | `["YC01"]` | `None` |
| `q.join("YC02")` | `["YC01", "YC02"]` | `None` |
| `q.join("YC03")` | `["YC01", "YC02", "YC03"]` | `None` |
| `q.join("YC04")` | `["YC01", "YC02", "YC03", "YC04"]` | `None` |
| `q.serve()` (lần 1) | `["YC01", "YC02", "YC03"]` | `"YC04"` |
| `q.serve()` (lần 2) | `["YC01", "YC02"]` | `"YC03"` |
| `q.position("YC04")` | `["YC01", "YC02"]` | Lỗi `ValueError: 'YC04' is not in list` |

Thao tác làm sai thứ tự: Phương thức `serve()` đang gọi `self._items.pop()` không tham số, thao tác này lấy và xóa phần tử ở **cuối** danh sách (cơ chế LIFO — vào sau ra trước) thay vì lấy phần tử ở **đầu** danh sách (cơ chế FIFO — ai đặt trước được phục vụ trước).

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

- **Cách sửa `serve()`**: Kiểm tra hàng rỗng trước (`if not self._items: return None`), nếu có phần tử thì dùng `self._items.pop(0)` để lấy phần tử đầu tiên.
- **Độ phức tạp thời gian (Big-O)**: Thao tác `list.pop(0)` có độ phức tạp là **$O(n)$** vì sau khi xóa phần tử ở chỉ số `0`, toàn bộ $n - 1$ phần tử phía sau phải dồn sang trái 1 vị trí trong vùng nhớ liên tiếp.
- **Hàng 300 người**: Mỗi lượt gọi `pop(0)` chỉ cần dịch chuyển tối đa 299 tham chiếu con trỏ, thời gian thực thi cực nhỏ (vài micro-giây), hoàn toàn đáp ứng mượt mà trong thời gian thực tại quầy sân bay.
- **Hàng 200.000 người**: Mỗi lượt `serve()` phải dồn tới ~200.000 phần tử; nếu phục vụ liên tục cả hàng chờ thì tổng chi phí lên tới **$O(n^2)$** ($\approx 2 \times 10^{10}$ phép dịch chuyển), gây treo hoặc lag nghiêm trọng. Với quy mô lớn như vậy cần thay `list` bằng `collections.deque` và dùng `popleft()` để đạt $O(1)$.

## 3. position: vì sao nhỏ hơn một; mã không có

- **Vì sao trả về số nhỏ hơn thực tế một đơn vị**: Phương thức `self._items.index(code)` trả về chỉ số (index) của `list` trong Python bắt đầu từ `0`, trong khi số thứ tự hiển thị cho hành khách đếm từ `1` (người đứng đầu hàng ở chỉ số `0` ứng với vị trí số `1`). Do đó cần trả về `self._items.index(code) + 1`.
- **Khi mã không có trong hàng**: Hàm `list.index(code)` sẽ ném ngoại lệ `ValueError` làm dừng chương trình. Cần dùng khối `try ... except ValueError:` (hoặc kiểm tra `if code not in self._items:`) để trả về `None` an toàn.

## 4. cancel

- **Khi nào báo lỗi**: `self._items.remove(code)` sẽ ném ngoại lệ `ValueError` khi `code` không tồn tại trong `self._items` (ví dụ: hàng đang rỗng, hành khách nhập sai mã, mã đã bị hủy trước đó, hoặc yêu cầu đã được phục vụ xong).
- **Cách sửa để trả `False`**: Bọc lệnh `self._items.remove(code)` trong khối `try ... except ValueError: return False` (hoặc kiểm tra `if code not in self._items: return False` trước khi gọi `remove`).

## 5. Số phần tử phải xét trong trường hợp xấu nhất

- **`position(code)`**:
  - Dùng `try ... except ValueError` kết hợp `self._items.index(code)`: Duyệt tuần tự từ đầu đến cuối danh sách, xét tối đa **$n$ phần tử** (xảy ra khi mã nằm ở cuối hàng hoặc không tồn tại trong hàng) $\rightarrow$ độ phức tạp $O(n)$.
  - *(Nếu kiểm tra `code not in self._items` rồi mới gọi `index(code)`, chương trình sẽ duyệt danh sách 2 lần, xét tối đa **$2n$ phần tử** trong trường hợp xấu nhất).*
- **`cancel(code)`**:
  - Dùng `try ... except ValueError` kết hợp `self._items.remove(code)`: Duyệt tìm tối đa **$n$ phần tử** để xác định vị trí và dồn các phần tử phía sau sang trái $\rightarrow$ độ phức tạp $O(n)$.
  - *(Nếu kiểm tra `code not in self._items` rồi mới gọi `remove(code)`, chương trình sẽ duyệt tìm 2 lần, xét tối đa **$2n$ phần tử** trong trường hợp xấu nhất).*

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng (`q = RideQueue()`) | `serve()` $\rightarrow$ `None`, `position("YC01")` $\rightarrow$ `None`, `cancel("YC01")` $\rightarrow$ `False`, `size()` $\rightarrow$ `0` | Khớp hoàn toàn với kết quả mong đợi |
| Hủy mã không có (hàng `["YC01", "YC02"]`, gọi `cancel("YC99")`) | Trả về `False`, hàng giữ nguyên `["YC01", "YC02"]`, `size() == 2` | Khớp hoàn toàn với kết quả mong đợi |
| Mã đứng đầu (hàng `["YC01", "YC02", "YC03"]`, `position("YC01")` rồi `serve()`) | `position("YC01")` $\rightarrow$ `1`, `serve()` $\rightarrow$ `"YC01"`, hàng còn `["YC02", "YC03"]` | Khớp hoàn toàn với kết quả mong đợi |
| Mã đứng cuối (hàng `["YC01", "YC02", "YC03"]`, `position("YC03")` rồi `cancel("YC03")`) | `position("YC03")` $\rightarrow$ `3`, `cancel("YC03")` $\rightarrow$ `True`, hàng còn `["YC01", "YC02"]` | Khớp hoàn toàn với kết quả mong đợi |
