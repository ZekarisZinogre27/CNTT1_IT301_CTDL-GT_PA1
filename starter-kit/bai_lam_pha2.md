# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:*Trần Bảo Hưng*
- **Lớp:*CNTT1*
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):*Claude*
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
FF                                                                       [100%]
=================================== FAILURES ===================================
_________________________ test_roi_don_giat_cuoi_hang __________________________
 
    def test_roi_don_giat_cuoi_hang():
        # HOAN_THIEN
        q = LinkedQueue()
        for ma in ["DG-111", "DG-222", "DG-333"]:
            q.enqueue(ma)
        assert q.roi_hang("DG-333") is True
>       assert q.to_list() == ["DG-111", "DG-222"]
E       AssertionError: assert [] == ['DG-111', 'DG-222']
E         
E         Right contains 2 more items, first extra item: 'DG-111'
E         Use -v to get more diff
 
test_roi_hang.py:14: AssertionError
__________________________ test_roi_don_giat_dau_hang __________________________
 
    def test_roi_don_giat_dau_hang():
        # HOAN_THIEN
        q = LinkedQueue()
        for ma in ["DG-111", "DG-222", "DG-333"]:
            q.enqueue(ma)
>       assert q.roi_hang("DG-111") is True
E       AssertionError: assert False is True
E        +  where False = roi_hang('DG-111')
E        +    where roi_hang = <hang_doi.LinkedQueue object at 0x7ff78138f6e0>.roi_hang
 
test_roi_hang.py:25: AssertionError
=========================== short test summary info ============================
FAILED test_roi_hang.py::test_roi_don_giat_cuoi_hang - AssertionError: assert...
FAILED test_roi_hang.py::test_roi_don_giat_dau_hang - AssertionError: assert ...
2 failed in 0.01s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("DG-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có DG-111, đơn giặt đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng DG-111, DG-222, DG-333; đơn giặt cuối rời hàng, sau đó thêm DG-444
   roi_hang trả True; to_list() = []; size() = 2; head is None: True; tail is None: True
   Sau khi thêm DG-444: to_list() = ['DG-444']; size() = 3; head is None: False; tail is None: True
TH4. Hàng DG-111, DG-222; gọi roi_hang("DG-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['DG-222']; size() = 2; head is None: False; tail is None: True

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | |
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng | Đúng | |
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới | Sai | Thêm 3 đơn chỉ còn đơn cuối, size() vẫn là 3 nên sau khi rời hàng: to_list() rỗng nhưng size() = 2. Do enqueue gán self.tail sai chỗ. |
| TH4. Mã đơn giặt không có trong hàng | Sai | Hàng chỉ còn DG-222 (mất DG-111), size() = 2. Cùng lỗi enqueue. |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Xấu nhất phải duyệt cả n node, khi đơn ở cuối hàng hoặc không có. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ đổi vài tham chiếu (next, head, tail) và giảm size. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không, cả roi_hang vẫn là O(n) vì vẫn phải duyệt tuần tự để tìm node theo value. Danh sách liên kết đôi chỉ giúp không cần giữ biến node đứng trước, còn bước gỡ vốn đã là O(1).
