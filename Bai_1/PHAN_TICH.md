# Phân tích và thiết kế: hàng chờ đơn GrabFood bằng Circular Queue

## 1. Input / Output

| Hàm        | Đầu vào (kiểu dữ liệu)              | Trả về khi hợp lệ                                         | Trả về trong các bẫy                                                                         |
| ---------- | ----------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `__init__` | `capacity`: số nguyên dương (`int`) | Khởi tạo hàng đợi với sức chứa cố định                    | Báo `ValueError("Sức chứa phải là số nguyên dương")` nếu capacity không phải số nguyên dương |
| `size`     | Không có tham số ngoài `self`       | Số lượng đơn đang chờ (`int`)                             | Trả về `0` nếu hàng rỗng                                                                     |
| `is_full`  | Không có tham số ngoài `self`       | `True` nếu hàng đã đầy, ngược lại `False`                 | Hàng rỗng trả `False`; hàng đầy trả `True`                                                   |
| `enqueue`  | `code`: mã đơn hàng (`str`)         | `True` nếu thêm thành công                                | `False` nếu hàng đã đầy, dữ liệu không thay đổi                                              |
| `dequeue`  | Không có tham số ngoài `self`       | Mã đơn hàng được lấy ra (`str`)                           | Trả về `None` nếu hàng rỗng                                                                  |
| `peek`     | Không có tham số ngoài `self`       | Mã đơn hàng đứng đầu (`str`), không xóa đơn               | Trả về `None` nếu hàng rỗng                                                                  |
| `to_list`  | Không có tham số ngoài `self`       | Danh sách các mã đơn theo thứ tự từ đầu đến cuối (`list`) | Trả về `[]` nếu hàng rỗng                                                                    |

## 2. Thiết kế giải pháp Circular Queue

### 2.1. Các thuộc tính cần sử dụng

Sử dụng mảng `_data` có số ô cố định bằng `capacity`, kết hợp với ba thuộc tính quản lý vị trí và số lượng đơn:

| Thuộc tính  | Ý nghĩa                                                         |
| ----------- | --------------------------------------------------------------- |
| `_data`     | Vùng lưu trữ các mã đơn hàng, khởi tạo bằng `[None] * capacity` |
| `_capacity` | Tổng số ô tối đa của hàng đợi                                   |
| `_front`    | Vị trí đơn hàng đứng đầu cần lấy ra                             |
| `_rear`     | Vị trí tiếp theo sẽ ghi đơn hàng mới                            |
| `_size`     | Số lượng đơn hiện đang chờ                                      |

Ban đầu, `_front = 0`, `_rear = 0`, `_size = 0`.

Hai chỉ số `_front` và `_rear` di chuyển độc lập. `_front` thay đổi khi lấy đơn, `_rear` thay đổi khi thêm đơn. `_size` dùng để phân biệt hàng rỗng và hàng đầy.

### 2.2. Công thức di chuyển vị trí

Khi thêm đơn hàng:

`_data[_rear] = code`

Sau đó cập nhật vị trí ghi tiếp theo:

`_rear = (_rear + 1) % _capacity`

Khi lấy đơn hàng:

`temp = _data[_front]`

Sau đó xóa ô vừa lấy và cập nhật vị trí đầu:

`_data[_front] = None`

`_front = (_front + 1) % _capacity`

Phép chia lấy dư `% _capacity` giúp chỉ số quay về `0` khi vượt qua ô cuối cùng. Nhờ vậy, vùng lưu trữ được sử dụng theo dạng vòng tròn mà không cần dịch chuyển các phần tử.

### 2.3. Vai trò của từng phương thức

- `size()`: trả về `_size`.
- `is_full()`: kiểm tra `_size == _capacity`.
- `enqueue(code)`: kiểm tra hàng đầy, ghi mã đơn tại `_rear`, cập nhật `_rear` và tăng `_size`.
- `dequeue()`: kiểm tra hàng rỗng, lấy đơn tại `_front`, xóa ô vừa lấy, cập nhật `_front` và giảm `_size`.
- `peek()`: trả về đơn tại `_front` nhưng không thay đổi dữ liệu.
- `to_list()`: duyệt từ `_front` theo đúng `_size` phần tử, sử dụng modulo để lấy đúng thứ tự đơn hàng.

