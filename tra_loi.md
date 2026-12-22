# Báo cáo kiểm — N4 (Thông báo nghỉ lễ - Nha khoa Răng Xinh)

## Câu hỏi 1
Khi chưa đặt thứ tự lớp (`z-index`) cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang rồi chọn **Kiểm tra** sẽ chọn phần tử thuộc phần đầu trang dính (`header` hoặc phần tử tên phòng khám bên trong nó), vì phần tử này đang nằm ở lớp trên (hoặc cùng/cao hơn luồng xếp chồng hiện tại của `.overlay`).

## Câu hỏi 2
Nếu bỏ `position` (về mặc định `static`) của `.dialog`, điểm tựa của `.close-link` (`position: absolute`) không còn là hộp `.dialog` nữa mà sẽ leo lên khối bao gần nhất có định vị (hoặc khung nhìn/tài liệu gốc nếu không có khối tổ tiên nào có `position` khác `static`), làm nút **Đóng** lệch khỏi góc trên bên phải của hộp.

## Bảng kiểm (390 x 844 px trên thong-bao.html)

| Kiểm | Kết quả mong đợi | Thực tế đo |
| --- | --- | --- |
| Lớp phủ, ở đầu trang và khi cuộn 300 px | Phủ từ (0, 0) tới (390, 844); che cả phần đầu trang | ... |
| Hộp `.dialog` | Rộng 351 px tính đến viền, cách mép trái và mép phải 19.5 px, cách mép trên 64 px | ... |
| Nút "Đóng" | Cách viền trên, viền phải của hộp 12 px | ... |
| Đổi Cỡ chữ Chrome sang Lớn (390 x 844 px) | Nút "Đóng" vẫn nhìn thấy trọn; chuột phải chọn Kiểm tra ra liên kết "Đóng" (nhớ trả về Trung bình) | ... |
| `index.html` | Không có hộp, phần đầu trang vẫn dính khi cuộn | ... |