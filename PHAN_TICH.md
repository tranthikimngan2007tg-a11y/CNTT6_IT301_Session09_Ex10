# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Phân tích Input/Output

`find_tags(text)` nhận một chuỗi `str`, trả về danh sách các tuple `(vị_trí, chuỗi_thẻ)` theo thứ tự xuất hiện. Vị trí là chỉ số của dấu `<`. Hàm có sẵn chỉ nhận dạng tên thẻ gồm chữ cái; dấu `<` trong văn bản thường như `Giá < 100k` không được tính là thẻ.

| Hàm | Đầu vào | Kết quả khi hợp lệ | Kết quả khi có lỗi / edge case |
|---|---|---|---|
| `check_tags(text)` | `text: str` | `None`, kể cả chuỗi rỗng, không có thẻ, thẻ tự đóng, hoặc thẻ hoa/thường khớp nhau | Thẻ đóng khi stack rỗng: `Thẻ </u> ở vị trí 12 không có thẻ mở`. Thẻ đóng không khớp đỉnh stack: `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8`. Hết chuỗi còn thẻ mở: `Thẻ <i> ở vị trí 8 chưa đóng`. Thông tin thẻ đóng giữ nguyên dạng trong đầu vào; tên thẻ mở trong lỗi được chuyển thành chữ thường. |
| `review_message(text)` | `text: str` | Chuỗi `Hợp lệ (N thẻ).`; N đếm tất cả thẻ nhận dạng được, bao gồm thẻ tự đóng | Chuỗi `Từ chối: ` nối với thông báo lỗi đầu tiên do `check_tags` trả về. |

`<B>Hàng</b>` hợp lệ do tên được so sánh không phân biệt hoa thường. `<br/>` được tính trong N nhưng không cần thẻ đóng. Khi `<ul><li>Màu đen<li>Màu trắng</ul>` gặp thẻ đóng `</ul>`, đỉnh stack vẫn là `<li>`, nên báo lỗi không khớp ngay tại `</ul>`.

## 2. Thiết kế giải pháp và trace stack

Duyệt các thẻ do `find_tags` trả về theo thứ tự. Stack lưu mỗi thẻ mở dưới dạng `(tên_thẻ_chữ_thường, vị_trí_mở)`. Thẻ tự đóng không đưa vào stack. Với thẻ đóng, nếu stack rỗng thì đó là thẻ đóng không có thẻ mở; nếu tên khác đỉnh stack thì đó là lỗi lồng sai; nếu khớp thì lấy phần tử đỉnh ra. Sau khi duyệt hết, nếu stack chưa rỗng thì thẻ trên đỉnh là thẻ mở sau cùng chưa đóng.

Trace với `<b>Giảm <i>50%</b></i>`:

| Thẻ (vị trí) | Hành động | Stack sau hành động (đáy → đỉnh) |
|---|---|---|
| `<b>` (0) | Đẩy `("b", 0)` | `<b>`@0 |
| `<i>` (8) | Đẩy `("i", 8)` | `<b>`@0, `<i>`@8 |
| `</b>` (14) | So với đỉnh `<i>`; tên không khớp, dừng và báo lỗi | `<b>`@0, `<i>`@8 |

Kết quả: `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8`.

## 3. So sánh với kiểm tra dấu ngoặc

| Lỗi kiểu dấu ngoặc | Lỗi thẻ HTML tương ứng | Thông báo |
|---|---|---|
| Đóng khi không có dấu mở tương ứng (stack rỗng) | Thẻ đóng không có thẻ mở | `Thẻ </...> ở vị trí X không có thẻ mở` |
| Đóng sai loại so với dấu mở trên đỉnh stack | Thẻ đóng không khớp với thẻ mở gần nhất chưa đóng | `Thẻ </...> ở vị trí X không khớp với <...> ở vị trí Y` |
| Còn dấu mở trong stack khi hết dữ liệu | Còn thẻ mở chưa đóng khi hết mô tả | `Thẻ <...> ở vị trí Y chưa đóng` |

## 4. Vì sao báo thẻ mở sau cùng

Stack vận hành theo LIFO: thẻ mở mới nhất phải được đóng trước để giữ đúng thứ tự lồng nhau. Nếu hết chuỗi mà còn nhiều thẻ mở, phần tử trên đỉnh là thẻ gần nhất chưa được đóng. Đây cũng là thẻ mà người viết cần xử lý trước; báo thẻ ngoài cùng sẽ che lỗi lồng gần nhất. Ví dụ `<b>Hàng <i>mới` báo `<i>` ở vị trí 8.

