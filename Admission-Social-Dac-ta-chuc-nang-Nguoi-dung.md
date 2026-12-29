# Admission & Social Intelligence — Đặc tả chức năng người dùng

> **Phiên bản:** v3

>**Trạng thái:** Bản đặc tả chức năng đề xuất
>
> Tài liệu này mô tả trải nghiệm và nghiệp vụ người dùng trên Web App và Mobile App. Các chức năng hiển thị theo quyền được cấp; dữ liệu và trạng thái đồng bộ giữa hai nền tảng.

Tài liệu mô tả các chức năng dành cho hai nhóm người dùng chính: **University Staff (cán bộ/nhân viên trường đại học)** và **Public User (phụ huynh, học sinh, sinh viên)** trên nền tảng AI Admission & Social Intelligence. Các quyền Marketing/Truyền thông là quyền nghiệp vụ mở rộng được cấp cho University Staff, không nhất thiết là một loại tài khoản riêng.

Hệ thống quản lý dữ liệu tuyển sinh của tất cả trường đại học trên toàn quốc trong 5 năm gần nhất, cập nhật theo từng năm; đồng thời tổ chức thu thập và phân tích thông tin truyền thông liên quan đến các trường trên phạm vi toàn quốc từ những nguồn công khai có thể truy cập hợp lệ. Độ phủ truyền thông thực tế phụ thuộc nguồn được phát hiện, quyền truy cập và giới hạn từng nền tảng; không có nghĩa hệ thống lấy được mọi bài viết của mọi trường. Cả Web App và Mobile App đều hỗ trợ đầy đủ các chức năng nghiệp vụ theo quyền của người dùng.

> **Nguyên tắc dữ liệu:** Mọi thông tin được hệ thống hiển thị phải đi kèm nguồn, URL hoặc bằng chứng có thể truy xuất. AI chỉ hỗ trợ bóc tách, phân tích và đề xuất; không được tự biến thông tin chưa xác minh thành sự thật.

## Mục lục

