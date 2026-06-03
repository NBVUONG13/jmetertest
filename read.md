# Báo cáo sử dụng JMeter để test web

## Mục tiêu
- Tạo một Thread Group với 1000 người truy cập đồng thời.
- Tạo request HTTPS login.
- Kiểm tra kết quả GET và POST.
- Xây dựng trang xem kết quả và tổng hợp báo cáo.
- Tập trung vào cách sử dụng JMeter, không viết báo cáo kỹ thuật về JMeter.
- Không cần đọc file `.jmx` để viết báo cáo này.

## Nội dung thư mục
- `apache-jmeter-5.6.3.zip` và thư mục `apache-jmeter-5.6.3/` là gói cài đặt JMeter, được loại trừ khỏi phần báo cáo chi tiết.
- Các ảnh minh họa đã có trong thư mục gốc và được tham chiếu vào báo cáo này.

## Cấu hình Test Plan
1. Mở JMeter bằng `apache-jmeter-5.6.3/bin/jmeter.bat`.
2. Tạo một Test Plan mới.
3. Trong Test Plan, thêm một `Thread Group`.
   - Number of Threads (users): `1000`
   - Ramp-Up Period (seconds): `0` hoặc `1` để mô phỏng 1000 user bắt đầu gần như cùng lúc.
   - Loop Count: `1`

![](taothreadgroup.png)

## Tạo request HTTPS login
1. Thêm một `HTTP Request Defaults` nếu cần cấu hình chung.
2. Thêm một `HTTPS Request` (HTTP Request sampler) với:
   - Protocol: `https`
   - Server Name or IP: `<địa chỉ website>`
   - Method: `POST` (đối với login) hoặc `GET` khi cần.
   - Path: đường dẫn login, ví dụ `/login`.
   - Body Data / Parameters: thông tin đăng nhập (username, password).

![](taohttpreq.png)

> Chú ý: Vì đây là báo cáo về cách sử dụng JMeter, tôi không trình bày chi tiết nội dung `View Results Tree.jmx`, mà chỉ mô tả cách cấu hình và chạy test.

## Kiểm tra kết quả GET
- Thực hiện một sampler GET với HTTPS để kiểm tra response.
- Theo dõi response code và dữ liệu trả về từ server.

![](ketquaget.png)
![](ketquaget2.png)

### Ghi nhận
- GET request được sử dụng để kiểm tra endpoint và thông tin trả về.
- Kết quả hiển thị trong `View Results Tree` giúp xác thực response.

## Kiểm tra POST (login)
- Tạo request POST để gửi dữ liệu login tới server.
- Xem kết quả response và đảm bảo login trả về `200 OK` hoặc dữ liệu xác nhận.

![](ketquapost.png)
![](ketquapost2.png)

### Ghi nhận
- POST request dùng để gửi dữ liệu form/JSON login.
- `View Results Tree` giúp kiểm tra chi tiết request/response.

## Xem kết quả và tổng hợp báo cáo
1. Trong JMeter GUI, thêm listener:
   - `View Results Tree`
   - `Aggregate Report`
   - `Summary Report`
2. Nếu cần tạo báo cáo HTML, chạy JMeter với báo cáo dashboard:
   - `jmeter.bat -n -t View Results Tree.jmx -l result.jtl -e -o report`
3. Mở thư mục `report` để xem trang kết quả tổng hợp.

![](taoreport.png)

## Cách chạy test nhanh
- Chạy trực tiếp trong GUI để kiểm tra và xem log.
- Chạy ở chế độ không giao diện (non-GUI) để thu thập kết quả lớn hơn:
  - `apache-jmeter-5.6.3/bin/jmeter.bat -n -t View Results Tree.jmx -l results.jtl -e -o report`

## Kết luận
- Tôi đã cấu hình JMeter để mô phỏng 1000 người truy cập đồng thời.
- Tạo request HTTPS login bằng method POST và kiểm tra kết quả GET.
- Sử dụng `View Results Tree` và báo cáo `HTML Dashboard` để xem và tổng hợp kết quả.
- Báo cáo này là hướng dẫn thao tác với JMeter, không phải phân tích kỹ thuật sâu về JMeter.
