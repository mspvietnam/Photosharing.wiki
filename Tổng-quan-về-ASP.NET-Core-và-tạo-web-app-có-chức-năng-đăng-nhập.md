
# I. Giới thiệu về ASP.NET Core
## 1. ASP.NET Core là gì?
- ASP.NET Core là một framework dùng để xây dựng các ứng dụng kết nối với Internet hoặc có nền tảng đám mây. Các ứng dụng này bao gồm web apps, IoT apps và mobile backends. 
- Một ứng dụng ASP.NET Core có thể chạy trên **.NET core** hoặc **.NET framework**. ASP.NET Core có nguồn mở tại GitHub. Bạn có thể phát triển, xây dựng và chạy ứng dụng ASP.NET core trên đa nền tảng, từ windows, đến Mac và Linux. 
- Trong các phiên bản của ASP.NET MCV, MVC controllers và Web API controllers là hai đối tượng riêng biệt. Giờ đây, ASP.NET Core mang đến Unified Programming Model cho MVC6 và Web API. Lưu ý rằng ASP.NET Core 1.0 (ASP.NET 5) không phải là một bản update của ASP.NET 4.6, mà là một bản viết lại hoàn toàn của ASP.NET 4.6 framework, nhỏ gọn hơn, theo mô đun hơn và có thể mở rộng dễ dàng.
![Nguồn: www.hanselman.com](http://www.hanselman.com/blog/content/binary/Windows-Live-Writer/ASP.NET-5-is-dead---Introducing-ASP.NE.0_E068/image_60140ec0-ce46-4dbf-a14f-4210eab7f42c.png)

## 2. Những thay đổi nổi bật trong  ASP.NET Core:
- ASP.NET Core 1.0 đa nền tảng (cross platform) và cloud ready.
- **MVC + Web API + Web Pages = ASP.NET Core MVC 1.0.**  Vì vậy người dùng chỉ có thể sử dụng Web forms với ASP.NET 4.6 về trước.
- Không những host bằng IIS, ASP.NET core app có thể được self-host hoặc host với **Kestrel** web server trên máy chủ Linux.
- Theo mặc định, `Dependency Injection` được gắn liền trong các packages của ASP.NET core thông qua giao diện `IServiceProvider`, giúp cho việc config của các dịch vụ như quá trình xác thực, thêm MVC, `EmailSender` nhanh chóng hơn.
- ASP.NET Core MVC 1.0 có nhiều biến đổi cách cấu tạo chương trình. Tiêu biểu là `App_Start, App_Data, Global.asax` và root tệp web.config không còn được dùng. App_Start được thay thế bằng `Startup.cs`, `web.config` được thay bằng `appsetting.json`. Trong quá trình cài đặt config, định dạng JSON được sử dụng phổ biến hơn, thay vì XML.
- **wwwroot folder** là nơi lưu trữ các files static.
- Trong ASP.NET Core MVC 1.0, một project dạng class library khi được compile sẽ trở thành một **Nuget package**, thay vì dạng **.dll package**. Developer có quyền chỉ chọn Nuget package mà mình cần, nhờ đó tối ưu hóa app performance, tăng độ an ninh và giảm chi phí làm app.
- Sử dụng `tag helpers` (@) để tạo nên các phần tử HTML 
trong Razor files phía server có nhiều ưu điểm so với việc sử dụng MVC helper.  
- ASP.NET Core sử dụng phương thức `HTTP pipeline` mới, gọn nhẹ và được sắp xếp theo môđun. 

II. Cách tạo một web app đăng nhập đơn giản với ASP.NET Core 





