
# PHÂN TÍCH BÀI 2: LỖI GHÉP HAI PHÒNG VỪA ĐÚNG NGÂN SÁCH TRÊN iVIVU

## 1. Phân tích lỗi mã nguồn ban đầu

### 1.1. Chạy tay với ngân sách 1040

Dữ liệu:

```python
prices = [450, 520, 610, 700, 780, 890, 950]
budget = 1040
```

Ban đầu:
- lo = 0
- hi = 6
- steps = 0

Bảng chạy từng vòng:

| Vòng | lo | hi | Tổng hai giá | steps | Quyết định |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 450 + 950 = 1400 | 0 | Tổng lớn hơn, hi giảm |
| 2 | 0 | 5 | 450 + 890 = 1340 | 1 | Tổng lớn hơn, hi giảm |
| 3 | 0 | 4 | 450 + 780 = 1230 | 2 | Tổng lớn hơn, hi giảm |
| 4 | 0 | 3 | 450 + 700 = 1150 | 3 | Tổng lớn hơn, hi giảm |
| 5 | 0 | 2 | 450 + 610 = 1060 | 4 | Tổng lớn hơn, hi giảm |
| 6 | 0 | 1 | 450 + 520 = 970 | 5 | Tổng nhỏ hơn, lo tăng |
| 7 | 1 | 1 | 520 + 520 = 1040 | 6 | Tìm thấy, return |

Vòng 7 đáng lẽ không được chạy vì lo == hi.

Hai con trỏ đã gặp nhau, cùng trỏ đến phòng có giá 520. Chương trình lại lấy một phòng cộng với chính nó, dẫn đến kết quả sai.

### 1.2. Dòng code gây lỗi ghép một phòng với chính nó

Dòng code sai:

```python
while lo <= hi:
```

Điều kiện này cho phép vòng lặp tiếp tục khi lo == hi.

Lỗi trái với bước B2 của giải thuật: Khi hai con trỏ đã gặp nhau thì phải báo không có cặp phòng nào.

Cách sửa:

```python
while lo < hi:
```

Ngân sách 1310 không lộ ra lỗi này vì thuật toán tìm thấy cặp phòng tại vị trí (2, 3) trước khi hai con trỏ gặp nhau.

### 1.3. Dòng code làm thiếu số bước khi tìm thấy

Đoạn code cũ:

```python
if total == budget:
    return (lo, hi), steps

steps += 1
```

Khi tìm thấy cặp phòng, chương trình thực hiện return ngay nên không chạy lệnh steps += 1.

Do đó số bước bị thiếu một lần tính tổng.

Lỗi trái với yêu cầu đếm tất cả lần tính tổng, kể cả lần tìm thấy.

Cách sửa:

```python
total = prices[lo] + prices[hi]
steps += 1

if total == budget:
    return (lo, hi), steps
```

### 1.4. Vì sao trường hợp không có cặp lại thừa một bước?

Với danh sách 7 phòng, số bước tối đa đúng là:

```python
7 - 1 = 6
```

Mỗi vòng lặp dịch một con trỏ một vị trí.

Khi lo == hi, hai con trỏ đã gặp nhau và không còn đủ hai phòng khác nhau.

Tuy nhiên, code cũ sử dụng điều kiện lo <= hi nên vẫn chạy thêm một vòng khi hai con trỏ cùng vị trí.

Vòng lặp này tính tổng một phòng với chính nó, làm số bước tăng thành 7 thay vì 6.

---

## 2. Chạy tay ngân sách 1310 sau khi sửa

Dữ liệu:

```python
prices = [450, 520, 610, 700, 780, 890, 950]
budget = 1310
```

Bảng chạy sáu bước:

| Bước | lo | hi | Tổng | Quyết định |
|---|---:|---:|---:|---|
| 1 | 0 | 6 | 450 + 950 = 1400 | Lớn hơn, hi -= 1 |
| 2 | 0 | 5 | 450 + 890 = 1340 | Lớn hơn, hi -= 1 |
| 3 | 0 | 4 | 450 + 780 = 1230 | Nhỏ hơn, lo += 1 |
| 4 | 1 | 4 | 520 + 780 = 1300 | Nhỏ hơn, lo += 1 |
| 5 | 2 | 4 | 610 + 780 = 1390 | Lớn hơn, hi -= 1 |
| 6 | 2 | 3 | 610 + 700 = 1310 | Bằng ngân sách, tìm thấy |

Kết quả:

```python
((2, 3), 6)
```

Hai phòng có giá 610 và 700, tổng đúng bằng ngân sách 1310.

---

## 3. Phân tích độ phức tạp

### 3.1. Số bước tối đa với 5.000 phòng

Mỗi bước loại một phần tử khỏi phạm vi tìm kiếm.

Số bước tối đa:

```python
n - 1 = 5000 - 1 = 4999
```

Vậy số bước tối đa là 4.999 bước.

### 3.2. So sánh với thuật toán vét cạn

Thuật toán vét cạn kiểm tra tất cả các cặp phòng khác nhau.

