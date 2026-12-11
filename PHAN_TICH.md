# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Bẫy dữ liệu |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền gửi và lãi suất | `Đã lưu: gửi <tiền>, lãi <lãi suất>/năm.` | Tiền hoặc lãi sai: `Lỗi: <thông báo>` |
| 2. Số dư sau n tháng | Số tháng 1–600 | `Sau <n> tháng: <tiền>` | Chưa nhập thông tin hoặc số tháng sai |
| 3. Số tháng đạt mục tiêu | Số tiền mục tiêu | `Cần <k> tháng để đạt <tiền>.` | Không tăng, quá 600 tháng hoặc mục tiêu sai |
| 4. Bảng cuối mỗi năm | Số năm 1–50 | `Năm <i>: <tiền>` từng dòng | Chưa nhập thông tin hoặc số năm sai |
| 5. Thoát | Không nhập | `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` | Không có |

Nếu chưa nhập tiền gửi và lãi suất, chức năng 2–4 in `Chưa nhập tiền gửi và lãi suất (chức năng 1).`

## 2. Luồng chương trình

1. Hiển thị menu
2. Chọn chức năng 1–5
3. Chưa nhập thông tin thì chặn chức năng 2–4
4. Nhập sai thì in lỗi và quay lại menu
5. Chọn 5 thì thoát

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after` | `months == 0` trả principal | Tính lãi rồi gọi số dư mới với `months - 1` | Months giảm tới 0 |
| `months_to_reach` | Số dư đã đạt mục tiêu trả `months` | Tính lãi, cộng gốc và gọi với `months + 1` | Mục tiêu được đạt hoặc có kiểm tra lỗi |
| `yearly_table` | `years == 0` trả `[]` | Gọi phần năm trước rồi thêm số dư cuối năm hiện tại | Years giảm tới 0 |

`months_to_reach` dừng ngay khi lãi một tháng bằng 0
Nó cũng dừng và báo lỗi khi `months >= 600`

## 4. Độ sâu đệ quy và giới hạn 600 tháng

`balance_after` tối đa dùng 600 tầng vì `months` nhận từ 1 đến 600
`months_to_reach` tối đa dùng 601 tầng khi kiểm tra từ tháng 0 tới tháng 600
`yearly_table` chỉ dùng 50 tầng vì input tối đa 50 năm
Giới hạn 600 tháng tránh đệ quy chạy vô hạn khi mục tiêu quá xa
