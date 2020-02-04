## Giới thiệu bài toán
![Sơ đồ hệ thống ](https://raw.githubusercontent.com/minigear-tech/optimate-cache-proxy-with-squid-cache/master/proxy-problem-solving-with-squid-Problem.png)

Chuyện là mình có task đáp ứng cho việc remotework từ xa.

Tuy nhiên hệ thống mà mình đang làm việc có thể mô tả như hình trên, trong đó:
- PC-Home là máy làm việc tại nhà
- PC-C đóng vai trò là cung cấp các token xác thực và xử lý các api của các nhà cung cấp dịch vụ
- PC-Home không thể giao tiếp trực tiếp với máy PC-C.
- PC-B là máy có thể giao tiếp với cả PC-Home và PC-C.

&rarr;  Khi làm việc từ xa trên PC-Home, các tính năng login, và các yêu cầu khác đòi hỏi xác thực người dùng đều không thực hiện được 
## Đưa ra giải pháp
Suy nghĩ 1 hồi thì mình quyết định biến PC-B trở thành 1 proxy server. Lúc này thì mọi request từ PC-HOME đến PC-C và dữ liệu trả về đều được PC-B đảm nhiệm.

![](https://raw.githubusercontent.com/minigear-tech/optimate-cache-proxy-with-squid-cache/master/proxy-problem-solving-with-squid-Solution.png)

Khá nhiều lựa chọn để biến PC-B trở thành 1 proxy server như:
- Nginx Proxy
- Squid Proxy
- ...

Lúc này, vì hệ thống vốn đã sử dụng nginx nên mình sử dụng luôn nginx proxy

Tuy nhiên, mình được một người bạn giới thiệu về Squid Proxy Service và nó thực sự khá là hay nên bây giờ mình sẽ dựng một lab tương tự bài toán trên để ứng dụng.

## Giới thiệu Squid Proxy 
## Mô hình Lab
## Triển khai và kết luận                      
