# PHÂN TÍCH – DescriptionEditor

## 1. Phân tích mã cũ

Ký hiệu `P` = `parts`, `U` = `undo_stack`, `R` = `redo_stack`. Trạng thái được ghi sau từng thao tác:

| Thao tác | P | U | R |
|---|---|---|---|
| Ban đầu | `[]` | `[]` | `[]` |
| `write("Tai nghe")` | `[Tai nghe]` | `[Tai nghe]` | `[]` |
| `write("không dây")` | `[Tai nghe, không dây]` | `[Tai nghe, không dây]` | `[]` |
| `write("chống ồn")` | `[Tai nghe, không dây, chống ồn]` | `[Tai nghe, không dây, chống ồn]` | `[]` |
| `undo()` | `[Tai nghe, không dây]` | `[Tai nghe, không dây]` | `[chống ồn]` |
| `redo()` cũ | `[Tai nghe, không dây, chống ồn]` | `[Tai nghe, không dây]` | `[]` |
| `undo()` lần nữa | `[Tai nghe, không dây]` | `[Tai nghe]` | `[chống ồn, không dây]` |
| `write("pin 30 giờ")` | `[Tai nghe, không dây, pin 30 giờ]` | `[Tai nghe, pin 30 giờ]` | `[chống ồn, không dây]` |
| `redo()` cũ | `[Tai nghe, không dây, pin 30 giờ, không dây]` | `[Tai nghe, pin 30 giờ]` | `[chống ồn]` |
| `undo()` | `[Tai nghe, không dây, pin 30 giờ]` | `[Tai nghe, pin 30 giờ]` | `[chống ồn, không dây]` |
| `undo()` | `[Tai nghe, không dây]` | `[Tai nghe]` | `[chống ồn, không dây, pin 30 giờ]` |
| `undo()` | `[Tai nghe]` | `[]` | `[chống ồn, không dây, pin 30 giờ, Tai nghe]` |
| `undo()` tiếp theo | Không đổi | `[]` | Không đổi |

Lưu ý: `undo()` cũ thực tế sẽ phát sinh `IndexError` ở lần `pop()` tiếp theo sau khi `undo_stack` rỗng. Mô tả lỗi trong đề nói lỗi xuất hiện ở bước “làm lại rồi hoàn tác”, nhưng với đúng mã nguồn và đúng kịch bản đã cho, bước đó **không** gây lỗi: `undo_stack` vẫn còn `["Tai nghe"]`. Lỗi chỉ xảy ra khi vòng lặp hoàn tác tiếp tục gọi `pop()` sau khi stack đã hết. Ngoài ra, do `redo()` cũ không đẩy phần tử trở lại `undo_stack`, hai stack bị lệch so với `parts`; `undo()` có thể lấy một cụm nhưng lại xóa cụm cuối khác.

## 2. Sửa `redo()`

Khi làm lại, lấy phần tử trên cùng của `redo_stack`, thêm vào cuối `parts`, đồng thời đẩy chính phần tử đó về `undo_stack`:

```python
if self.redo_stack:
    part = self.redo_stack.pop()
    self.parts.append(part)
    self.undo_stack.append(part)
```

Kiểm tra “viết A, B; hoàn tác; làm lại; hoàn tác”:

- Viết A, B: `P=[A, B]`, `U=[A, B]`, `R=[]`.
- Hoàn tác: `P=[A]`, `U=[A]`, `R=[B]`.
- Làm lại: `P=[A, B]`, `U=[A, B]`, `R=[]`.
- Hoàn tác: `P=[A]`, `U=[A]`, `R=[B]`.

Kết quả cuối là `A`, đúng.

## 3. Sửa `write()`

Với mã đã sửa `redo()`, chạy “viết A, B; hoàn tác; viết X; làm lại”:

- Sau khi viết A, B: `P=[A, B]`, `U=[A, B]`, `R=[]`.
- Hoàn tác: `P=[A]`, `U=[A]`, `R=[B]`.
- Viết X nếu không xóa redo: `P=[A, X]`, `U=[A, X]`, `R=[B]`.
- Làm lại sẽ tạo `P=[A, X, B]`, sai vì B thuộc nhánh nội dung cũ đã bị thay thế.

Vì vậy, mỗi lần `write(part)` phải gọi `self.redo_stack.clear()` để xóa lịch sử làm lại cũ.

## 4. Sửa `undo()` và `redo()` khi stack rỗng

Chỉ thực hiện thao tác khi stack tương ứng còn phần tử:

```python
def undo(self):
    if self.undo_stack:
        part = self.undo_stack.pop()
        self.parts.pop()
        self.redo_stack.append(part)
```

`redo()` cũng kiểm tra `if self.redo_stack:`. Không nên dùng `try/except` bao quanh toàn bộ hàm vì cách đó che khuất các lỗi không liên quan đến stack rỗng (ví dụ lỗi logic khiến `parts` và `undo_stack` lệch nhau). Kiểm tra điều kiện trước khi `pop()` rõ ràng và chỉ xử lý đúng trường hợp dự kiến.

## 5. Độ phức tạp Big-O

Với n là số cụm từ:

| Phương thức | Độ phức tạp | Giải thích |
|---|---|---|
| `write()` | O(1) trung bình | Thêm cuối list, thêm stack và xóa redo stack. `clear()` xóa các phần tử redo hiện có; xét chặt chẽ, chi phí clear là O(r), với r là số phần tử trong redo stack. |
| `undo()` | O(1) | Pop ở cuối hai list và append vào stack còn lại. |
| `redo()` | O(1) | Pop ở cuối redo stack, append vào parts và undo stack. |
| `text()` | O(n) | Nối n cụm thành một chuỗi mới. |

Ghi chú: nếu tính chính xác cả thao tác `redo_stack.clear()`, `write()` có chi phí O(r), tối đa O(n); phần thêm phần tử là O(1) trung bình.

## 6. Bốn bộ dữ liệu kiểm thử

1. **Hoàn tác khi chưa viết:** tạo editor mới, gọi `undo()`. Mong đợi `text() == ""`, không có lỗi.
2. **Làm lại khi chưa hoàn tác:** viết `A`, gọi `redo()`. Mong đợi `text() == "A"`, không có lỗi.
3. **Hoàn tác hết rồi làm lại hết:** viết `A`, `B`; gọi `undo()` hai lần rồi gọi `redo()` hai lần. Mong đợi sau hoàn tác `text() == ""`; sau làm lại `text() == "A B"`.
4. **Viết mới xen giữa:** viết `A`, `B`; `undo()`; viết `X`; gọi `redo()`. Mong đợi `text() == "A X"`, B không xuất hiện lại.

## 7. Vì sao dùng hai stack thay vì một queue?

Hoàn tác phải gỡ thao tác mới nhất trước, tức thao tác vào sau được lấy ra trước (LIFO). Stack phù hợp trực tiếp với quy tắc này. Queue hoạt động theo FIFO (vào trước, ra trước), nên sẽ lấy thao tác cũ nhất trước và không đúng thứ tự hoàn tác. Hai stack tách riêng lịch sử hoàn tác và lịch sử làm lại.