### 2.4. Mô phỏng bẫy 2 – Chỗ trống ở đầu vùng lưu trữ

Sức chứa bằng 3. Thêm ba đơn `GF1`, `GF2`, `GF3`, sau đó lấy hai đơn và thêm `GF4`, `GF5`.

**Bước 1: Thêm ba đơn hàng**

| Index   | 0   | 1   | 2   |
| ------- | --- | --- | --- |
| Dữ liệu | GF1 | GF2 | GF3 |

`_front = 0`, `_rear = 0`, `_size = 3`.

Hàng đợi đã đầy.

**Bước 2: Lấy hai đơn hàng**

Lấy `GF1`, sau đó lấy `GF2`.

| Index   | 0    | 1    | 2   |
| ------- | ---- | ---- | --- |
| Dữ liệu | None | None | GF3 |

`_front = 2`, `_rear = 0`, `_size = 1`.

**Bước 3: Thêm GF4**

Ghi `GF4` vào vị trí `_rear = 0`.

| Index   | 0   | 1    | 2   |
| ------- | --- | ---- | --- |
| Dữ liệu | GF4 | None | GF3 |

Sau khi thêm: `_rear = 1`, `_size = 2`.

**Bước 4: Thêm GF5**

Ghi `GF5` vào vị trí `_rear = 1`.

| Index   | 0   | 1   | 2   |
| ------- | --- | --- | --- |
| Dữ liệu | GF4 | GF5 | GF3 |

Sau khi thêm: `_rear = 2`, `_size = 3`.

Thứ tự thực tế của hàng đợi khi duyệt từ `_front = 2` là:

`['GF3', 'GF4', 'GF5']`

Kết quả cho thấy hai đơn mới đã sử dụng được các ô trống ở đầu vùng lưu trữ. Các đơn vẫn được lấy theo đúng thứ tự FIFO, không cần dịch chuyển dữ liệu.

## 3. So sánh với cách sử dụng list và pop(0)

### 3.1. Cách cũ sử dụng list

Nếu dùng list Python thông thường, thao tác lấy đơn đầu hàng thường được thực hiện bằng:

`queue.pop(0)`

Khi lấy phần tử tại vị trí 0, toàn bộ phần tử phía sau phải dịch sang trái một vị trí để lấp chỗ trống.

Với hàng có 50 đơn, mỗi lần lấy phải dịch chuyển 49 tham chiếu.

Nếu thực hiện 200.000 lượt lấy đơn với hàng luôn có 50 phần tử trước mỗi lần lấy:

`200.000 × 49 = 9.800.000`

Tổng cộng phải dịch chuyển khoảng 9.800.000 tham chiếu.

Độ phức tạp của `pop(0)` là O(n), với n là số phần tử đang có trong list.

### 3.2. Cách sử dụng Circular Queue

Circular Queue chỉ cập nhật `_front`, `_rear`, `_size` và truy cập trực tiếp vào vị trí cần thiết trong `_data`.

Không phải dịch chuyển các phần tử còn lại sau mỗi lần lấy đơn.

- `enqueue()`: O(1).
- `dequeue()`: O(1).

Nhờ vậy, thời gian thêm và lấy đơn không phụ thuộc vào số lượng đơn đang chờ.

## 4. Mở rộng khi hàng đợi cần tăng sức chứa

Nếu sau này bếp được cấp thêm bộ nhớ và cần tự mở rộng khi hàng đầy, cần tạo một vùng lưu trữ mới có sức chứa lớn hơn.

Khi sao chép dữ liệu, không thể sao chép nguyên trạng `_data` vì đơn đầu hàng có thể không nằm ở vị trí 0.

Cách thực hiện:

1. Tạo mảng mới có sức chứa lớn hơn, ví dụ gấp đôi `_capacity`.
2. Duyệt lần lượt từ `_front` theo đúng `_size` phần tử.
3. Với mỗi vị trí, sử dụng công thức `(self._front + i) % self._capacity` để lấy dữ liệu theo thứ tự FIFO.
4. Ghi các đơn vào mảng mới bắt đầu từ index 0.
5. Gán `_data` bằng mảng mới.
6. Cập nhật `_capacity`.
7. Đặt `_front = 0` và `_rear = _size`.

