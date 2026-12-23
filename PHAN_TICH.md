# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

| Lần hỏi | Khóa | Gọi dịch vụ? | _cache sau lần hỏi |
|---|---|---|---|
quote(5.2, "Bike")	|5	|Có (lần 1)|	{5: 35400}
quote(5.2, "Car")	|5	|Không|	{5: 35400}
quote(5.8, "Bike")	|5	|Không|	{5: 35400}
quote(5.24, "Bike")	|5	|Không|	{5: 35400}

## 2. Khóa thiếu loại xe; vì sao không dùng list
Do khóa hiện tại chỉ là int(distance_km) nên cả Bike 5,2 km và Car 5,2 km đều tạo ra cùng một khóa 5. Khi hỏi giá Bike trước, bộ nhớ đệm đã lưu {5: 35400}. Đến lượt Car 5,2 km, hệ thống thấy khóa 5 đã tồn tại nên trả về ngay giá cũ (35400) thay vì gọi dịch vụ tính giá ô tô.
Thiếu loại xe (vehicle). Quy tắc của bộ nhớ đệm là khóa phải chứa mọi thông tin làm thay đổi kết quả đầu ra.

Vì dict trong Python dựa trên bảng băm (hash table), đòi hỏi khóa phải là kiểu dữ liệu bất biến (immutable) và băm được (hashable). list là kiểu có thể thay đổi (mutable) nên không có hàm băm ổn định; dùng list sẽ gây lỗi TypeError: unhashable type: 'list'. Do đó, cần dùng tuple (ví dụ: (5.2, "Car")).
## 3. int hay round

## 4. Gọi dịch vụ với quãng đường nào
Nếu gọi self._service.price(distance_km, vehicle) với quãng đường gốc, giá lưu trong bộ nhớ đệm sẽ phụ thuộc vào thứ tự yêu cầu nào đến trước (ai hỏi trước thì giá của quãng đường gốc người đó sẽ bị gắn cố định cho cả khóa).
bắt buộc phải truyền biến quãng đường đã làm tròn (rounded) vào hàm self._service.price(rounded, vehicle)
## 5. clear và clear()
Trong Python, hàm/phương thức là đối tượng (first-class object). Viết self._cache.clear (không có ngoặc đơn) chỉ là tham chiếu đến đối tượng phương thức đó rồi bỏ qua kết quả, hoàn toàn hợp lệ về mặt cú pháp nên Python không báo lỗi, nhưng phương thức không hề được thực thi.
Cách sửa: Thêm cặp ngoặc đơn để thực sự gọi hàm: self._cache.clear()
## 6. Số lần gọi dịch vụ, thời gian tiết kiệm
Sau khi sửa: Kịch bản gọi dịch vụ 4 lần tổng cộng:
Trước reset(): gọi 3 lần cho 3 khóa (5.2, "Bike"), (5.2, "Car"), (5.8, "Bike"). (Các lần gọi 5.24 Bike và 1.000 lần 5.2 Car đều trúng cache).
Sau reset() (đổi surge = 1.5): gọi thêm 1 lần cho (5.2, "Car").
Số lần tiết kiệm: 1005 - 4 = 1001 lần.
Thời gian tiết kiệm: 1001 * 300 ms = 300.300 ms = 300,3 giây
## 7. Kích thước bộ nhớ đệm
Với thực tế số lượng khóa hữu hạn và reset() được gọi mỗi khi surge đổi, bộ nhớ đệm bị giới hạn. Tuy nhiên, nếu quãng đường không có giới hạn trên (hoặc không có cơ chế xóa bớt như LRU/TTL) và surge hiếm khi đổi, nó vẫn có thể tăng liên tục theo các giá trị quãng đường mới.
## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|Cùng quãng đường hai loại xe: quote(5.2, "Bike") rồi quote(5.2, "Car") |Hai giá khác nhau: 35400 và 90700; gọi dịch vụ 2 lần; size() == 2 |Đạt (35400 và 90700, 2 khóa (5.2, "Bike") và (5.2, "Car")) |
|Hai quãng đường làm tròn về cùng 0,1 km: quote(5.2, "Bike") rồi quote(5.24, "Bike") |Trả cùng giá 35400; chỉ gọi dịch vụ 1 lần; size() == 1 |Đạt (cùng khóa (5.2, "Bike"), trả 35400) |
| | | |
