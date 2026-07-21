---
title : "Tạo User Groups"
date : 2026-07-11
weight : 2
chapter : false
pre : " <b> 5.2.2 </b> "
---

Mở [Amazon Cognito console](https://console.aws.amazon.com/cognito/) và chọn **User Pool** đã tạo cho dự án.

![Select user pool](/images/5-Workshop/5.2/5.2.2/5.2.2.1.png)

Trong giao diện **User Pool**, chọn **Groups**, sau đó chọn **Create group**.

Tạo nhóm người dùng thông thường với các thông tin sau:

+ **Group name**: `Users`
+ **Description**: Nhóm dành cho người dùng có thể tải lên, xem và quản lý các tài liệu của chính mình.
+ **Precedence**: `10`

Sau đó chọn **Create group**.

![Create group user](/images/5-Workshop/5.2/5.2.2/5.2.2.1.png)

Tiếp theo, chọn **Create group** một lần nữa để tạo nhóm quản trị viên với các thông tin sau:

+ **Group name**: `Admins`
+ **Description**: Nhóm dành cho quản trị viên quản lý người dùng và kiểm duyệt tài liệu.
+ **Precedence**: `1`

Sau đó chọn **Create group**.

![Create group admin](/images/5-Workshop/5.2/5.2.2/5.2.2.2.png)

Kiểm tra để xác nhận cả hai nhóm `Users` và `Admins` đã được tạo thành công.

![Group list](/images/5-Workshop/5.2/5.2.2/5.2.2.3.png)

Để thêm người dùng vào một nhóm, chọn tên nhóm, chọn **Add user to group**, chọn tài khoản người dùng, sau đó chọn **Add**.

![Add user to group](/images/5-Workshop/5.2/5.2.2/5.2.2.5.png)
![List user and group](/images/5-Workshop/5.2/5.2.2/5.2.2.4.png)

Kiểm tra trang đăng nhập từ **App Client** bằng cách chọn **Login pages** rồi chọn **View login page**. Bạn cũng có thể kiểm tra luồng xác thực bằng Postman.

![Test login page](/images/5-Workshop/5.2/5.2.2/5.2.2.6.png)