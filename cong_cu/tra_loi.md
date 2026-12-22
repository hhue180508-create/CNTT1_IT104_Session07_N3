# Bài tập N3

## 1. Vị trí và điểm tựa

| Phần tử | Position | Điểm tựa |
|---|---|---|
| Nút Gọi đặt bàn | fixed | Khung nhìn |
| Phần đầu trang | sticky | Khung cuộn gần nhất |
| Nhãn Món mới | absolute | Thẻ món .menu-item có position: relative |

## 2. Vì sao bỏ z-index của nút thì nút bị thẻ món đè dù là fixed?

Thuộc tính position: fixed giúp nút cố định theo khung nhìn
nhưng không đảm bảo nút luôn nằm trên các phần tử khác.

Khi bỏ z-index, nút có thể bị các thẻ món nằm phía sau trong
mã HTML che lên do thứ tự xếp chồng.

Đặt z-index: 20 giúp nút nằm trên các thẻ món và phần đầu trang.

## 3. Kết quả kiểm tra ở 390px

| Kiểm tra | Kết quả mong đợi |
|---|---|
| Cuộn 300px, 600px và hết trang | Nút cách mép phải và mép dưới 16px |
| Kiểm tra giữa nút | Phần tử được chọn là nút |
| Cuộn hết trang | Dòng địa chỉ không bị nút che |
| Nhãn Món mới | Cách viền trên và phải 12px, không đè lên tên món |