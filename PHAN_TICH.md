# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

`groups = dict.fromkeys(districts, [])` với `districts = ["Ba Đình", "Cầu Giấy", "Hai Bà Trưng"]`.

| Chuyến | groups sau chuyến |
|---|---|
| (khởi tạo) | `{'Ba Đình': [], 'Cầu Giấy': [], 'Hai Bà Trưng': []}` |
| CX101 / Ba Đình | `{'Ba Đình': ['CX101'], 'Cầu Giấy': ['CX101'], 'Hai Bà Trưng': ['CX101']}` |
| CX102 / Cầu Giấy | `{'Ba Đình': ['CX101', 'CX102'], 'Cầu Giấy': ['CX101', 'CX102'], 'Hai Bà Trưng': ['CX101', 'CX102']}` |
| CX103 / Ba Đình | `{'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': [...], 'Hai Bà Trưng': [...]}` |
| CX104 / Long Biên | ba quận trên giữ `['CX101', 'CX102', 'CX103']`; thêm `'Khác': ['CX104']` |
| CX105 / Cầu Giấy | ba quận trên thành `['CX101', 'CX102', 'CX103', 'CX105']`; `'Khác': ['CX104']` |
| CX106 / Ba Đình | ba quận trên thành `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`; `'Khác': ['CX104']` |
| CX107 / Gia Lâm | ba quận trên không đổi; `'Khác'` bị ghi đè thành `['CX107']` |

Số đối tượng list khác nhau trong `groups` lúc cuối: **2**. Một list dùng chung cho ba quận, và một list cho `"Khác"` (mỗi lần ghi đè `"Khác"` lại tạo list mới, list cũ bị bỏ).

Kiểm chứng bằng `id(...)` (chạy trên Python của máy):

```plaintext
Sau CX101: {'Ba Đình': 2684420799872, 'Cầu Giấy': 2684420799872, 'Hai Bà Trưng': 2684420799872}
Sau CX104: {'Ba Đình': 2684420799872, 'Cầu Giấy': 2684420799872, 'Hai Bà Trưng': 2684420799872, 'Khác': 2684420796032}
Sau CX107: {'Ba Đình': 2684420799872, 'Cầu Giấy': 2684420799872, 'Hai Bà Trưng': 2684420799872, 'Khác': 2684420794624}
```

Ba quận có cùng một `id` -> cùng một list. `id` của `"Khác"` đổi sau CX107 -> list bị thay mới.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` tạo **một** đối tượng list `[]` trước khi gọi hàm. Hàm gán **cùng tham chiếu** đó cho mọi khóa. Mọi `append` qua khóa nào cũng sửa cùng một list.

Khởi tạo lại để mỗi quận có list riêng:

```python
groups = {district: [] for district in districts}
```

Mỗi vòng lặp của dict comprehension tạo một `[]` mới, nên mỗi khóa giữ một list riêng.

## 3. Lỗi của khóa "Khác"

Dòng sai: `groups["Khác"] = [code]` trong nhánh `else`. Dòng này **gán list mới** mỗi lần gặp chuyến ngoài danh sách, nên chuyến trước bị mất, chỉ còn chuyến cuối.

Sửa bằng `setdefault`:

```python
key = district if district in groups else "Khác"
groups.setdefault(key, []).append(code)
```

Hoặc bằng `if` kiểm tra khóa:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách **cùng độ phức tạp**: mỗi chuyến tốn trung bình O(1) cho thao tác dict (`in`, `setdefault` hoặc kiểm tra khóa đều là tra cứu băm trung bình O(1)), tổng O(n). Khác biệt nhỏ: `setdefault(key, [])` tạo một list `[]` mới ở mọi chuyến rồi bỏ đi nếu khóa đã có; cách `if` chỉ tạo list một lần cho `"Khác"`. Cả hai đều không đổi Big-O.

## 4. max(groups, key=len) so sánh gì

`max` duyệt các **khóa** của dict (tên quận). `key=len` gọi `len(khóa)`, tức là **độ dài tên quận**, không phải số chuyến. Muốn đúng phải là `key=lambda d: len(groups[d])`.

Với kịch bản, độ dài tên: `"Ba Đình"` = 7, `"Cầu Giấy"` = 8, `"Hai Bà Trưng"` = 11, `"Khác"` = 4. Lớn nhất là `"Hai Bà Trưng"` (11 ký tự), nên kết quả sai là Hai Bà Trưng dù quận này không có chuyến nào.

Viết lại `busiest` bằng vòng lặp, đúng quy tắc "bằng nhau thì lấy quận đứng trước":

```python
def busiest(groups):
    best = None
    for district, codes in groups.items():
        if best is None or len(codes) > len(groups[best]):
            best = district
    return best
