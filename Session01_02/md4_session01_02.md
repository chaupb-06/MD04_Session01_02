| Ưu điểm                   | Ý nghĩa                                                                                                        |
|:--------------------------|:---------------------------------------------------------------------------------------------------------------|
| Khả năng mở rộng độc lập  | Bạn có thể chỉ mở rộng dịch vụ "Thanh toán" nếu nó quá tải, thay vì phải nhân bản toàn bộ ứng dụng lớn.        |
| Sự linh hoạt về công nghệ | Team A có thể dùng Java cho xử lý dữ liệu, trong khi Team B dùng Go cho dịch vụ thông báo.                     |
| Triển khai nhanh chóng    | Mỗi dịch vụ có một quy trình CI/CD riêng. Lỗi ở dịch vụ này ít khi làm sập toàn bộ hệ thống (Fault Isolation). |
| Dễ nắm bắt                | Codebase của mỗi dịch vụ nhỏ và tập trung, giúp lập trình viên mới dễ tiếp cận hơn là một "núi" code khổng lồ. |

| Nhược điểm                        | Ý nghĩa                                                                                                                                                                                |
|:----------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Độ phức tạp vận hành và Giao tiếp | Việc quản lý hàng trăm dịch vụ khiến giám sát (monitoring) và ghi log (logging) trở nên cực khó. Các dịch vụ gọi nhau qua mạng gây ra Network Latency (độ trễ) và nguy cơ mất kết nối. |
| Dữ liệu phân tán                  | Mỗi dịch vụ có Database riêng. Việc đảm bảo dữ liệu khớp nhau (ví dụ: trừ tiền xong phải cập nhật đơn hàng) là bài toán rất khó, thường phải dùng đến Saga Pattern.                    |
| Bảo mật hệ thống                  | Thay vì một cửa, giờ đây bạn có hàng trăm "cửa" (endpoint) cần bảo vệ. Việc xác thực tập trung qua JWT/OAuth2 và mã hóa giao tiếp nội bộ là bắt buộc.                                  |
| Kiểm thử tích hợp                 | Test từng dịch vụ thì dễ, nhưng test toàn bộ luồng nghiệp vụ chạy qua 5-7 dịch vụ khác nhau là một thử thách lớn.                                                                      |

## => Microservices không phải là "viên đạn bạc", cực kỳ mạnh mẽ nhưng cũng rất khó điều khiển. Nó mang lại sự linh hoạt và khả năng sống sót tuyệt vời cho hệ thống, nhưng đòi hỏi đội ngũ phải có năng lực quản lý giao tiếp mạng, bảo mật và dữ liệu phân tán ở trình độ cao.