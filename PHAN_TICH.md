# Phân tích và thiết kế: tính cước taxi Vinasun

Quãng đường lưu bằng số nguyên theo đơn vị 0,1 km (`12.5` km là `125`). Trong code bậc đánh số từ 0 đến 3, khi in thì cộng 1.

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Thông báo khi sai |
|---|---|---|---|
| 1. Xem bảng cước | Không | Bốn dòng `Bậc <b> (…): <đơn giá>/km` của loại xe đang chọn | Không |
| 2. Chọn loại xe | `4` hoặc `7` | `Đang tính cho xe <4/7> chỗ` | `Lỗi: Loại xe phải là 4 hoặc 7`, giữ loại xe cũ |
| 3. Một chuyến | Quãng đường (km) | `<km> \| bậc <b> \| <cước>` | `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| 4. Nhiều chuyến | Các quãng đường, cách nhau bằng `;` | Mỗi chuyến một dòng, rồi `Tổng <n> chuyến: <cước>` | `Lỗi: Chuyến thứ <k>: <lỗi>`, `Lỗi: Chưa nhập chuyến nào` |
| 5. Thoát | Không | `Tạm biệt!` | Không |
| Menu chính sai | Chuỗi khác `1`-`5` | Không | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

**Trong từng bẫy (xe 4 chỗ):**

| Bẫy | Input | Output |
|---|---|---|
| 1. Đúng ngưỡng | `10` | `10.0 km \| bậc 2 \| 154.200đ` |
| 1. Vừa qua ngưỡng | `10.1` | `10.1 km \| bậc 3 \| 155.560đ` |
| 2. Quãng đường sai | `0`, `1000`, `12.55`, `1,5`, `5.`, chữ | `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, …` |
| 3. Lũy tiến | `12.5` | `188.200đ`, không phải 12,5 × 13.600 = 170.000đ |
| 4. Một chuyến sai | `3; 0; 5` | Chỉ in `Lỗi: Chuyến thứ 2: Quãng đường phải từ …` |
| 4. Không có chuyến | `;` | `Lỗi: Chưa nhập chuyến nào` |
| 5. Đối soát | 100.000 chuyến | Cùng định dạng, xong trong 2 giây |

Phần rỗng trong danh sách được bỏ trước khi đánh số, nên `<k>` đếm theo các chuyến thực sự được nhập: `3;; 0` báo lỗi ở chuyến thứ 2.

## 2. Luồng chương trình

```
car ← "4"
LẶP:
    in menu chính kèm loại xe; choice ← nhập
    THỬ:
        "1": in bảng cước của car
        "2": nhập loại xe; car ← check_car(loại xe); in "Đang tính cho ..."
        "3": tenths ← parse_km(nhập); in km, bậc, cước
        "4": trips ← many_trips(car, nhập)      (đọc và tính hết trước)
             in từng chuyến, rồi in tổng
        "5": in "Tạm biệt!", DỪNG
        khác: in "Lựa chọn không hợp lệ, ..."
    BẮT ValueError e: in "Lỗi: " + e, quay lại menu
```

`many_trips` báo lỗi trước khi `main.py` in dòng nào, nên một chuyến sai thì màn hình chỉ có thông báo lỗi.

## 3. Chọn bisect_left

`LIMITS = [10, 100, 300]`. `bisect_left` trả số ngưỡng **nhỏ hơn** quãng đường; `bisect_right` trả số ngưỡng **nhỏ hơn hoặc bằng**.

| Quãng đường | `tenths` | `bisect_left` | Bậc | `bisect_right` | Bậc |
|---|---|---|---|---|---|
| 1 km | 10 | 0 | **1** | 1 | 2 (sai) |
| 1.1 km | 11 | 1 | **2** | 1 | 2 |
| 10 km | 100 | 1 | **2** | 2 | 3 (sai) |
| 10.1 km | 101 | 2 | **3** | 2 | 3 |
| 30 km | 300 | 2 | **3** | 3 | 4 (sai) |
| 30.1 km | 301 | 3 | **4** | 3 | 4 |

Hai hàm chỉ khác nhau khi quãng đường **đúng bằng** một ngưỡng. Quy tắc "đến 10 km" gồm cả 10 km, tức ngưỡng thuộc bậc dưới, nên phải dùng `bisect_left`. `bisect_right` lặp lại đúng lỗi của phần mềm cũ: chuyến 10 km bị xếp vào bậc 3.

## 4. Tính cước lũy tiến

```
tier ← tier_of(tenths); total ← 0; low ← 0
VỚI k từ 0 đến tier - 1:                      (các bậc đi trọn)
    total ← total + (LIMITS[k] - low) * rates[k] // 10
    low ← LIMITS[k]
