---
title: "Sự kiện 1"
date: 2026-06-13
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---


# Bài thu hoạch "First Cloud AI Journey"

### Thông tin sự kiện

- **Sự kiện:** Workshop
- **Thời gian:** 09:00, ngày 13/06/2026
- **Địa điểm:** Tầng 26, Bitexco Tower, số 02 Hải Triều, Phường Sài Gòn, Thành phố Hồ Chí Minh
- **Vai trò:** Người tham dự
- **Chương trình:** Workforce Bootcamp – First Cloud AI Journey
- **Đơn vị thực tập:** Công ty TNHH Amazon Web Services Việt Nam

### Mục tiêu của sự kiện

- Chia sẻ kiến thức thực tiễn về AWS Cloud, Phân tích dữ liệu (Data Analytics), DevOps và định hướng nghề nghiệp trong lĩnh vực công nghệ.
- Giúp sinh viên tiếp cận với những kinh nghiệm thực tế từ các chuyên gia trong ngành.
- Phát triển kỹ năng chuyên môn, tư duy hệ thống, tư duy phản biện và kỹ năng giao tiếp.
- Xây dựng cộng đồng First Cloud Journey ngày càng phát triển.
- Kết nối sinh viên với các mentor, chuyên gia và doanh nghiệp trong lĩnh vực công nghệ.
- Khuyến khích ứng dụng Cloud Computing và AI vào học tập cũng như các dự án cá nhân.

### Diễn giả

- **Danh Hoàng Hiếu Nghị** – Cựu thành viên First Cloud Journey, hiện đang làm việc tại Renova Cloud (AWS Partner)
- **Đinh Trung Kiên** – Software Engineer tại Startup
- **Nguyễn Minh Thọ** – Sinh viên năm nhất Đại học HUFLIT
- **Đạt Phạm** – Data Analyst, từng làm việc tại Camerio và ACB
- **Trọng H. Trương** – DevOps Engineer và Mentor

### Nội dung nổi bật

#### Truyền cảm hứng nghề nghiệp và cộng đồng First Cloud Journey

Phiên chia sẻ đầu tiên được trình bày bởi **Danh Hoàng Hiếu Nghị**.

Diễn giả giới thiệu về hành trình phát triển của cộng đồng First Cloud Journey cũng như những cơ hội mà chương trình mang lại cho sinh viên yêu thích AWS và Cloud Computing.

Một số nội dung nổi bật:

- First Cloud Journey đã đào tạo nhiều thế hệ kỹ sư Cloud và Software Engineer.
- Nhiều cựu thành viên hiện đang giữ vai trò Mentor, Team Leader và Manager tại các doanh nghiệp công nghệ.
- Một kỹ sư công nghệ thành công cần cân bằng:
  - **50% kỹ năng chuyên môn**
  - **50% kỹ năng giao tiếp và làm việc với khách hàng**
- Sinh viên nên xây dựng tư duy **"AWS First"**, chủ động đưa Cloud hoặc AI vào các môn học như:
  - Lập trình Web
  - Cơ sở dữ liệu
  - Công nghệ phần mềm
  - Trí tuệ nhân tạo
- Một dự án nhỏ nhưng giải quyết được vấn đề thực tế vẫn có giá trị rất lớn.
- Các dự án cá nhân sẽ là minh chứng rõ ràng nhất khi xây dựng CV.

Diễn giả cũng chia sẻ câu chuyện bản thân khi nhận một dự án AI dù chỉ mới biết Python ở mức cơ bản. Dù lần demo đầu tiên gặp nhiều khó khăn nhưng chính dự án đó đã mở ra cơ hội nghề nghiệp sau này.

#### Lợi ích khi tham gia cộng đồng AWS

Một số quyền lợi nổi bật:

- Nhận AWS Credits trị giá khoảng 500–700 USD.
- Voucher thi chứng chỉ AWS.
- Được hướng dẫn bởi Mentor giàu kinh nghiệm.
- Cơ hội trở thành AWS Community Builder.
- Mở rộng kết nối với cộng đồng công nghệ quốc tế.
- Xây dựng mạng lưới nghề nghiệp thông qua LinkedIn và các sự kiện AWS.

#### Thiết kế hệ thống URL Shortener trên AWS

Phiên thứ hai được trình bày bởi **Đinh Trung Kiên** và **Nguyễn Minh Thọ**.

Diễn giả giới thiệu cách xây dựng một hệ thống rút gọn đường dẫn có khả năng mở rộng trên AWS.

Các hạn chế của hệ thống truyền thống gồm:

