# Phân tích lỗi: màn hình "Đơn ưu tiên" của khách VIP

## 1. Chạy tay find_phone(vip, "0988888888")

List VIP:

`["0901112233", "0912345678", "0938765432", "0977001122"]`

Mã cũ khởi tạo `lo = 0`, `hi = len(phones) = 4`.

| Vòng | lo | hi | mid | phones[mid] | Quyết định |
|---|---:|---:|---:|---|---|
| 1 | 0 | 4 | 2 | "0938765432" | Nhỏ hơn số cần tìm, cập nhật `lo = 3` |
| 2 | 3 | 4 | 3 | "0977001122" | Nhỏ hơn số cần tìm, cập nhật `lo = 4` |
| 3 | 4 | 4 | 4 | Không truy cập được | `phones[4]` gây `IndexError` |

## 2. Dòng gây IndexError và câu hỏi soát lỗi

Dòng gây lỗi trực tiếp là:

```python
if phones[mid] == phone:
```

Ở vòng 3, `mid = 4`, trong khi chỉ số hợp lệ của list có 4 phần tử là từ 0 đến 3. Theo ba câu hỏi soát lỗi của Lesson 03, câu hỏi kiểm tra `lo`, `hi`, `mid` có còn nằm trong phạm vi từ `0` đến `len(phones) - 1` hay không có câu trả lời **Không**, bắt đầu từ vòng 3. Nguyên nhân là `hi` được gán bằng `len(phones)` thay vì `len(phones) - 1`.

Tra số đã có trong list thường không lỗi vì thuật toán tìm thấy và trả về ngay ở một vòng trước khi các biên vượt phạm vi. Lỗi xuất hiện rõ khi tìm số lớn hơn mọi phần tử: `lo` tăng đến 4 nhưng vòng lặp vẫn cho chạy vì `hi` đang là 4.

## 3. List rỗng

Với `find_phone([], "0901112233")`, mã cũ có `lo = 0`, `hi = len([]) = 0`. Điều kiện `lo <= hi` đúng, nên tính `mid = 0` rồi truy cập `phones[0]`. List rỗng không có phần tử nào, vì vậy phát sinh `IndexError`.

Nếu khởi tạo đúng `hi = len(phones) - 1`, list rỗng có `hi = -1`. Điều kiện `0 <= -1` sai ngay từ đầu, hàm trả về `None` mà không truy cập phần tử.

## 4. Kịch bản sau khi sửa dòng khởi tạo

Nếu chỉ sửa `hi = len(phones) - 1` nhưng chưa sửa điều kiện trong `priority_orders`, kết quả danh sách ưu tiên là:

```python
["GH10052", "GH10088"]
```

Đơn `GH10021` bị thiếu vì số điện thoại của khách nằm ở vị trí 0. Hai đơn còn lại của khách VIP ở vị trí 3 và 1 vẫn được thêm vào kết quả.

## 5. Lỗi làm mất khách ở vị trí 0

Dòng gây lỗi là:

```python
if find_phone(vip_phones, phone):
```

Khi tìm thấy `"0901112233"`, hàm `find_phone` trả về chỉ số `0`. Trong Python, số 0 được xem là giá trị sai (falsy), nên nhánh `if` không chạy và mã đơn không được thêm vào kết quả. Đây là lỗi kiểm tra giá trị trả về, không phải lỗi tìm kiếm nhị phân.

## 6. Điều kiện đúng

Sửa thành:

```python
if find_phone(vip_phones, phone) is not None:
```

Điều kiện này chỉ loại trường hợp không tìm thấy (`None`), còn chỉ số 0 và mọi chỉ số hợp lệ khác đều được chấp nhận.

Không dùng `if find_phone(...) >= 0` vì khi không tìm thấy, hàm trả về `None`. So sánh `None >= 0` gây `TypeError`, thay vì cho kết quả đúng/sai.

## 7. Độ phức tạp

Gọi m là số đơn hàng và n là số điện thoại VIP.

- Mỗi lần gọi `find_phone` dùng tìm kiếm nhị phân trên list đã sắp xếp, có thời gian `O(log n)`.
- `priority_orders` duyệt m đơn, mỗi đơn tìm kiếm một lần, nên thời gian tổng là `O(m log n)`.
- Nếu dùng tìm kiếm tuần tự cho mỗi đơn, mỗi lần tìm có thể cần `O(n)`, nên tổng thời gian là `O(mn)`.
- Danh sách kết quả có thể chứa tối đa m mã đơn, nên bộ nhớ phụ cho kết quả là `O(m)`. Bản thân tìm kiếm nhị phân dùng `O(1)` bộ nhớ phụ.

## 8. Bộ dữ liệu thử

Dùng list VIP chuẩn:

`["0901112233", "0912345678", "0938765432", "0977001122"]`

| Trường hợp | Dữ liệu thử | Kết quả mong đợi | Kết quả thực tế sau sửa |
|---|---|---|---|
| List VIP rỗng | `find_phone([], "0901112233")` | `None` | `None` |
| Số nhỏ hơn mọi số VIP | `find_phone(VIP, "0800000000")` | `None` | `None` |
| Số lớn hơn mọi số VIP | `find_phone(VIP, "0999999999")` | `None` | `None` |
| Số ở vị trí 0 | `find_phone(VIP, "0901112233")` | `0` | `0` |
| Số ở vị trí cuối | `find_phone(VIP, "0977001122")` | `3` | `3` |

Kết quả chạy kịch bản chính sau khi sửa:

```text
Đơn ưu tiên: ['GH10021', 'GH10052', 'GH10088']
Tra 0999999999: None
Ngày chưa có khách VIP: []
```

Các kết quả thực tế trong bảng được xác định bằng cách chạy từng trường hợp với phiên bản đã sửa. Bộ kiểm thử tự động đi kèm có 5 test, bao gồm kịch bản đề bài, list rỗng/ngoài khoảng, vị trí đầu/cuối, list một phần tử và 1.000 số được tạo ngẫu nhiên với seed cố định.
