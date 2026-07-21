---
title : "Tạo Amazon Cognito User Pool"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.2.1 </b> "
---

Amazon Cognito User Pool được sử dụng để quản lý tài khoản người dùng, xác thực người dùng và cung cấp JWT Token cho ứng dụng.

1. Mở [Amazon Cognito console](https://console.aws.amazon.com/cognito/).

2. Trong giao diện Amazon Cognito, chọn **Create user pool**.

3. Tại mục **Application type**, chọn loại ứng dụng phù hợp với ứng dụng web của bạn.

    Trong phần **Sign-in identifiers**, chọn:

    **Email**

    Không chọn **Username** nếu người dùng chỉ đăng nhập bằng địa chỉ email.

![endpoint](/images/5-Workshop/5.2/5.2.1/5.2.1.1.png)

4. Kiểm tra lại cấu hình và chọn **Create user pool**.

    Sau khi User Pool được tạo thành công, lưu lại các thông tin sau:

    - **User Pool ID**
    - **AWS Region**

    Các giá trị này sẽ được sử dụng ở các bước tiếp theo khi cấu hình ứng dụng Frontend và JWT Authorizer trên Amazon API Gateway.

![endpoint](/images/5-Workshop/5.2/5.2.1/5.2.1.2.png)

5. Tạo **App Client** bằng cách chọn **Create app client**.

![endpoint](/images/5-Workshop/5.2/5.2.1/5.2.1.3.png)

    Sau khi App Client được tạo thành công, kiểm tra cấu hình và lưu lại các thông tin sau để phục vụ quá trình triển khai:

    - **App Client ID**
    - Cấu hình xác thực (Authentication configuration)
    - Cấu hình Hosted UI (nếu được bật)

    Các thông tin này sẽ được sử dụng khi triển khai và cấu hình ứng dụng Frontend.

![endpoint](/images/5-Workshop/5.2/5.2.1/5.2.1.4.png)

6. Chỉnh sửa **Managed login pages configuration** như sau:

    - Sử dụng **http://localhost** trong quá trình phát triển trên máy cục bộ.
    - Sau khi triển khai hệ thống, thêm URL của **Amazon CloudFront** để ứng dụng có thể xác thực chính xác trong môi trường production.

![endpoint](/images/5-Workshop/5.2/5.2.1/5.2.1.5.png)