Sau khi sao chép, thứ tự đơn hàng vẫn được giữ nguyên từ đơn cũ nhất đến đơn mới nhất.

Cách mở rộng này chỉ áp dụng khi thay đổi yêu cầu từ vùng lưu trữ cố định sang vùng lưu trữ có khả năng tăng kích thước. Trong bài hiện tại, hàng đợi không được phép tự mở rộng.

## 5. Bộ dữ liệu thử

| STT | Trường hợp kiểm tra    | Đầu vào / thao tác                                                   | Kết quả mong đợi                                                           | Kết quả chạy       |
| --- | ---------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------ |
| 1   | Capacity không hợp lệ  | `KitchenQueue(0)`                                                    | Báo `ValueError` với thông báo quy định                                    | Đối chiếu khi chạy |
| 2   | Hàng đầy               | Sức chứa 2, thêm `GF1`, `GF2`, `GF3`                                 | `[True, True, False]`; hàng giữ nguyên `['GF1', 'GF2']`                    | Đối chiếu khi chạy |
| 3   | Hàng rỗng              | Gọi `dequeue()`, `peek()`, `to_list()` khi chưa có đơn               | `None`, `None`, `[]`                                                       | Đối chiếu khi chạy |
| 4   | Quay vòng vùng lưu trữ | Sức chứa 3, thêm `GF1`, `GF2`, `GF3`; lấy hai đơn; thêm `GF4`, `GF5` | Hàng có thứ tự `['GF3', 'GF4', 'GF5']`                                     | Đối chiếu khi chạy |
| 5   | Hàng chỉ có một ô      | Sức chứa 1, thêm `GF1`, lấy `GF1`, thêm `GF2`, lấy `GF2`             | Các thao tác thêm và lấy đều thành công; hàng cuối cùng rỗng               | Đối chiếu khi chạy |
| 6   | Lấy hết đơn            | Sức chứa 3, thêm ba đơn rồi lấy lần lượt cả ba                       | Các mã đơn được trả theo thứ tự FIFO; `_size = 0`; mọi ô `_data` là `None` | Đối chiếu khi chạy |
| 7   | Kiểm tra thứ tự FIFO   | Thêm `GF1`, `GF2`, `GF3`, gọi `dequeue()` hai lần                    | Lần lượt trả `GF1`, `GF2`; hàng còn `['GF3']`                              | Đối chiếu khi chạy |
| 8   | Kiểm tra số lượng lớn  | Sức chứa 50, thực hiện 200.000 lượt thêm và lấy theo kịch bản README | Đã nấu 199960 đơn, còn 40 đơn, đầu hàng là `GF199960`                      | Đối chiếu khi chạy |

## 6. Độ phức tạp

Gọi `n` là số đơn đang chờ và `capacity` là sức chứa tối đa.

| Hàm         | Thời gian   | Bộ nhớ phụ                   |
| ----------- | ----------- | ---------------------------- |
| `__init__`  | O(capacity) | O(capacity) cho vùng lưu trữ |
| `size()`    | O(1)        | O(1)                         |
| `is_full()` | O(1)        | O(1)                         |
| `enqueue()` | O(1)        | O(1)                         |
| `dequeue()` | O(1)        | O(1)                         |
| `peek()`    | O(1)        | O(1)                         |
| `to_list()` | O(n)        | O(n) cho danh sách kết quả   |

Circular Queue sử dụng O(capacity) bộ nhớ cho vùng lưu trữ cố định. Các thao tác thêm, lấy và xem đơn đầu hàng đều có thời gian O(1). Riêng `to_list()` cần O(n) vì phải duyệt và tạo danh sách chứa toàn bộ đơn đang chờ.

## Kết luận

Circular Queue phù hợp với bài toán hàng chờ đơn GrabFood có sức chứa cố định. Việc sử dụng `_front`, `_rear` và `_size` giúp quản lý vị trí đầu hàng, vị trí thêm đơn và số lượng đơn đang chờ.

Phép modulo giúp tận dụng lại các ô trống ở đầu vùng lưu trữ sau khi lấy đơn. Nhờ không dịch chuyển phần tử, hai thao tác `enqueue()` và `dequeue()` đều đạt độ phức tạp O(1), đáp ứng yêu cầu xử lý số lượng lớn đơn hàng.