## 5. Vì sao chỉ đếm từng loại thẻ là sai

Phản ví dụ `<b><i></b></i>` có đúng một thẻ mở và một thẻ đóng cho mỗi loại `b` và `i`. Cách đếm riêng từng tên sẽ kết luận cân bằng, nhưng thứ tự lồng sai: khi gặp `</b>`, thẻ trên cùng chưa đóng là `<i>`. Stack phát hiện được lỗi này còn phép đếm không giữ thông tin thứ tự.

## 6. Nếu thẻ có thêm thuộc tính

Phần nhận diện và phân tích chuỗi thẻ cần thay đổi: `find_tags` hiện tại chỉ chấp nhận tên chữ cái theo mẫu `<ten>`/`</ten>`/`<ten/>`, nên cần cập nhật bộ nhận diện để tách chính xác tên thẻ khỏi thuộc tính, dấu nháy và khoảng trắng (ví dụ `<a href="...">`). Nếu muốn giữ nguyên hợp đồng hiện có, có thể thêm bộ tách/phân tích mới hoặc cập nhật `find_tags` cùng các test liên quan.

Phần stack và thuật toán ghép cặp giữ nguyên về nguyên tắc: vẫn lưu tên thẻ đã chuẩn hóa và vị trí; thuộc tính không ảnh hưởng việc so khớp tên mở/đóng. Thẻ tự đóng vẫn được nhận diện và bỏ qua stack. Cách tạo chuỗi hiển thị lỗi có thể cần giữ chuỗi thẻ gốc nếu yêu cầu mới muốn đưa thuộc tính vào thông báo.

## 7. Bộ dữ liệu thử

Các kết quả thực tế dưới đây là kết quả từ `review_message` sau khi chạy chương trình; các dòng lỗi dùng đúng vị trí tính từ 0.

| Input | Kết quả mong đợi | Kết quả chạy thực tế |
|---|---|---|
| `<b>Tai nghe</b><br/>` | `Hợp lệ (3 thẻ).` | `Hợp lệ (3 thẻ).` |
| `<b>Giảm <i>50%</b></i>` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| `Giá < 100k, </u>bảo hành` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` |
| `<b>Hàng <i>mới` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` |
| `<B>Hàng</b><br/>` | `Hợp lệ (3 thẻ).` | `Hợp lệ (3 thẻ).` |
| `<ul><li>Màu đen<li>Màu trắng</ul>` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` |
| `<b>` lặp 20.000 lần + `x` + `</b>` lặp 20.000 lần | `Hợp lệ (40000 thẻ).` | `Hợp lệ (40000 thẻ).` |

Bộ dữ liệu bao phủ đủ năm bẫy: lồng sai thứ tự, thẻ đóng thừa, thẻ chưa đóng, tự đóng/không phân biệt hoa thường, và độ sâu 20.000 không dùng đệ quy.

## 8. Độ phức tạp

Gọi `n` là độ dài mô tả và `t` là số thẻ tìm được. Thao tác stack trong `check_tags` là `O(t)` tổng cộng; mỗi thẻ được thêm/bỏ tối đa một lần. Với `find_tags` hiện có, mỗi dấu `<` có thể tìm tiếp dấu `>` trên phần hậu tố còn lại. Vì vậy đầu vào bệnh lý có nhiều dấu `<` nhưng không có `>` có thể khiến các lần tìm quét các hậu tố chồng lặp và tốn `O(n²)` trong trường hợp xấu nhất. Tổng thời gian của `check_tags` do đó là `O(n² + t)` trường hợp xấu nhất (thường là `O(n + t)` nếu việc tìm dấu `>` không lặp quét các hậu tố lớn). `review_message` có thể gọi `find_tags` thêm một lần để đếm, nhưng cùng bậc thời gian. Stack phụ chiếm `O(t)`; tính cả danh sách thẻ và chuỗi thẻ mà `find_tags` tạo ra, bộ nhớ phụ là `O(n + t)`, tức `O(n)` vì `t ≤ n`. Không dùng đệ quy, do đó xử lý được 20.000 thẻ lồng mà không phụ thuộc giới hạn độ sâu lời gọi.