- [01. Đăng ký, đăng nhập](#cn-01)
- [02. Dashboard](#cn-02)
- [03. Hồ sơ cá nhân và tùy chọn](#cn-03)
- [04. Tìm kiếm trường](#cn-04)
- [05. Hồ sơ trường](#cn-05)
- [06. Tra cứu ngành và mã ngành](#cn-06)
- [07. Tra cứu dữ liệu tuyển sinh](#cn-07)
- [08. So sánh và phân tích tuyển sinh](#cn-08)
- [09. Social Feed](#cn-09)
- [10. Bộ lọc và tìm kiếm Social Listening](#cn-10)
- [11. Theo dõi (Follow)](#cn-11)
- [12. Tin tức theo trường](#cn-12)
- [13. Reputation & Risk Monitoring](#cn-13)
- [14. Second Brain](#cn-14)
- [15. AI Knowledge Assistant](#cn-15)
- [16. Marketing Intelligence](#cn-16)
- [17. AI Content Studio](#cn-17)
- [18. Báo cáo](#cn-18)
- [19. Thông báo](#cn-19)
- [20. Lịch sử và quản lý dữ liệu cá nhân](#cn-20)
- [21. Quy tắc nguồn và trạng thái xác minh](#nguon)
- [22. Phân quyền người dùng](#phan-quyen)
- [23. Hỗ trợ Web App và Mobile App](#cn-web-mobile)

<a id="cn-01"></a>
## 01. Đăng ký, đăng nhập

Cho phép người dùng tạo tài khoản và truy cập các chức năng theo vai trò được cấp.

### Chức năng
- Đăng ký bằng email và mật khẩu.
- Xác thực email khi hệ thống bật yêu cầu.
- Đăng nhập, đăng xuất.
- Đăng nhập bằng tài khoản bên thứ ba nếu được cấu hình.
- Quên mật khẩu và đặt lại mật khẩu.
- Xem và quản lý phiên đăng nhập.
- Hiển thị điều khoản sử dụng và chính sách quyền riêng tư.

### Sử dụng khi chưa đăng nhập (Guest)
- Được tìm kiếm trường/ngành, xem hồ sơ trường, tra cứu và so sánh dữ liệu tuyển sinh đã công bố, xem nội dung Social công khai được phép.
- Follow, lưu, thông báo, Second Brain, AI Assistant, báo cáo cá nhân hóa, xuất dữ liệu và gửi phản hồi yêu cầu đăng nhập.
- Khi chọn chức năng cần đăng nhập, hệ thống mời đăng nhập rồi đưa người dùng quay lại đúng trang đang xem.

### Trở thành University Staff
- Đăng ký mới luôn tạo tài khoản Public User.
- Người dùng gửi yêu cầu cấp vai trò University Staff: trường công tác, đơn vị/chức vụ, email công vụ của trường hoặc giấy tờ xác nhận.
- Theo dõi trạng thái `Submitted`, `Need More Info`, `Approved`, `Rejected` và bổ sung khi được yêu cầu.
- Chỉ sau khi System Admin duyệt, tài khoản mới có quyền University Staff (Đặc tả Admin, mục 03).

<a id="cn-02"></a>
## 02. Dashboard

Cung cấp trang tổng quan được cá nhân hóa theo vai trò và các đối tượng người dùng đang theo dõi.

### Thông tin hiển thị
- Trường, ngành và từ khóa đang Follow.
- Tin tuyển sinh mới.
- Bài viết Social mới từ các nguồn đã theo dõi.
- Tin tức có nhắc đến trường đang quan tâm.
- Cảnh báo rủi ro hoặc chủ đề tiêu cực đang được theo dõi.
- Thống kê số bài mới theo ngày/tuần và nền tảng.
- Báo cáo AI hằng ngày/tuần.
- Lối tắt đến Admission Explorer, Social Feed và Second Brain.

### Quy tắc
- Nội dung phải nằm trong phạm vi quyền truy cập của người dùng.
- Tin mới cần hiển thị thời điểm đăng và thời điểm hệ thống thu thập.
- Nội dung chưa xác minh phải được gắn nhãn rõ ràng.

<a id="cn-03"></a>
## 03. Hồ sơ cá nhân và tùy chọn

### Chức năng
- Xem và cập nhật họ tên, email, ảnh đại diện.
- Thay đổi mật khẩu.
- Chọn vai trò sử dụng hoặc không gian làm việc nếu được cấp nhiều vai trò.
- Cấu hình ngôn ngữ và múi giờ.
- Cấu hình loại thông báo muốn nhận.
- Quản lý lịch gửi Daily Digest và Weekly Digest.
- Xem các thiết bị/phiên đăng nhập và đăng xuất khỏi phiên không còn sử dụng.

<a id="cn-04"></a>
## 04. Tìm kiếm trường

Cho phép tìm kiếm trong danh mục tất cả trường đại học trên toàn quốc có trong hệ thống.

### Chức năng
- Tìm theo tên trường, tên viết tắt, tên cũ, alias và mã trường.
- Lọc theo tỉnh/thành, loại hình và nhóm trường đại học.
- Lọc theo lĩnh vực đào tạo.
- Lọc theo ngành đang tuyển sinh.
- Sắp xếp theo tên hoặc tiêu chí dữ liệu có sẵn.
- Xem kết quả dạng danh sách.
- Mở hồ sơ chi tiết của trường.
- Lưu trường vào danh sách quan tâm.

### Thông tin kết quả
- Tên và mã trường.
- Địa phương.
- Loại hình trường.
- Website chính thức nếu đã xác minh.
- Số ngành có dữ liệu.
- Năm tuyển sinh mới nhất có dữ liệu.

<a id="cn-05"></a>
## 05. Hồ sơ trường

Tập hợp thông tin tuyển sinh, đào tạo, tin tức và hoạt động truyền thông của một trường.

### Các nhóm thông tin
- Thông tin cơ bản: tên, mã, địa chỉ, website và loại hình.
- Lịch sử thay đổi tên hoặc thông tin nhận diện.
- Danh sách ngành và mã ngành.
- Điểm chuẩn theo năm, phương thức và tổ hợp.
- Chỉ tiêu, học phí, học bổng và thời gian tuyển sinh.
- Đề án tuyển sinh và tài liệu chính thức.
- Website, Fanpage và các nguồn đã xác định liên quan.
- Tin tức từ báo chí và mạng xã hội.
- Chủ đề đang được thảo luận.
- Cảnh báo và sự kiện cần theo dõi.
- Lịch sử cập nhật dữ liệu.

### Chức năng
- Follow/Unfollow trường.
- Xem dữ liệu theo năm.
- Mở nguồn gốc của từng thông tin.
- So sánh trường với trường khác.
- Lưu trường vào Second Brain.

<a id="cn-06"></a>
## 06. Tra cứu ngành và mã ngành

### Chức năng
- Tìm ngành theo tên ngành, mã ngành hoặc từ khóa.
- Lọc theo lĩnh vực và trường đào tạo.
- Xem các tên gọi khác/alias của ngành.
- Xem trường đang đào tạo ngành.
- Xem phương thức, tổ hợp và điểm chuẩn theo năm.
- Theo dõi ngành hoặc mã ngành.
- So sánh ngành giữa nhiều trường.
- Xem lịch sử thay đổi tên/mã ngành nếu có dữ liệu.

### Quy tắc
- Mã ngành phải gắn với trường và năm áp dụng khi nguồn thể hiện sự thay đổi.
- Không tự động coi hai tên ngành gần giống là cùng một ngành nếu chưa có căn cứ đối chiếu.
- Khi dữ liệu giữa các nguồn khác nhau, hiển thị các giá trị và nguồn tương ứng thay vì tự chọn một giá trị.

<a id="cn-07"></a>
## 07. Tra cứu dữ liệu tuyển sinh

Phục vụ tra cứu dữ liệu tuyển sinh của 5 năm gần nhất theo phạm vi dữ liệu hệ thống đã thu thập.

### Chức năng
- Tra cứu điểm trúng tuyển (điểm chuẩn) và ngưỡng đầu vào theo trường, ngành, mã ngành và năm.
- Lọc theo phương thức xét tuyển.
- Lọc theo tổ hợp môn.
- Xem thang điểm và điều kiện xét tuyển.
- Tra cứu chỉ tiêu tuyển sinh.
- Tra cứu học phí theo chương trình/năm học.
- Tra cứu học bổng và điều kiện.
- Tra cứu thời gian đăng ký, xét tuyển và nhập học.
- Xem và mở đề án tuyển sinh, thông báo hoặc tài liệu gốc.
- Xuất kết quả tra cứu khi được cấp quyền.

### Thông tin của một bản ghi điểm
- Loại điểm: điểm trúng tuyển hoặc ngưỡng đầu vào.
- Trường và mã trường.
- Ngành và mã ngành.
- Năm tuyển sinh.
- Phương thức xét tuyển.
- Tổ hợp môn nếu có.
- Giá trị điểm.
- Thang điểm.
- Ghi chú/điều kiện.
- Nguồn, URL và ngày xác minh.

### Quy tắc
- Không so sánh trực tiếp điểm thuộc thang điểm hoặc phương thức khác nhau nếu chưa có cách quy đổi đáng tin cậy.
- Phân biệt hai loại: **điểm trúng tuyển** (thường gọi là điểm chuẩn) và **ngưỡng đầu vào** (điểm sàn, điểm nhận hồ sơ). Đạt ngưỡng đầu vào không có nghĩa là trúng tuyển.
- Chỉ hiển thị bản ghi đã công bố, kèm trạng thái xác minh (Đặc tả Admin, mục 07).
- Người dùng đăng nhập có thể báo dữ liệu tuyển sinh sai.
- Dữ liệu thiếu phải hiển thị trạng thái “Chưa có dữ liệu”, không tự suy đoán.
- Dữ liệu lịch sử không bị ghi đè bởi dữ liệu năm mới.

<a id="cn-08"></a>
## 08. So sánh và phân tích tuyển sinh

### Chức năng
- So sánh điểm chuẩn một ngành giữa nhiều trường.
- So sánh điểm chuẩn của một ngành qua 5 năm.
- So sánh phương thức xét tuyển.
- So sánh chỉ tiêu và học phí.
- Hiển thị biểu đồ tăng/giảm theo năm.
- Lọc theo khu vực, nhóm ngành và loại hình trường.
- Xem bảng dữ liệu chi tiết bên dưới biểu đồ.
- Mở nguồn của từng điểm dữ liệu.
- Xuất bảng/biểu đồ khi được cấp quyền.

### Quy tắc
- Chỉ đặt các dữ liệu có cùng ngữ cảnh lên cùng phép so sánh.
- Biểu đồ phải chỉ rõ năm nào thiếu dữ liệu.
- Mọi kết luận do AI tạo ra phải có đường dẫn đến dữ liệu đầu vào.

<a id="cn-09"></a>
## 09. Social Feed

Tổng hợp bài viết từ các nguồn website, báo chí và nền tảng mạng xã hội mà hệ thống được phép truy cập.

### Nguồn có thể hỗ trợ
- Website chính thức của trường, RSS và báo điện tử.
- Facebook: Fanpage đã xác định/kết nối và bài viết công khai có nhắc đến trường nếu nền tảng cung cấp phương thức truy cập hợp lệ, khả dụng.
- Threads, TikTok, YouTube và nguồn khác khi có API/phương thức được phép và Connector tương ứng.

**Facebook:** hệ thống kết hợp (1) Fanpage đã xác định/kết nối và (2) bài viết công khai có nhắc đến trường được phát hiện qua cơ chế được phép. Không bảo đảm đầy đủ; nguồn bị giới hạn hoặc không hỗ trợ được hiển thị rõ. Quy tắc chi tiết: Đặc tả Admin, mục 15.

### Chức năng
- Xem danh sách bài viết mới.
- Xem nội dung, ảnh/video hoặc phần trích dẫn được phép hiển thị.
- Mở bài viết gốc trên nền tảng.
- Xem tên nguồn/tài khoản, thời điểm đăng và thời điểm thu thập.
- Xem trường, ngành và chủ đề được AI nhận diện.
- Xem bản tóm tắt AI.
- Lưu bài viết vào Second Brain.
- Đánh dấu đã đọc/chưa đọc.
- Báo nội dung gán nhầm trường hoặc phân loại sai; theo dõi trạng thái `New`, `In Review`, `Accepted`, `Rejected` và nhận kết quả xử lý (Đặc tả Admin, mục 14).
- Phân biệt nguồn Fanpage chính thức, nguồn cộng đồng, báo chí và nội dung công khai từ người dùng khác.
- Hiển thị trạng thái truy cập/độ bao phủ của nguồn Facebook và phương thức thu thập tương ứng.

### Quy tắc
- Không cam kết thu thập toàn bộ nội dung của mọi nền tảng.
- Chỉ hiển thị nội dung mà Connector được phép truy cập.
- Nếu nền tảng không cung cấp một chỉ số tương tác, hệ thống không được tự tạo chỉ số đó.

<a id="cn-10"></a>
## 10. Bộ lọc và tìm kiếm Social Listening

### Bộ lọc
- Nền tảng.
- Trường được nhắc đến.
- Tên nguồn/tài khoản.
- Thời gian đăng và thời gian thu thập.
- Chủ đề: tuyển sinh, học phí, học bổng, đào tạo, sự kiện, thương hiệu...
- Sentiment: tích cực, trung tính, tiêu cực hoặc chưa xác định.
- Loại nguồn: chính thức, báo chí, cộng đồng, cá nhân.
- Trạng thái xác minh.
- Từ khóa bao gồm/loại trừ.
- Mức độ ưu tiên/rủi ro nếu có kết quả phân tích.

### Chức năng
- Kết hợp nhiều điều kiện lọc.
- Lưu bộ lọc cá nhân và đặt bộ lọc làm mặc định.
- Tìm kiếm toàn văn trong dữ liệu được phép lập chỉ mục.
- Sắp xếp theo thời gian hoặc mức độ liên quan.
- Xuất danh sách kết quả khi được cấp quyền.
- Tìm bài viết theo tên trường, tên viết tắt, alias, từ khóa và ngữ cảnh.
- Lọc riêng bài viết từ Fanpage đã kết nối và bài viết công khai được phát hiện từ nguồn tìm kiếm hợp lệ.

### Nhóm chủ đề giám sát gợi ý
- Tuyển sinh: đề án, phương thức xét tuyển, điểm chuẩn, học phí, học bổng, chỉ tiêu, ngành học.
- Hoạt động: sự kiện, hội thảo, khai giảng, hoạt động sinh viên, nghiên cứu và hợp tác.
- Phản ánh: kiến nghị, khiếu nại, trải nghiệm học tập, dịch vụ và cơ sở vật chất.
- Tranh cãi/nội dung tiêu cực: bài viết có cáo buộc, tranh luận, phốt hoặc phản ánh bất lợi cần kiểm tra.
- Thương hiệu: tên trường, tên viết tắt, tên cũ, đơn vị trực thuộc và chiến dịch truyền thông.

Từ khóa chỉ dùng để tìm ứng viên; AI phải kiểm tra ngữ cảnh để tránh gán nhầm bài viết nhắc tên trường nhưng không liên quan.

### 10.1. Danh sách trường làm việc của University Staff

Chức năng này chỉ áp dụng cho tài khoản University Staff; không giới hạn danh mục trường hoặc phạm vi dữ liệu toàn hệ thống.

#### Chức năng
- Tìm kiếm và chọn tối đa 30 trường đại học từ danh mục toàn quốc vào danh sách làm việc cá nhân.
- Lưu danh sách lựa chọn riêng theo từng tài khoản University Staff.
- Dùng danh sách đã chọn để lọc Dashboard, Social Feed, Social Listening, báo cáo và các màn hình phân tích.
- Cho phép thêm, bỏ chọn hoặc thay thế trường bất kỳ lúc nào.
- Có thao tác riêng **Xem dữ liệu** và **Yêu cầu quét/cập nhật**. Xem dữ liệu chỉ lọc dữ liệu đã có, không tự tạo lượt thu thập mới.
- Khi yêu cầu quét, hệ thống tạo Collection Job và hiển thị trạng thái chờ, đang chạy, hoàn tất, hoàn tất một phần hoặc thất bại; người dùng có thể xem nguồn nào đã được truy cập, nguồn nào bị giới hạn và lý do.
- Cho phép xem lần thu thập gần nhất, nguồn đã truy cập và lý do nguồn không thể truy cập.

#### Quy tắc
- Giới hạn tối đa 30 trường áp dụng cho mỗi tài khoản University Staff (mặc định; có thể cấu hình), không phải giới hạn toàn hệ thống và không phải tổng hạn mức chia sẻ giữa nhân viên.
- Việc chọn trường chỉ xác định phạm vi làm việc/hiển thị và phạm vi yêu cầu quét do tài khoản gửi; không làm thay đổi phạm vi thu thập toàn quốc của hệ thống. Các Collection Job toàn hệ thống vẫn vận hành độc lập theo cấu hình Admin/Data Manager.
- Mỗi University Staff có danh sách độc lập; thay đổi danh sách của người này không ảnh hưởng người khác.
- Bỏ chọn/thay thế trường không xóa dữ liệu tuyển sinh, bài viết, kết quả AI hoặc lịch sử đã lưu của trường đó.
- Yêu cầu quét chỉ được thực hiện với nguồn có quyền truy cập, theo lịch, quota và chính sách vận hành do hệ thống kiểm soát.
- Không bảo đảm mọi trường đều có dữ liệu Facebook; giao diện phải thể hiện rõ trường/nguồn chưa có dữ liệu hoặc đang bị giới hạn truy cập.

<a id="cn-11"></a>
## 11. Theo dõi (Follow)

Cho phép người dùng chọn đối tượng quan tâm để hệ thống tự động tổng hợp thông tin.

### Đối tượng có thể Follow
- Trường.
- Ngành/mã ngành.
- Website, Fanpage hoặc tài khoản nguồn.
- Từ khóa.
- Chủ đề.
- Sự kiện hoặc chiến dịch.

### Chức năng
- Follow/Unfollow.
- Tạo nhóm theo dõi.
- Đặt tên nhóm.
- Thêm/xóa đối tượng trong nhóm.
- Cấu hình loại nội dung muốn nhận.
- Cấu hình tần suất cập nhật.
- Xem danh sách đang theo dõi.
- Tạm dừng theo dõi mà không xóa lịch sử.

<a id="cn-12"></a>
## 12. Tin tức theo trường

### Chức năng
- Tổng hợp bài viết từ nguồn chính thức, báo chí và mạng xã hội có nhắc đến trường.
- Lọc theo thời gian, nền tảng và chủ đề.
- Xem Timeline sự kiện.
- Phân biệt thông báo của trường với bài viết của bên thứ ba.
- Xem các bài viết liên quan cùng một chủ đề.
- Nhận bản tổng hợp tin mới của trường đang Follow.
- Mở từng bài viết gốc và bằng chứng.

<a id="cn-13"></a>
## 13. Reputation & Risk Monitoring

Theo dõi các phản ánh, tranh cãi hoặc nội dung có khả năng ảnh hưởng đến uy tín trường.

### Chức năng
- Xem nội dung có dấu hiệu tiêu cực.
- Lọc theo trường, chủ đề, nền tảng và thời gian.
- Xem lý do AI gắn nhãn.
- Xem các bài viết liên quan cùng sự kiện.
- Xem Timeline và diễn biến thảo luận.
- Xem lượng bài viết và tương tác nếu có dữ liệu.
- Theo dõi trạng thái xác minh.
- Đánh dấu sự kiện cần quan tâm.
- Gửi ghi chú hoặc chuyển sự kiện cho người phụ trách nếu có quyền.
- Xem đề xuất hướng kiểm tra và phản hồi do AI tạo.

### Mức độ cảnh báo
- Low: Nội dung cần theo dõi.
- Medium: Có nhiều phản ánh hoặc chủ đề tăng.
- High: Chủ đề lan rộng hoặc có dấu hiệu ảnh hưởng đáng kể.
- Critical: Cần người phụ trách đánh giá khẩn cấp.

### Quy tắc
- Sentiment tiêu cực không đồng nghĩa với thông tin đúng.
- AI phải phân biệt phản ánh, ý kiến, cáo buộc và thông tin đã xác minh.
- Không hiển thị kết luận sai phạm nếu chưa có nguồn xác nhận.
- Người có thẩm quyền chịu trách nhiệm xác nhận mức độ rủi ro và quyết định phản hồi.

<a id="cn-14"></a>
## 14. Second Brain

Là kho tri thức cá nhân hoặc nhóm, lưu bài viết, dữ liệu tuyển sinh, tài liệu và kết quả phân tích.

### Chức năng
- Tạo Knowledge Space cá nhân/nhóm nếu được cấp quyền.
- Lưu bài viết, hồ sơ trường, ngành và bản ghi tuyển sinh.
- Lưu PDF, tài liệu và liên kết.
- Tạo ghi chú.
- Tạo Collection theo chủ đề.
- Gắn Tag.
- Liên kết các nội dung liên quan.
- Tìm kiếm trong kho tri thức.
- Đánh dấu yêu thích.
- Archive hoặc xóa nội dung theo quyền.
- Chia sẻ Knowledge Space với thành viên được cấp quyền.
- Xem nguồn gốc và lịch sử cập nhật.

### Quy tắc
- Bản lưu trong Second Brain phải giữ liên kết đến nguồn gốc.
- Khi nguồn thay đổi hoặc không còn truy cập, không tự sửa nội dung đã lưu; ghi nhận trạng thái mới.
- Nội dung chia sẻ phải tuân theo quyền của Knowledge Space.

<a id="cn-15"></a>
## 15. AI Knowledge Assistant

Cho phép hỏi đáp dựa trên dữ liệu tuyển sinh, bài viết và tài liệu mà người dùng có quyền truy cập.

### Chức năng
- Đặt câu hỏi bằng ngôn ngữ tự nhiên.
- Hỏi về một trường, ngành, mã ngành hoặc giai đoạn.
- Yêu cầu tóm tắt nhiều nguồn.
- Yêu cầu so sánh dữ liệu.
- Hỏi về tin mới trong khoảng thời gian.
- Hỏi về lịch sử thay đổi.
- Yêu cầu tạo bảng/đầu mục tổng hợp.
- Mở nguồn được trích dẫn trong câu trả lời.
- Xem những tài liệu được dùng để tạo câu trả lời.

### Ví dụ
- “Điểm chuẩn ngành Công nghệ thông tin của trường A thay đổi thế nào trong 5 năm?”
- “Tuần này có thông tin mới nào về trường B?”
- “Những trường nào có ngành X và học phí trong khoảng Y?”
- “Các phản ánh gần đây về trường C tập trung vào vấn đề gì?”

### Quy tắc
- Trả lời theo cơ chế Retrieval-Augmented Generation (RAG).
- Mỗi dữ kiện quan trọng phải có citation đến nguồn hoặc bản ghi.
- Nếu không tìm thấy dữ liệu, phải nói rõ không có dữ liệu phù hợp.
- Phân biệt dữ liệu đã xác minh và nội dung chưa xác minh.
- Không sử dụng dữ liệu ngoài phạm vi quyền truy cập của người dùng.

<a id="cn-16"></a>
## 16. Marketing Intelligence

Dành cho nhân viên Marketing/Truyền thông theo dõi thị trường và các trường cạnh tranh.

### Chức năng
- Chọn và Follow trường đối thủ.
- Theo dõi hoạt động truyền thông của đối thủ.
- Xem nội dung theo chiến dịch/chủ đề.
- So sánh tần suất đăng bài.
- So sánh chủ đề và thông điệp truyền thông.
- Phân tích nội dung tuyển sinh đang được sử dụng.
- Theo dõi xu hướng thảo luận.
- Xem phản hồi của người dùng khi có dữ liệu.
- Nhận Daily Digest và Weekly Digest.
- Xem cơ hội nội dung và chủ đề đề xuất.
- Tạo báo cáo Marketing từ dữ liệu đã thu thập.

### Quy tắc
- Không suy diễn ngân sách, hiệu quả quảng cáo hoặc chiến lược nội bộ của đối thủ nếu không có dữ liệu.
- Phân biệt chỉ số quan sát được với nhận định do AI suy luận.

<a id="cn-17"></a>
## 17. AI Content Studio

Hỗ trợ tạo bản nháp nội dung từ dữ liệu đã thu thập và phân tích.

### Chức năng
- Tóm tắt bài viết.
- Viết lại nội dung theo mục tiêu và Tone of Voice.
- Tạo bài đăng tuyển sinh.
- Tạo nội dung giới thiệu ngành/trường.
- Tạo tiêu đề và nhiều phiên bản nội dung.
- Tạo nội dung cho các kênh khác nhau.
- Đính kèm nguồn tham khảo.
- Kiểm tra dữ kiện trong bản nháp với dữ liệu nguồn.
- Lưu bản nháp.
- Chỉnh sửa và tạo phiên bản.
- Gửi duyệt nội bộ nếu có quyền.
- Xuất nội dung.

### Quy tắc
- Nội dung AI tạo ra là bản nháp, không tự động đăng lên mạng xã hội.
- Không sao chép nguyên văn nội dung có bản quyền.
- Không tự tạo điểm chuẩn, học phí, học bổng hoặc cam kết tuyển sinh.
- Dữ kiện chưa xác minh phải được cảnh báo trong bản nháp.

<a id="cn-18"></a>
## 18. Báo cáo

### Loại báo cáo
- Daily Digest: thông tin mới trong ngày.
- Weekly Digest: xu hướng và thay đổi trong tuần.
- Báo cáo trường.
- Báo cáo tuyển sinh.
- Báo cáo Social Listening.
- Báo cáo đối thủ/Marketing.
- Báo cáo Reputation & Risk.
- Báo cáo chất lượng và độ bao phủ dữ liệu nếu người dùng được cấp quyền.

### Chức năng
- Chọn phạm vi trường, ngành, nguồn và thời gian.
- Xem báo cáo trên Web App.
- Xem biểu đồ và bảng dữ liệu.
- Mở nguồn của từng nhận định.
- Xuất PDF/Excel/CSV khi được cấp quyền.
- Lưu báo cáo vào Second Brain.

<a id="cn-19"></a>
## 19. Thông báo

### Loại thông báo
- Có bài viết mới từ nguồn đang Follow.
- Có thông báo tuyển sinh mới.
- Có thay đổi điểm chuẩn/học phí/chỉ tiêu được phát hiện.
- Có tin tức mới nhắc đến trường.
- Có chủ đề tiêu cực hoặc sự kiện rủi ro mới.
- Có báo cáo Daily/Weekly Digest.
- Có nội dung được chia sẻ vào Second Brain.
- Có bản nháp cần duyệt.
- Có kết quả xử lý phản hồi đã gửi.
- Có cập nhật về yêu cầu cấp vai trò University Staff.

### Chức năng
- Nhận thông báo In-app trên Web App và Mobile App; nhận push notification trên Mobile khi đã cấp quyền; nhận Email nếu được cấu hình.
- Bật/tắt push notification. Tắt push không làm mất thông báo In-app.
- Cấu hình loại thông báo.
- Cấu hình tần suất.
- Đánh dấu đã đọc/chưa đọc.
- Mở nội dung liên quan.
- Xem lịch sử thông báo.

<a id="cn-20"></a>
## 20. Lịch sử và quản lý dữ liệu cá nhân

### Chức năng
- Xem lịch sử tìm kiếm nếu tính năng được bật.
- Xem lịch sử câu hỏi AI.
- Xem lịch sử lưu/xóa nội dung trong Second Brain.
- Xem lịch sử tạo và chỉnh sửa bản nháp.
- Tải dữ liệu cá nhân theo chính sách hệ thống.
- Yêu cầu xóa hoặc đóng tài khoản theo quy trình.
- Quản lý quyền chia sẻ nội dung cá nhân.

<a id="nguon"></a>
## 21. Quy tắc nguồn và trạng thái xác minh

Mỗi nội dung hoặc dữ kiện được hiển thị cần lưu các thông tin phù hợp:

- URL gốc hoặc định danh bài viết trên nền tảng.
- Tên nền tảng và nguồn/tài khoản.
- Thời điểm đăng (nếu nguồn cung cấp).
- Thời điểm thu thập.
- Nội dung gốc hoặc phần trích dẫn được phép lưu.
- Snapshot/bằng chứng nếu được phép lưu.
- Trạng thái truy cập nguồn.
- Trạng thái xác minh.
- Kết quả bóc tách AI và confidence score.
- Lịch sử cập nhật.

### Trạng thái xác minh
- `Verified`: Đã kiểm tra được nội dung và nguồn.
- `Partially Verified`: Có nguồn/URL nhưng chưa xác minh đầy đủ.
- `Unverified`: Chưa đủ bằng chứng.
- `Unavailable`: Nguồn hiện không còn truy cập được.
- `Conflicting`: Có dữ liệu mâu thuẫn giữa các nguồn.

Không xóa dữ liệu lịch sử chỉ vì URL không còn truy cập. Hệ thống cần lưu dấu thời gian và trạng thái cuối cùng có thể xác minh.

### Quy tắc đọc kết quả Social Listening
- Kết quả tìm kiếm chỉ là tập nội dung phát hiện được từ nguồn có thể truy cập, không phải mẫu đại diện đầy đủ cho toàn bộ dư luận trên Facebook hoặc Internet.
- Phân biệt rõ nguồn chính thức, báo chí, cộng đồng và tài khoản cá nhân; không dùng số bài thu thập được để kết luận mức độ phổ biến nếu chưa xét độ phủ nguồn và thiên lệch thu thập.
- Nhãn tiêu cực, từ khóa “phốt”, “lừa đảo” hoặc nhiều bình luận không chứng minh cáo buộc là đúng. AI phải phân biệt ý kiến, phản ánh, cáo buộc và thông tin đã xác minh; trường hợp nhạy cảm cần người có thẩm quyền kiểm tra.
- Hiển thị thời điểm đăng và thời điểm thu thập riêng biệt; chỉ số tương tác chỉ hiển thị khi nguồn cung cấp hợp lệ.

<a id="phan-quyen"></a>
## 22. Phân quyền người dùng

| Nhóm chức năng | Guest (chưa đăng nhập) | Public User (Phụ huynh/Học sinh/Sinh viên) | University Staff | University Staff có quyền Marketing/Truyền thông |
| --- | :---: | :---: | :---: | :---: |
| Tìm kiếm trường/ngành | Có | Có | Có | Có |
| Tra cứu tuyển sinh toàn quốc | Có | Có | Có | Có |
| So sánh trường/ngành | Có | Có | Có | Có |
| Social Feed | Nội dung được phép công khai | Nội dung được phép công khai | Theo quyền | Theo quyền |
| Chọn tối đa 30 trường làm việc | Không | Không | Có | Có |
| Yêu cầu quét trường đã chọn | Không | Không | Theo quyền | Theo quyền |
| Follow trường/nguồn | Không | Có | Có | Có |
| Second Brain cá nhân | Không | Có | Có | Có |
| Knowledge Space nhóm | Không | Theo quyền | Theo quyền | Theo quyền |
| Reputation Monitoring | Không | Nội dung công khai được phép | Theo quyền | Có |
| Marketing Intelligence | Không | Không | Theo quyền | Có |
| AI Content Studio | Không | Không hoặc giới hạn | Theo quyền | Có |
| Quản lý nguồn thu thập/Connector | Không | Không | Không | Không |
| Quản trị người dùng/hệ thống | Không | Không | Không | Không |
| AI Knowledge Assistant | Không | Trên dữ liệu được phép | Theo quyền | Theo quyền |
| Gửi phản hồi dữ liệu/phân loại sai | Không | Có | Có | Có |
| Gửi yêu cầu cấp vai trò University Staff | Không | Có | Không áp dụng | Không áp dụng |

Quyền thực tế được kiểm soát bằng RBAC và phạm vi dữ liệu được cấp. University Staff không mặc nhiên có quyền quản trị Connector hoặc xem dữ liệu nội bộ của toàn hệ thống. Public User chỉ xem dữ liệu công khai đã được phép hiển thị.

<a id="cn-web-mobile"></a>
### 23. Hỗ trợ Web App và Mobile App
- Tất cả chức năng nghiệp vụ được cấp cho từng vai trò trong tài liệu này phải sử dụng được trên cả Web App và Mobile App.
- Hai nền tảng dùng chung tài khoản, dữ liệu, quyền truy cập, danh sách trường làm việc, bộ lọc và trạng thái theo dõi.
- Người dùng có thể tra cứu tuyển sinh, chọn trường, xem Social Feed, lọc Social Listening, Follow, sử dụng Second Brain, AI Assistant, Content Studio (nếu có quyền), xem báo cáo và nhận thông báo trên cả Web và Mobile.
- Bố cục được tối ưu theo kích thước màn hình; không loại bỏ chức năng nghiệp vụ chỉ vì người dùng đang dùng điện thoại.
- Nếu một thao tác cần màn hình lớn hoặc xác nhận bảo mật bổ sung, Mobile phải cung cấp luồng tương đương hoặc hướng dẫn tiếp tục an toàn, không âm thầm bỏ chức năng.


---

## Phụ lục A. Quy tắc phạm vi và cách hiểu dữ liệu

1. **Phạm vi toàn quốc là phạm vi danh mục và mục tiêu vận hành của hệ thống**, không phải lời cam kết rằng mọi trường đều có đủ dữ liệu hoặc mọi nguồn đều truy cập được.
2. **Giới hạn 30 trường chỉ thuộc danh sách làm việc của từng University Staff.** Nó không giới hạn Public User tra cứu danh mục toàn quốc và không giới hạn các nhiệm vụ thu thập toàn hệ thống do Admin/Data Manager điều phối.
3. **Chọn để xem khác với chọn để quét.** Xem chỉ lọc dữ liệu đã có; quét tạo yêu cầu thu thập mới và phải qua kiểm tra quyền, lịch, quota và hàng đợi.
4. **Facebook theo phương án kết hợp:** xem mục 09 và Đặc tả Admin, mục 15.
5. **Ưu tiên không mất phí dịch vụ:** không yêu cầu người dùng mua Apify/Actor hoặc API thu thập trả phí. Hệ thống ưu tiên API có hạn mức miễn phí, phần mềm mã nguồn mở và mô hình AI chạy cục bộ; chi phí hạ tầng thực tế phụ thuộc môi trường triển khai.
6. **AI là công cụ hỗ trợ:** dữ liệu tuyển sinh quan trọng và nội dung cáo buộc/rủi ro phải có nguồn và quy trình kiểm tra; confidence score không thay thế xác minh.
7. **Độ phủ và thiên lệch:** Social Feed phản ánh những gì hệ thống phát hiện và truy cập được. Người dùng cần xem trạng thái nguồn/độ phủ trước khi diễn giải số lượng bài viết hoặc xu hướng thành ý kiến đại diện cho toàn bộ cộng đồng.

## Phụ lục B. Ba pipeline AI và kết quả người dùng nhìn thấy

Phân công chi tiết theo Đặc tả Admin, mục 13. Tên gọi AI 1/2/3 là phân nhóm nghiệp vụ; không bắt buộc huấn luyện ba mô hình độc lập.

| Pipeline | Nhiệm vụ | Người dùng nhìn thấy |
|---|---|---|
| AI 1 | Thu thập, lấy nội dung (gồm OCR/PDF), chuẩn hóa, lọc trùng sơ bộ | Bài viết/tài liệu đã chuẩn hóa, nguồn, trạng thái thu thập, cảnh báo thiếu dữ liệu |
| AI 2 | Trích xuất dữ kiện tuyển sinh, nhận diện trường/ngành/chủ đề, cảm xúc, rủi ro, gom sự kiện | Dữ liệu tuyển sinh (sau khi được công bố), bộ lọc, nhãn, timeline, thống kê, cảnh báo có giải thích |
| AI 3 | Tóm tắt, viết lại, tạo bản nháp, đối chiếu dữ kiện với nguồn | Bản nháp chỉnh sửa được, phiên bản, nguồn tham khảo, trạng thái duyệt |

### Quy tắc hiển thị
- Giao diện phải thể hiện khi AI đang xử lý, hoàn tất, thất bại hoặc không đủ dữ liệu.
- Không hiển thị kết quả AI giả lập như kết quả đã chạy thật.
- Mỗi nhận định quan trọng phải mở được nguồn/bằng chứng đầu vào khi có.
- Nhãn tiêu cực/cáo buộc không được trình bày như sự thật đã xác minh.
- AI 3 không tự động đăng nội dung lên Facebook hoặc nền tảng khác.
