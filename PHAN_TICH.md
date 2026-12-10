# Phân tích và thiết kế: quầy thu ngân Co.opmart

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| `make_store()` | Không | Tạo cửa hàng mẫu gồm hai quầy với các khách đã có sẵn | Không |
| Xem hai quầy | Không | In danh sách khách của quầy 1 và quầy 2 | Quầy rỗng: in `None` |
| Khách vào quầy | Số quầy (`int`) | Cấp số tiếp theo và thêm khách vào cuối quầy | Quầy không phải 1 hoặc 2: `Lỗi: Quầy phải là 1 hoặc 2` |
| Đóng quầy 2 – `merge_v1` | Hai đối tượng `Lane` | Chuyển toàn bộ khách quầy 2 sang đúng vị trí trong quầy 1 | Quầy 2 rỗng hoặc một trong hai quầy rỗng: vẫn gộp đúng |
| Đóng quầy 2 – `merge_v2` | Hai đối tượng `Lane` | Cho kết quả giống `merge_v1` | Không tạo node mới, không làm mất node |
| Phục vụ khách | Số quầy (`int`) | Xóa khách đầu hàng và trả về số thứ tự | Quầy sai: báo lỗi; quầy rỗng: thông báo không có khách |
| Đo hai giải pháp | Không | In thời gian chạy của hai giải pháp với 500, 1.000, 2.000 khách mỗi quầy | Không làm thay đổi dữ liệu của cửa hàng đang sử dụng |
| Thoát | Không | In thông báo thoát và kết thúc chương trình | Không |
| Menu chính | Lựa chọn (`str` hoặc `int`) | Thực hiện chức năng tương ứng | Lựa chọn không hợp lệ: thông báo lỗi và hiển thị lại menu |
| Menu phụ đóng quầy | Lựa chọn giải pháp (`str` hoặc `int`) | Chạy giải pháp được chọn và in số khách đã chuyển | Lựa chọn sai: thông báo lỗi, không làm chương trình dừng |

## 2. Luồng chương trình

1. Khởi tạo cửa hàng bằng make_store().
2. Hiển thị menu chính.
3. Nhận lựa chọn của người dùng.
4. Xử lý theo chức năng:
   - Chức năng 1: Hiển thị danh sách khách ở hai quầy.
   - Chức năng 2: Nhập số quầy, kiểm tra hợp lệ và cấp số thứ tự tiếp theo.
   - Chức năng 3: Hiển thị menu phụ, chọn merge_v1 hoặc merge_v2, thực hiện gộp và thông báo số khách đã chuyển.
   - Chức năng 4: Chọn quầy và phục vụ khách đầu tiên.
   - Chức năng 5: Tạo dữ liệu kiểm thử riêng, đo thời gian của hai giải pháp với các kích thước khác nhau.
   - Chức năng 6: Kết thúc chương trình.
5. Nếu nhập sai, thông báo lỗi và quay lại menu tương ứng.
6. Lặp lại cho đến khi người dùng chọn thoát.

## 3. Hai giải pháp

### Giải pháp 1

**Ý tưởng:**
- Lần lượt lấy node đầu tiên của quầy 2.
- Tìm vị trí thích hợp trong quầy 1.
- Chèn node vào đúng vị trí theo số thứ tự tăng dần.
- Lặp lại cho đến khi quầy 2 rỗng.

**Cách hoạt động của con trỏ:**

1. Lấy node 103 khỏi đầu quầy 2.
2. Duyệt quầy 1 từ head để tìm node đứng trước 103.
3. Nối 103 vào giữa 101 và 104.
4. Tiếp tục với 106, 107, 108, 110.
5. Cập nhật head, tail khi cần thiết.

**Độ phức tạp:**

Gọi:
- n: số khách ở quầy 1.
- m: số khách ở quầy 2.
Mỗi node quầy 2 có thể phải duyệt qua tối đa n node quầy 1.
- Số node phải đi qua: tối đa m * n.
- Thời gian: O(nm).
- Bộ nhớ phụ: O(1).

### Giải pháp 2

**Ý tưởng:**

- Thay vì lấy từng node quầy 2 rồi tìm vị trí trong quầy 1, ta duyệt đồng thời hai danh sách đã được sắp xếp.

**Sử dụng ba con trỏ:**

- current_1: node đang xét ở quầy 1.
- current_2: node đang xét ở quầy 2.
- tail: node cuối cùng của danh sách kết quả.

**Các bước thực hiện:**

1. Xử lý trường hợp quầy 1 hoặc quầy 2 rỗng.
2. So sánh hai node hiện tại.
3. Chọn node có số thứ tự nhỏ hơn.
4. Nối node được chọn vào cuối danh sách kết quả.
5. Di chuyển con trỏ của danh sách vừa lấy node.
6. Khi một danh sách hết, nối toàn bộ phần còn lại của danh sách kia.
7. Cập nhật head, tail của quầy 1.
8. Đặt head, tail quầy 2 bằng None.

**Độ phức tạp:**

- Mỗi node chỉ được duyệt và chuyển đúng một lần.
- Tổng số node phải đi qua: n+m.
- Thời gian: O(n+m).
- Bộ nhớ phụ: O(1).

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O) | O(nm) | O(n+m) |
| Bộ nhớ phụ | O(1) | O(1) |
| Độ dễ đọc | Dễ hiểu vì chèn từng node | Cần hiểu cách duyệt đồng thời hai danh sách |
| Dễ bảo trì | Dễ kiểm tra từng thao tác chèn | Cần quản lý nhiều con trỏ và cập nhật `head`, `tail` |
| Phù hợp ngày đông khách | Không phù hợp vì phải tìm vị trí nhiều lần | Phù hợp vì mỗi node chỉ được xử lý một lần |

Phiên bản Python, máy đo: 3.12.10 - Windows-11-10.0.26300-SP0

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 500 | 27.55 | 0.11 |
| 1.000 | 151.88 | 0.21 |
| 2.000 | 344.32 | 0.45 |

Em lựa chọn giải pháp 2 – Gộp hai danh sách bằng hai con trỏ.

Lý do:
- Hai quầy đã được sắp xếp theo số thứ tự nên có thể gộp trực tiếp.
- Mỗi node chỉ cần duyệt một lần, giảm thời gian xử lý.
- Không cần tạo node mới hoặc sử dụng danh sách phụ.
- Chỉ sử dụng bộ nhớ phụ O(1).
- Phù hợp với tình huống siêu thị đông khách, đặc biệt khi mỗi quầy có hàng chục nghìn đến hàng trăm nghìn khách.