Số cặp tối đa:

```python
n * (n - 1) // 2
```

Với 5.000 phòng:

```python
5000 * 4999 // 2 = 12497500
```

So sánh:

- Hai con trỏ: tối đa 4.999 bước.
- Vét cạn: tối đa 12.497.500 cặp.

Hai con trỏ tiết kiệm số lần kiểm tra đáng kể.

### 3.3. Độ phức tạp thời gian và bộ nhớ phụ

Độ phức tạp thời gian:

- Mỗi vòng lặp tính một tổng và dịch một con trỏ.
- Số vòng lặp tối đa là n - 1.
- Độ phức tạp thời gian: O(n).

Độ phức tạp bộ nhớ phụ:

- Chỉ sử dụng các biến lo, hi, steps và total.
- Không tạo thêm danh sách hoặc cấu trúc dữ liệu phụ.
- Độ phức tạp bộ nhớ phụ: O(1).

### 3.4. Hàm có đúng nếu danh sách chưa sắp xếp không?

Không. Thuật toán hai con trỏ yêu cầu danh sách phải được sắp xếp tăng dần.

Ví dụ:

```python
prices = [1, 3, 2]
budget = 4
```

Quá trình chạy:

- Bước 1: lo = 0, hi = 2.
- Tổng = 1 + 2 = 3, nhỏ hơn 4 nên tăng lo.
- Bước 2: lo = 1, hi = 2.
- Tổng = 3 + 2 = 5, lớn hơn 4 nên giảm hi.
- Hai con trỏ gặp nhau và kết thúc.

Kết quả:

```python
(None, 2)
```

Nhưng thực tế có cặp:

```python
1 + 3 = 4
```

Vì vậy hàm không đảm bảo đúng nếu danh sách chưa được sắp xếp tăng dần.

---

## 4. Năm bộ dữ liệu kiểm thử

### Test 1: Danh sách rỗng

Dữ liệu:

```python
find_rooms([], 1400)
```

Kết quả mong đợi:

```python
(None, 0)
```

Giải thích: Không có phòng nên không thể ghép hai phòng và không có lần tính tổng nào.

### Test 2: Chỉ có một phòng

Dữ liệu:

```python
find_rooms([700], 1400)
```

Kết quả mong đợi:

```python
(None, 0)
```

Giải thích: Chỉ có một phòng, không thể chọn hai phòng khác nhau.

### Test 3: Hai phòng cùng giá

Dữ liệu:

```python
find_rooms([500, 500], 1000)
```

Kết quả mong đợi:

```python
((0, 1), 1)
```

Giải thích: Có hai phòng khác nhau cùng giá 500. Tổng bằng 1000.

### Test 4: Ngân sách bằng hai lần một giá

Dữ liệu:

```python
find_rooms([450, 520, 610], 1040)
```

Kết quả mong đợi:

```python
(None, 2)
```

Giải thích:

- Bước 1: 450 + 610 = 1060, lớn hơn 1040 nên giảm hi.
- Bước 2: 450 + 520 = 970, nhỏ hơn 1040 nên tăng lo.
- Hai con trỏ gặp nhau, kết thúc.

Không được ghép một phòng giá 520 với chính nó.

### Test 5: Ngân sách nhỏ hơn mọi tổng

Dữ liệu:

```python
find_rooms([450, 520, 610], 800)
```

Kết quả mong đợi:

```python
(None, 2)
```

Giải thích:

- Bước 1: 450 + 610 = 1060, lớn hơn 800 nên giảm hi.
- Bước 2: 450 + 520 = 970, lớn hơn 800 nên giảm hi.
- Hai con trỏ gặp nhau, kết thúc.

### Bảng tổng hợp kết quả kiểm thử

| Test | Dữ liệu | Ngân sách | Kết quả mong đợi |
|---|---|---:|---|
| 1 | [] | 1400 | (None, 0) |
| 2 | [700] | 1400 | (None, 0) |
| 3 | [500, 500] | 1000 | ((0, 1), 1) |
| 4 | [450, 520, 610] | 1040 | (None, 2) |
| 5 | [450, 520, 610] | 800 | (None, 2) |

Kết quả chạy thật sau khi sửa phải trùng với kết quả mong đợi của cả năm trường hợp.

---

## 5. Kết luận

Nguyên nhân chính của lỗi là:

1. Sử dụng while lo <= hi khiến hai con trỏ có thể cùng trỏ vào một phòng.
2. Tăng steps sau lệnh return khiến thiếu một bước khi tìm thấy cặp phòng.

Sau khi sửa:

- Sử dụng while lo < hi.
- Tăng steps ngay sau khi tính tổng.
- Đảm bảo hai phòng có chỉ số khác nhau.
- Số bước tối đa là n - 1.
- Độ phức tạp thời gian O(n).
- Độ phức tạp bộ nhớ phụ O(1).

Thuật toán đáp ứng yêu cầu bài toán và sử dụng đúng kỹ thuật hai con trỏ của Lesson 02.