- Khả năng mở rộng thấp.
- Hiệu năng chưa cao.
- Thành phần phụ thuộc lẫn nhau.
- Khó mở rộng khi lượng truy cập tăng đột biến.
- Bảo mật chưa tốt.

Kiến trúc AWS được đề xuất sử dụng:

- **Amazon CloudFront**
- **AWS WAF**
- **AWS Amplify**
- **Amazon ECS**
- **Amazon ElastiCache for Redis**
- **Amazon DynamoDB**

#### Sinh khóa và tối ưu hiệu năng

Hệ thống sử dụng một dịch vụ riêng để sinh trước các khóa rút gọn.

Các khóa được lưu trong Redis nhằm:

- Giảm thời gian phản hồi.
- Tăng tốc xử lý.
- Giảm tải cho hệ thống.
- Cải thiện khả năng mở rộng.
- Mang lại trải nghiệm người dùng tốt hơn.

#### Kiến trúc tách biệt và Defense in Depth

Diễn giả nhấn mạnh việc chia nhỏ hệ thống thành các thành phần độc lập.

Lợi ích:

- Một dịch vụ gặp lỗi không làm toàn bộ hệ thống dừng hoạt động.
- Có thể mở rộng từng thành phần riêng biệt.
- Dễ bảo trì.
- Dễ nâng cấp.

Ngoài ra, mô hình **Defense in Depth** được áp dụng bằng cách sử dụng AWS WAF để ngăn chặn các truy cập độc hại trước khi vào hệ thống.

#### Chiến lược Cache

Redis được sử dụng để lưu các đường dẫn được truy cập nhiều nhất.

Việc sử dụng Cache giúp:

- Giảm tải cơ sở dữ liệu.
- Tăng tốc độ phản hồi.
- Tăng khả năng chịu tải.
- Cải thiện trải nghiệm người dùng.

#### Demo trực tiếp

Diễn giả trình diễn trực tiếp ứng dụng URL Shortener.

Người tham dự chỉ cần quét mã QR để sử dụng thử ứng dụng ngay trên điện thoại.

Qua ví dụ này cho thấy một ứng dụng đơn giản vẫn cần kiến trúc tốt để đạt:

- Hiệu năng cao.
- Bảo mật.
- Khả năng mở rộng.
- Độ ổn định.
- Trải nghiệm người dùng tốt.

#### Data Analytics và tư duy kinh doanh

Phiên thứ ba do **Đạt Phạm** trình bày.

Nội dung tập trung vào vai trò của Data Analyst trong doanh nghiệp.

Một Data Analyst không chỉ biết SQL mà còn phải:

- Hiểu nghiệp vụ.
- Hiểu người sử dụng báo cáo.
- Phân tích nguyên nhân của dữ liệu.
- Đánh giá tác động kinh doanh.
- Đưa ra đề xuất cải thiện.

#### Tình huống thực tế

Diễn giả chia sẻ một ví dụ tại Camerio.

Mặc dù bia và rượu có doanh số cao nhưng lợi nhuận thấp.

Sau khi phân tích dữ liệu, nhóm quyết định tập trung vào các sản phẩm chủ lực như rau củ và thịt cho các chuỗi nhà hàng trong dịp lễ.

Giải pháp này giúp tăng lợi nhuận và thể hiện vai trò của Data Analyst trong việc hỗ trợ ra quyết định.

#### Dashboard hiệu quả

Một Dashboard tốt cần trả lời:

- Doanh nghiệp đang hoạt động như thế nào?
- KPI nào thay đổi?
- Thay đổi từ thời điểm nào?
- Nguyên nhân là gì?
- Bộ phận nào bị ảnh hưởng?
- Cần hành động gì tiếp theo?

#### Năm cấp độ phát triển

Diễn giả giới thiệu năm cấp độ:

1. Learner
2. Follower
3. Problem Solver
4. System Thinker
5. Superstar

Đây là mô hình giúp mỗi người xác định lộ trình phát triển nghề nghiệp.

#### Góc nhìn thực tế về DevOps

Phiên cuối do **Trọng H. Trương** trình bày.

Diễn giả chia sẻ thực tế công việc của một DevOps Engineer.

Một DevOps Engineer có thể phụ trách:

- Hạ tầng.
- Cloud.
- CI/CD.
- Security.
- Monitoring.
- Incident Response.
- Cost Optimization.
- Automation.
- Documentation.

#### Công việc hằng ngày

Các công việc thường gặp gồm:

- Trực On-call.
- Xử lý sự cố.
- Debug hệ thống.
- Theo dõi Monitoring.
- Quản lý chi phí Cloud.
- Viết Script tự động.
- Làm việc với Developer.
- Phân tích nguyên nhân gốc của sự cố.