total ← total + (tenths - low) * rates[tier] // 10      (phần còn lại ở bậc cuối)
```

**Chạy tay chuyến 12.5 km, xe 4 chỗ:** `tenths = 125`, `tier = bisect_left([10, 100, 300], 125) = 2`.

| Bước | Bậc | `low` | Phần trong bậc | Phép tính | `total` |
|---|---|---|---|---|---|
| k = 0 | 1 | 0 | 10 - 0 = 10 (1 km) | 10 × 12.000 // 10 = 12.000 | 12.000 |
| k = 1 | 2 | 10 | 100 - 10 = 90 (9 km) | 90 × 15.800 // 10 = 142.200 | 154.200 |
| Phần cuối | 3 | 100 | 125 - 100 = 25 (2,5 km) | 25 × 13.600 // 10 = 34.000 | **188.200** |

Kết quả 188.200đ, khớp màn hình mẫu.

**Vì sao lưu theo 0,1 km.** Phần lớn số thập phân như 10,1 không biểu diễn chính xác được bằng số thực nhị phân. Ví dụ với chuyến 10,1 km, phần ở bậc 3 là 0,1 km:

| Cách lưu | Phần ở bậc 3 | Cước bậc 3 |
|---|---|---|
| Số thực | `10.1 - 10` = `0.09999999999999964` | `1359.9999999999952`, `int()` còn 1.359đ (thiếu 1đ) |
| Số nguyên | `101 - 100` = `1` | `1 * 13600 // 10` = 1.360đ |

Số nguyên cộng, trừ, nhân, so sánh đều chính xác, nên việc so với ngưỡng cũng không bị lệch. `parse_km` ghép trực tiếp phần nguyên và chữ số thập phân, không đi qua `float`.

## 5. Thêm một bậc mới, Big-O

Ví dụ thêm mốc 50 km:

| Cách làm | Phải sửa |
|---|---|
| `bisect` và bảng dữ liệu | Thêm `500` vào `LIMITS` và thêm một đơn giá vào mỗi list của `RATES`. `tier_of`, `fare`, `many_trips`, `show_table` giữ nguyên |
| Chuỗi `if … elif` | Thêm nhánh mới, sửa điều kiện của nhánh cuối, viết lại công thức cước của nhánh mới; làm lại ở mọi nơi có chuỗi này, mỗi dấu `<` hay `<=` là một chỗ dễ sai |

Điều kiện cần giữ: `LIMITS` tăng dần và mỗi list đơn giá dài hơn `LIMITS` đúng một phần tử.

**Big-O**, với m ngưỡng và n chuyến:

| Thao tác | Thời gian |
|---|---|
| Tra bậc `tier_of` | O(log m), so với O(m) của chuỗi `if … elif` |
| Tính cước `fare` | O(m), vì cộng qua các bậc đã đi trọn |
| Nhiều chuyến `many_trips` | O(n · m) thời gian, O(n) bộ nhớ |

Ở đây m = 3 nên mỗi chuyến coi như O(1) và 100.000 chuyến là tuyến tính theo n. Lợi ích chính của `bisect` trong bài này là đúng ở ngưỡng và dễ đổi bảng cước, hơn là tốc độ.