```

So sánh **chặt** `>`: khi bằng số chuyến thì không cập nhật, nên quận đứng trước được giữ. `groups` rỗng thì `best` vẫn là `None`.

## 5. Quy tắc khi bằng nhau

Nếu đổi `>` thành `>=`, khi hai quận bằng số chuyến thì quận **đứng sau** được chọn (vì mỗi lần bằng sẽ cập nhật `best`). Ví dụ `{"Ba Đình": ["A"], "Cầu Giấy": ["B"]}` cho `Ba Đình` với `>`, cho `Cầu Giấy` với `>=`.

Đặc tả cần quy tắc rõ ràng vì khi bằng nhau có nhiều quận cùng "đông nhất". Kết quả phụ thuộc thứ tự duyệt và phép so sánh. Không có quy tắc thì hai bản cài đặt khác nhau cho hai kết quả khác nhau, và không viết được test ổn định. Quy tắc "lấy quận đứng trước" làm kết quả tất định (deterministic), theo thứ tự khóa của dict.

## 6. Độ phức tạp

Với n chuyến và k quận theo dõi:

- Khởi tạo dict k khóa: O(k).
- Mỗi chuyến: `district in groups` trung bình O(1), `setdefault` + `append` trung bình O(1).
- Tổng: **O(n + k)** thời gian (trung bình), O(n + k) bộ nhớ (n mã chuyến và k list).

`district in groups` là tra cứu **băm trên dict**, trung bình O(1) (xấu nhất O(k) khi va chạm băm). Không kiểm tra `district in districts` vì `districts` là **list**: `in` trên list là quét tuyến tính O(k) mỗi chuyến, tổng O(n·k). Kiểm tra trên `groups` vừa nhanh hơn, vừa cho biết ngay khóa đã tồn tại để append. Lưu ý: `districts` còn có thể trùng tên quận; dict tự gộp khóa trùng và giữ vị trí lần đầu.

## 7. Thứ tự khóa

Dict trả về (Python 3.7+ giữ thứ tự chèn) có thứ tự:

1. Các quận trong `districts`, đúng thứ tự của `districts` (kể cả quận chưa có chuyến). Khóa trùng thì giữ vị trí lần đầu.
2. `"Khác"` ở cuối, **chỉ khi** có ít nhất một chuyến ngoài danh sách.

Vì sao `"Khác"` luôn đứng cuối mà không cần sắp xếp: `"Khác"` chỉ được thêm vào dict qua `setdefault` ở lần đầu gặp chuyến ngoài danh sách, tức là **sau** khi dict đã có đủ các khóa của `districts`. Dict giữ thứ tự chèn, nên khóa thêm sau cùng nằm cuối. Không có chuyến ngoài danh sách thì `"Khác"` không được thêm, đúng đặc tả.

## 8. Bộ dữ liệu thử

Năm bộ dữ liệu thử:

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: `group_by_district([], ["Ba Đình", "Cầu Giấy"])` | `{"Ba Đình": [], "Cầu Giấy": []}`; `busiest` -> `"Ba Đình"` (bằng 0 chuyến, lấy quận đầu) | `{"Ba Đình": [], "Cầu Giấy": []}`, `"Ba Đình"` |
| Mọi chuyến ngoài danh sách: `group_by_district([("CX1", "Long Biên"), ("CX2", "Gia Lâm")], ["Ba Đình"])` | `{"Ba Đình": [], "Khác": ["CX1", "CX2"]}`; `busiest` -> `"Khác"` | đúng |
| Danh sách quận rỗng: `group_by_district([("CX1", "Long Biên"), ("CX2", "Gia Lâm")], [])` | `{"Khác": ["CX1", "CX2"]}`; `group_by_district([], [])` -> `{}`; `busiest({})` -> `None` | đúng |
| Hai quận bằng số chuyến: `group_by_district([("CX1", "Ba Đình"), ("CX2", "Cầu Giấy")], ["Ba Đình", "Cầu Giấy"])` | `{"Ba Đình": ["CX1"], "Cầu Giấy": ["CX2"]}`; `busiest` -> `"Ba Đình"` (đứng trước) | đúng |
| Quận tên dài nhất nhưng ít chuyến nhất: `group_by_district([("CX1", "Bắc Từ Liêm"), ("CX2", "Tây Hồ"), ("CX3", "Tây Hồ")], ["Bắc Từ Liêm", "Tây Hồ"])` | `{"Bắc Từ Liêm": ["CX1"], "Tây Hồ": ["CX2", "CX3"]}`; `busiest` -> `"Tây Hồ"` | đúng |

Ghi chú bộ 1: mọi quận đều 0 chuyến. Theo quy tắc "bằng nhau lấy quận đứng trước", `busiest` trả quận đầu tiên trong dict (`"Ba Đình"`). Đây là hệ quả trực tiếp của đặc tả (tương tự test `busiest({"Tây Hồ": ["A"], "Hoàn Kiếm": ["B"], "Bắc Từ Liêm": []}) == "Tây Hồ"`).