#### Kiến thức nền tảng

Diễn giả khuyến khích tập trung vào:

- Linux.
- Networking.
- Git.
- SDLC.
- Cloud Computing.
- Security.
- Python.
- Go.
- Shell Script.

Đây là nền tảng quan trọng trước khi học các công cụ DevOps nâng cao.

#### Lộ trình học DevOps

Một lộ trình được khuyến nghị:

1. Chạy ứng dụng trên máy cá nhân.
2. Kết nối cơ sở dữ liệu.
3. Lưu trữ dữ liệu.
4. Thuê VPS.
5. Triển khai lên Internet.
6. Cấu hình Domain.
7. Bật HTTPS.
8. Docker hóa ứng dụng.
9. Triển khai lên AWS.
10. Bổ sung Monitoring, Security và Automation.

### Bài học rút ra

#### Định hướng nghề nghiệp

- Kỹ năng giao tiếp quan trọng không kém kỹ năng chuyên môn.
- Nên bắt đầu bằng các dự án nhỏ nhưng thực tế.
- Chủ động mở rộng mối quan hệ với Mentor và cộng đồng.
- Không ngại thử thách để tạo cơ hội phát triển.

#### Kiến trúc hệ thống

- Thiết kế hệ thống theo hướng Decoupling.
- Áp dụng Defense in Depth.
- Sử dụng Cache để tối ưu hiệu năng.
- Kết hợp CloudFront, WAF, ECS, Redis và DynamoDB để xây dựng hệ thống có khả năng mở rộng.

#### Data Analytics

- Phân tích dữ liệu phải gắn với mục tiêu kinh doanh.
- Dashboard cần kể được câu chuyện từ dữ liệu.
- Rèn luyện tư duy phản biện và tư duy hệ thống.

#### DevOps

- Tập trung vào kiến thức nền tảng.
- Tự động hóa các công việc lặp lại.
- Viết tài liệu và Runbook.
- Hiểu nguyên nhân thay vì chỉ xử lý triệu chứng.

### Áp dụng vào công việc

- Xây dựng các dự án AWS thực tế.
- Ứng dụng Cloud vào các môn học và đồ án.
- Thiết kế hệ thống theo hướng Microservices và Decoupling.
- Áp dụng Redis để tối ưu hiệu năng.
- Sử dụng Dashboard để hỗ trợ ra quyết định.
- Thực hành Linux, Git, Docker và AWS thường xuyên.
- Tự động hóa hạ tầng bằng Script.
- Hoàn thiện tài liệu kỹ thuật cho dự án.

### Trải nghiệm sự kiện

Tham gia Workshop giúp tôi có cái nhìn thực tế hơn về Cloud Computing, Data Analytics và DevOps.

#### Học hỏi từ các chuyên gia

- Tiếp cận nhiều kinh nghiệm thực tế.
- Hiểu rõ hơn về lộ trình nghề nghiệp.
- Nhận được nhiều lời khuyên hữu ích.

#### Trải nghiệm kỹ thuật

- Quan sát demo trực tiếp.
- Hiểu kiến trúc URL Shortener trên AWS.
- Hiểu cách xây dựng hệ thống có khả năng mở rộng.

#### Tư duy kinh doanh

- Biết cách kết nối dữ liệu với mục tiêu kinh doanh.
- Hiểu vai trò của Data Analyst trong doanh nghiệp.

#### Góc nhìn DevOps

- Có cái nhìn đúng hơn về công việc DevOps.
- Hiểu trách nhiệm và áp lực trong môi trường thực tế.

#### Kết nối cộng đồng

- Giao lưu với Mentor và các bạn tham dự.
- Mở rộng mạng lưới quan hệ trong cộng đồng AWS.

#### Bài học đạt được

- Chủ động học hỏi.
- Không ngại thử thách.
- Luôn kết hợp giữa kỹ năng chuyên môn và kỹ năng mềm.
- Sử dụng AI như công cụ hỗ trợ thay vì phụ thuộc hoàn toàn.
- Liên tục học tập và chia sẻ kiến thức với cộng đồng.

#### Một số hình ảnh của sự kiện

*Thêm hình ảnh của bạn tại đây.*

> Workshop không chỉ mang lại kiến thức chuyên môn về AWS, Data Analytics và DevOps mà còn giúp tôi định hướng nghề nghiệp rõ ràng hơn, nâng cao tư duy hệ thống, mở rộng mạng lưới kết nối và có thêm động lực tiếp tục theo đuổi lĩnh vực Cloud Computing.
