# Admission & Social Intelligence — Đặc tả chức năng Admin

> **Phiên bản:** v3

>**Trạng thái:** Bản đặc tả chức năng
>
> Tài liệu này mô tả yêu cầu chức năng và quy tắc nghiệp vụ. Các chỉ tiêu hiệu năng, quota nền tảng và quyền API phải được xác nhận trong giai đoạn triển khai/thử nghiệm, không được xem là cam kết sẵn có.

Tài liệu mô tả chức năng quản trị và vận hành dành cho **System Admin, Data Manager, AI Reviewer, Content Reviewer**; đồng thời quy định các quyền nghiệp vụ được cấp cho **University Staff** và người dùng bên ngoài là **Phụ huynh/Học sinh/Sinh viên**.

Admin quản lý danh mục trường đại học toàn quốc, dữ liệu tuyển sinh 5 năm gần nhất, nguồn thu thập, Connector, lịch chạy, chất lượng dữ liệu, ba pipeline AI, cảnh báo, phân quyền và hoạt động hệ thống. Dữ liệu tuyển sinh được cập nhật theo từng năm và phải giữ lịch sử, không ghi đè dữ liệu các năm trước.

**Phạm vi toàn quốc và phạm vi làm việc cá nhân:** danh mục và nghiệp vụ dữ liệu tuyển sinh hướng đến tất cả trường đại học trên cả nước; hệ thống tổ chức thu thập dữ liệu từ các nguồn hợp lệ đã phát hiện/đăng ký trên phạm vi toàn quốc. Với dữ liệu truyền thông, hệ thống cũng hướng đến phạm vi toàn quốc nhưng độ phủ thực tế phụ thuộc khả năng phát hiện nguồn, quyền truy cập và giới hạn từng nền tảng; không đồng nghĩa có thể thu thập được nội dung từ mọi trường hoặc mọi tài khoản. University Staff có thể chọn tối đa 30 trường cho danh sách làm việc cá nhân để lọc, xem và gửi yêu cầu quét. Giới hạn này không giới hạn danh mục trường, không giới hạn phạm vi thu thập toàn hệ thống và không phải hạn mức chung giữa các nhân viên.

> **Ranh giới quan trọng:** Admin quản lý cấu hình và vận hành hệ thống; không mặc định được phép vượt quyền truy cập của nền tảng nguồn. Ưu tiên API miễn phí và công cụ mã nguồn mở; không phụ thuộc dịch vụ thu thập trả phí. Mọi hoạt động thu thập phải tuân thủ quyền API, điều khoản nền tảng, chính sách truy cập và quy định bảo vệ dữ liệu. Không cam kết thu thập toàn bộ Facebook hoặc nền tảng khác. Trong phạm vi đặc tả không mua dịch vụ/Actor/API thu thập trả phí và không dùng dịch vụ trả phí làm phụ thuộc bắt buộc; ưu tiên API miễn phí trong quota, phần mềm mã nguồn mở và mô hình chạy cục bộ.

## Mục lục

- [01. Đăng nhập Admin và bảo mật](#ad-01)
- [02. Dashboard quản trị](#ad-02)
- [03. Quản lý người dùng](#ad-03)
- [04. Quản lý vai trò và phân quyền](#ad-04)
- [05. Quản lý trường](#ad-05)
- [06. Quản lý ngành và mã ngành](#ad-06)
- [07. Quản lý dữ liệu tuyển sinh](#ad-07)
- [08. Quản lý nguồn dữ liệu](#ad-08)
- [09. Connector và quyền truy cập nền tảng](#ad-09)
- [10. Data Collection Jobs](#ad-10)
- [11. Quản lý Raw Data và bằng chứng](#ad-11)
- [12. Data Quality & Deduplication](#ad-12)
- [13. AI Extraction & Analysis](#ad-13)
- [14. Kiểm duyệt dữ liệu AI](#ad-14)
- [15. Social Listening Configuration](#ad-15)
- [16. Reputation & Risk Management](#ad-16)
- [17. Quản lý Follow và báo cáo tự động](#ad-17)
- [18. Second Brain Administration](#ad-18)
- [19. AI Content Governance](#ad-19)
- [20. Notification Management](#ad-20)
- [21. Report & Export Management](#ad-21)
- [22. System Configuration](#ad-22)
- [23. Monitoring, Logs và Audit](#ad-23)
- [24. Backup, Retention và Data Lifecycle](#ad-24)
- [25. Quy trình vận hành chính](#quy-trinh)
- [26. Phân quyền Admin](#phan-quyen)
- [27. Hỗ trợ Web và Mobile](#ad-web-mobile)

<a id="ad-01"></a>
## 01. Đăng nhập Admin và bảo mật

### Chức năng
- Đăng nhập bằng tài khoản Admin.
- Hỗ trợ Multi-Factor Authentication (MFA) nếu được cấu hình.
- Quên và đặt lại mật khẩu theo quy trình an toàn.
- Quản lý phiên đăng nhập.
- Tự động hết hạn phiên không hoạt động.
- Khóa tạm thời khi phát hiện đăng nhập bất thường.
- Ghi nhận IP/thiết bị theo chính sách bảo mật.
- Yêu cầu xác nhận lại khi thực hiện thao tác nhạy cảm.

<a id="ad-02"></a>
## 02. Dashboard quản trị

### Thông tin tổng quan
- Tổng số người dùng và người dùng đang hoạt động.
- Tổng số trường, ngành và bản ghi tuyển sinh.
- Số nguồn đang hoạt động/tạm lỗi.
- Số bài viết đã thu thập theo nền tảng.
- Số nhiệm vụ đang chạy, chờ chạy và thất bại.
- Tỷ lệ thu thập thành công.
- Số dữ liệu trùng lặp/chưa xác minh/mâu thuẫn.
- Số tác vụ AI đang xử lý.
- Số sự kiện Reputation đang mở.
- Số phản hồi người dùng và yêu cầu tài khoản University Staff đang chờ xử lý.
- Dung lượng Database và File Storage.
- Cảnh báo hệ thống và lỗi gần đây.

### Chức năng
- Lọc thống kê theo thời gian, nền tảng và loại dữ liệu.
- Mở màn hình quản lý tương ứng từ từng chỉ số.
- Xem tình trạng dịch vụ và Connector.

<a id="ad-03"></a>
## 03. Quản lý người dùng

### Chức năng
- Xem danh sách người dùng.
- Tìm theo tên, email và trạng thái.
- Xem hồ sơ người dùng.
- Tạo tài khoản theo chính sách.
- Cập nhật thông tin được phép.
- Kích hoạt, khóa hoặc vô hiệu hóa tài khoản.
- Gán vai trò.
- Gán người dùng vào tổ chức/đơn vị.
- Đặt lại trạng thái xác thực khi cần.
- Xem lịch sử đăng nhập và hoạt động quản trị liên quan.
- Xử lý yêu cầu hỗ trợ tài khoản.

### Trạng thái tài khoản
- `Pending`: Chờ xác thực/kích hoạt.
- `Active`: Đang hoạt động.
- `Suspended`: Tạm khóa.
- `Disabled`: Đã vô hiệu hóa.

### Xét duyệt yêu cầu tài khoản University Staff
- Người đã có tài khoản Public User gửi yêu cầu, gồm: trường công tác, họ tên, đơn vị/chức vụ, email công vụ thuộc tên miền của trường hoặc giấy tờ xác nhận công tác.
- System Admin đối chiếu rồi `Duyệt`, `Yêu cầu bổ sung` hoặc `Từ chối` (ghi lý do). Email đúng tên miền chỉ là một căn cứ, không tự động duyệt.
- Trạng thái yêu cầu: `Submitted`, `Need More Info`, `Approved`, `Rejected`.
- Khi `Approved`, hệ thống gán vai trò University Staff kèm phạm vi trường công tác. Quyền Marketing/Truyền thông được cấp riêng. Phạm vi trường công tác khác với danh sách tối đa 30 trường làm việc.
- System Admin thu hồi vai trò khi người dùng không còn công tác; tài khoản trở về Public User.
- Giấy tờ xác nhận chỉ System Admin được xem, lưu theo chính sách tại mục 24.

<a id="ad-04"></a>
## 04. Quản lý vai trò và phân quyền

Sử dụng Role-Based Access Control (RBAC), kết hợp phạm vi dữ liệu theo tổ chức/trường.

### Vai trò đề xuất
- `System Admin`: Quản trị tài khoản, vai trò, cấu hình và vận hành toàn hệ thống.
- `Data Manager`: Quản lý danh mục trường/ngành, dữ liệu tuyển sinh, nguồn, Connector và chất lượng dữ liệu.
- `AI Reviewer`: Kiểm duyệt kết quả trích xuất, chuẩn hóa và phân tích AI.
- `Content Reviewer`: Duyệt nội dung do AI hỗ trợ tạo.
- `University Staff`: Cán bộ/nhân viên trường; sử dụng chức năng nghiệp vụ theo quyền được cấp. Quyền Marketing/Truyền thông là nhóm quyền mở rộng của vai trò này, không bắt buộc tạo một loại tài khoản riêng.
- `Public User`: Phụ huynh/Học sinh/Sinh viên đã đăng nhập; tra cứu và theo dõi thông tin công khai theo quyền.
- `Guest`: Khách chưa đăng nhập (không phải vai trò có tài khoản); chỉ tìm kiếm, tra cứu, so sánh dữ liệu tuyển sinh đã công bố và xem nội dung công khai được phép.

Có thể phân công một người dùng kiêm nhiệm nhiều nhóm quyền, nhưng phải kiểm soát theo nguyên tắc quyền tối thiểu (Least Privilege). Không tạo vai trò `School Manager` hoặc `Organization Admin` riêng nếu chỉ khác phạm vi dữ liệu; dùng thuộc tính tổ chức/trường được phân công để giới hạn dữ liệu.

### Chức năng
- Tạo/sửa vai trò.
- Gán quyền xem, tạo, sửa, xóa, duyệt và xuất dữ liệu.
- Giới hạn dữ liệu theo tổ chức/trường.
- Cấu hình quyền truy cập Second Brain.
- Cấu hình quyền xem dữ liệu nhạy cảm.
- Kiểm tra quyền trước khi thực hiện thao tác.
- Ghi Audit Log khi thay đổi phân quyền.

<a id="ad-05"></a>
## 05. Quản lý trường

### Chức năng
- Quản lý danh mục **tất cả trường đại học trên toàn quốc**: các cơ sở giáo dục đại học có tuyển sinh trình độ đại học, gồm đại học, trường đại học và **học viện** (ví dụ Học viện Ngân hàng). Không đưa vào danh mục: trường cao đẳng và viện chỉ đào tạo sau đại học.
- Thêm, sửa, lưu trữ hồ sơ trường; nhập/xuất danh mục trường.
- Quản lý mã trường, tên chính thức, tên viết tắt, tên cũ và alias.
- Quản lý địa chỉ, tỉnh/thành, loại hình và website.
- Quản lý Fanpage/tài khoản chính thức đã xác minh và các nguồn cộng đồng/báo chí liên quan.
- Liên kết nhiều nguồn dữ liệu với một trường.
- Gộp bản ghi trường trùng sau khi đối chiếu.
- Quản lý lịch sử đổi tên/thay đổi thông tin.
- Xem nguồn chứng minh thông tin trường và trạng thái xác minh.

### Quy tắc
- Không gộp trường chỉ dựa trên tên gần giống.
- Mọi thao tác gộp phải có khả năng hoàn tác hoặc lưu lịch sử đối chiếu.
- Mã trường và định danh nội bộ phải ổn định, không dùng tên trường làm khóa chính.

<a id="ad-06"></a>
## 06. Quản lý ngành và mã ngành

### Chức năng
- Thêm/sửa ngành và mã ngành.
- Quản lý tên ngành, alias và nhóm lĩnh vực.
- Liên kết ngành với trường.
- Quản lý thời gian áp dụng mã ngành.
- Ghi nhận ngành đổi tên, đổi mã, mở mới hoặc ngừng tuyển sinh.
- Đối chiếu mã ngành giữa các nguồn.
- Gộp bản ghi ngành trùng sau khi kiểm tra.
- Nhập/xuất dữ liệu ngành.
- Xem nguồn và lịch sử thay đổi.

<a id="ad-07"></a>
## 07. Quản lý dữ liệu tuyển sinh

### Phạm vi và nhóm dữ liệu
- Phạm vi: tất cả trường đại học trên toàn quốc.
- Thời gian: 5 năm tuyển sinh gần nhất; mỗi năm tạo một đợt cập nhật mới.
- Dữ liệu lịch sử được giữ nguyên; năm mới được bổ sung thành phiên bản/bản ghi mới, không ghi đè dữ liệu cũ.

Nhóm dữ liệu:
- Điểm trúng tuyển (điểm chuẩn) và ngưỡng đầu vào.
- Phương thức xét tuyển.
- Tổ hợp môn.
- Chỉ tiêu.
- Học phí.
- Học bổng.
- Điều kiện xét tuyển.
- Thời gian tuyển sinh.
- Đề án và tài liệu tuyển sinh.

### Chức năng
- Nhập dữ liệu thủ công.
- Import Excel/CSV.
- Nhận dữ liệu từ AI Extraction.
- Sửa dữ liệu sau kiểm duyệt.
- Gắn trường, ngành, mã ngành và năm tuyển sinh.
- Gắn phương thức, tổ hợp và thang điểm.
- Lưu nguồn cho từng bản ghi.
- Quản lý trạng thái xác minh.
- Phát hiện dữ liệu thiếu hoặc mâu thuẫn.
- Khóa bản ghi đã xác minh nếu không có quyền sửa.
- Quản lý phiên bản và lịch sử thay đổi.
- Xuất dữ liệu theo bộ lọc.

### Quy tắc dữ liệu
- Dữ liệu lịch sử không bị ghi đè.
- Mỗi bản ghi điểm phải thuộc một trong hai loại:
  - `Điểm trúng tuyển`: mức điểm để trúng tuyển vào ngành/chương trình. “Điểm chuẩn” là tên gọi thông dụng của loại này, không phải loại riêng.
  - `Ngưỡng đầu vào`: mức tối thiểu để được xét tuyển (thường gọi là điểm sàn, điểm nhận hồ sơ). Đạt ngưỡng không có nghĩa là trúng tuyển.
- Không dùng loại này thay cho loại kia khi nhập liệu, hiển thị hoặc so sánh.
- Bản ghi điểm cần có ngữ cảnh phương thức, tổ hợp và thang điểm.
- Khi sửa dữ liệu đã xác minh, phải lưu giá trị cũ, giá trị mới, người sửa, thời gian và lý do.

### Trạng thái công bố
Trạng thái công bố (bản ghi đã hiển thị cho người dùng hay chưa) tách biệt với trạng thái xác minh (mục 12).

| Trạng thái công bố | Ý nghĩa | Người dùng thấy |
|---|---|:---:|
| `Draft` | Mới nhập/trích xuất, chưa gửi duyệt | Không |
| `Pending Review` | Chờ người duyệt | Không |
| `Published` | Đã duyệt và công bố | Có |
| `Withdrawn` | Đã thu hồi do sai hoặc theo yêu cầu hợp lệ (ghi lý do) | Không |
| `Superseded` | Đã có phiên bản mới thay thế | Chỉ trong lịch sử phiên bản |

- Data Manager (hoặc System Admin) công bố và thu hồi; AI Reviewer chỉ duyệt kết quả trích xuất.
- Được công bố: `Verified`; `Partially Verified` (kèm nhãn); `Conflicting` sau khi người duyệt xem xét (hiển thị đủ các giá trị và nguồn, kèm nhãn).
- Không công bố mới bản ghi `Unverified` hoặc `Unavailable`. Bản ghi đã công bố mà nguồn không còn truy cập được vẫn hiển thị với nhãn `Unavailable`.
- Quy tắc này áp dụng cho dữ liệu tuyển sinh. Bài viết Social hiển thị theo quyền và luôn kèm nhãn xác minh.

### Quy trình cập nhật hằng năm
- Tạo đợt cập nhật cho năm tuyển sinh mới.
- Thu thập thông báo, đề án và dữ liệu từ nguồn chính thức của các trường đại học trên toàn quốc.
- AI 1 thu thập, lấy nội dung văn bản và chuẩn hóa định dạng; AI 2 trích xuất dữ kiện tuyển sinh (điểm, chỉ tiêu, học phí...); hệ thống phát hiện thiếu, trùng và mâu thuẫn.
- Data Manager/Reviewer kiểm tra dữ liệu quan trọng trước khi công bố.
- Lưu năm tuyển sinh, ngày thu thập, nguồn, trạng thái xác minh và lịch sử phiên bản.
- Dữ liệu 5 năm gần nhất được cung cấp để tra cứu; khi sang năm mới, hệ thống cập nhật cửa sổ 5 năm theo chính sách nhưng không tự xóa dữ liệu lịch sử đã lưu.

<a id="ad-08"></a>
## 08. Quản lý nguồn dữ liệu

### Chức năng
- Thêm nguồn Website, RSS, báo chí và nguồn mạng xã hội.
- Gán loại nguồn và liên kết với một hoặc nhiều trường/nhóm trường.
- Lưu URL, tên hiển thị, định danh nguồn và nền tảng.
- Phân loại Official, News, Community, Social và Educational.
- Đánh dấu nguồn chính thức sau khi kiểm tra; phân biệt nguồn chính thức với nguồn do cộng đồng/người dùng đăng.
- Kiểm tra khả năng truy cập và quyền thu thập trước khi bật nguồn.
- Bật/tắt nguồn, tạm ngừng thu thập và cấu hình tần suất.
- Xem lịch sử trạng thái, lỗi và lần thu thập gần nhất.
- Gộp hoặc xử lý nguồn trùng.
- Đánh giá độ tin cậy nguồn theo tiêu chí nội bộ; không xem nhãn độ tin cậy là kết luận đúng/sai của nội dung.
- Hỗ trợ phát hiện nguồn Facebook liên quan thông qua Fanpage đã xác định và cơ chế tìm kiếm nội dung công khai được nền tảng cho phép (nếu khả dụng).

### Trường thông tin nguồn
- `source_id`, `source_type`, `platform`.
- `source_name`, `source_url`, `external_id` nếu có.
- `school_id` hoặc danh sách trường/chủ đề liên quan.
- `source_category`: Official, News, Community, Social hoặc Educational.
- `access_method`: API, RSS, website crawler hoặc phương thức được phép khác.
- `permission_status`, `coverage_status`, `collection_frequency`.
- `last_success_at`, `last_error`, `source_reliability`, `status`.
- `discovered_at`, `verified_at` và thông tin người xác minh nếu có.

### Đo lường độ bao phủ nguồn
- Theo dõi riêng **độ phủ danh mục trường** (số trường có hồ sơ / số trường trong danh mục) và **độ phủ nguồn** (số nguồn có thể truy cập / số nguồn đã phát hiện hoặc xác minh).
- Với mỗi trường, hiển thị số nguồn đã phát hiện, số nguồn đã xác minh, số nguồn truy cập được, số nguồn bị giới hạn và thời điểm kiểm tra gần nhất.
- Không dùng số lượng trường trong danh mục để suy ra hệ thống đã thu thập đủ dữ liệu truyền thông của các trường đó.
- Mọi bài viết/bản ghi phải giữ provenance: nền tảng, URL hoặc external ID, thời điểm đăng (nếu có), thời điểm thu thập, Connector, trạng thái truy cập và phiên bản xử lý AI.

<a id="ad-09"></a>
## 09. Connector và quyền truy cập nền tảng

Quản lý các kết nối kỹ thuật tới nền tảng bên ngoài.

### Chức năng
- Cấu hình Connector cho Website/RSS và API chính thức của nền tảng được hỗ trợ.
- Ưu tiên API miễn phí, thư viện mã nguồn mở và dịch vụ có hạn mức miễn phí; không sử dụng Apify hoặc dịch vụ thu thập trả phí trong quy trình mặc định.
- Quản lý Meta Developer App/ứng dụng nền tảng, thông tin xác thực trong Secret Manager và quyền được cấp.
- Tài khoản Facebook dùng để quản lý ứng dụng/ủy quyền là cấu hình cấp hệ thống; University Staff không phải cung cấp tài khoản Facebook cá nhân để sử dụng hệ thống.
- Kiểm tra kết nối, quyền, quota/rate limit và token hết hạn.
- Cấu hình phạm vi dữ liệu được phép truy cập theo từng Connector/nguồn.
- Ngắt kết nối, thu hồi thông tin xác thực và lưu lịch sử thay đổi.
- Hiển thị rõ loại dữ liệu Connector thực tế truy cập được: Page, bài viết, bình luận hoặc loại nội dung khác.

### Quy tắc
- Không lưu API secret/token dạng văn bản thuần trong Database hoặc log.
- Không dùng cookie/tài khoản cá nhân, tự động hóa đăng nhập để né API, CAPTCHA hoặc cơ chế kiểm soát truy cập.
- Phạm vi và giới hạn thu thập Facebook áp dụng theo mục 15.
- Không đánh dấu một nền tảng “đã tích hợp đầy đủ” nếu chỉ truy cập được một phần dữ liệu.
- Phải hiển thị rõ giới hạn API, quyền được cấp, dữ liệu thực tế và phần không thể truy cập.
- Không chuyển sang dịch vụ trả phí khi Connector miễn phí thất bại; ghi nhận trạng thái không khả dụng và thông báo cho người quản trị.

<a id="ad-10"></a>
## 10. Data Collection Jobs

### Chức năng
- Tạo nhiệm vụ thu thập theo nguồn, trường, từ khóa hoặc chủ đề.
- Hỗ trợ nhiệm vụ toàn hệ thống cho danh mục trường đại học trên toàn quốc; phạm vi thực tế phụ thuộc nguồn được phát hiện, quyền truy cập và khả năng kỹ thuật.
- Tiếp nhận yêu cầu quét theo trường từ University Staff; kiểm tra quyền người dùng, nguồn khả dụng và chính sách lịch chạy trước khi đưa vào hàng đợi.
- Chọn khoảng thời gian cần thu thập nếu nguồn hỗ trợ.
- Lập lịch theo giờ/ngày/tuần; chạy ngay, tạm dừng/tiếp tục/hủy nhiệm vụ.
- Xem hàng đợi, tiến độ và kết quả từng nguồn.
- Tự động retry theo chính sách; giới hạn tốc độ truy cập và chống chạy trùng.
- Chạy incremental collection để lấy nội dung mới/thay đổi thay vì tải lại toàn bộ khi nguồn hỗ trợ.
- Xem log, lỗi và chạy lại nhiệm vụ thất bại.
- Tách biệt yêu cầu “lọc/xem dữ liệu đã có” với yêu cầu “tạo Collection Job mới” để tránh quét không cần thiết.

### Quy tắc phạm vi
- Giới hạn tối đa 30 trường áp dụng cho danh sách làm việc cá nhân của từng University Staff, không áp dụng cho danh mục trường, phạm vi thu thập toàn hệ thống hoặc tổng số trường của tất cả nhân viên.
- Mỗi nhân viên có danh sách lựa chọn độc lập; thay đổi danh sách chỉ thay đổi phạm vi làm việc/hiển thị và yêu cầu quét của tài khoản đó.
- Bỏ chọn trường không xóa dữ liệu đã thu thập, không xóa lịch sử và không tự động dừng các nhiệm vụ toàn hệ thống.
- Nhiệm vụ quét theo yêu cầu vẫn chịu giới hạn quyền truy cập, lịch chạy, quota và chính sách chống tải.

### Trạng thái
- `Draft`.
- `Scheduled`.
- `Queued`.
- `Running`.
- `Paused`.
- `Completed`.
- `Partial`.
- `Failed`.
- `Cancelled`.

### Thông tin kết quả
- Số bản ghi phát hiện.
- Số bản ghi mới.
- Số bản ghi trùng.
- Số bản ghi lỗi.
- Thời gian bắt đầu/kết thúc.
- Nguồn và Connector sử dụng.
- Lý do không thu thập được nếu có.

<a id="ad-11"></a>
## 11. Quản lý Raw Data và bằng chứng

### Chức năng
- Xem dữ liệu thô theo nguồn.
- Xem URL gốc và external ID.
- Xem thời gian đăng/thu thập.
- Xem nội dung gốc trong phạm vi được phép lưu.
- Lưu Snapshot hoặc metadata bằng chứng khi được phép.
- Kiểm tra URL còn hoạt động.
- Xem lịch sử kiểm tra URL.
- Liên kết Raw Data với bài viết chuẩn hóa.
- Đánh dấu nội dung bị xóa/ẩn/không truy cập được.
- Quản lý yêu cầu gỡ bỏ hoặc giới hạn lưu trữ theo chính sách.

### Quy tắc
- Không được khẳng định bài viết tồn tại chỉ từ nội dung do AI tạo.
- Bằng chứng phải trỏ đến URL/ID hoặc bản lưu hợp lệ.
- Nếu nội dung gốc không được phép lưu, chỉ lưu metadata và liên kết cần thiết.
- Không thay đổi Raw Data khi chỉnh sửa kết quả AI.

<a id="ad-12"></a>
## 12. Data Quality & Deduplication

### Chức năng
- Phát hiện bài viết trùng URL/ID.
- Phát hiện bài đăng lại hoặc nội dung gần giống.
- Chuẩn hóa tên trường/ngành.
- Phát hiện dữ liệu tuyển sinh thiếu trường thông tin.
- Phát hiện điểm số bất thường.
- Phát hiện mâu thuẫn giữa các nguồn.
- Gắn nhãn `Verified`, `Partially Verified`, `Unverified`, `Unavailable`, `Conflicting`.
- Tạo hàng đợi xử lý dữ liệu lỗi.
- Cho phép người kiểm duyệt xác nhận, sửa hoặc từ chối kết quả.
- Theo dõi tỷ lệ lỗi và chất lượng theo nguồn.

### Quy tắc
- Deduplication không được xóa các bản đăng riêng biệt nếu chúng có ý nghĩa về thời gian hoặc phản ứng cộng đồng.
- Khi hợp nhất, phải giữ liên kết tới tất cả nguồn/bản ghi gốc.
- Mọi sửa đổi thủ công phải có Audit Log.

<a id="ad-13"></a>
## 13. AI Extraction & Analysis

Quản lý các pipeline AI dùng để xử lý dữ liệu sau thu thập.

### AI Agent 1 — Data Collector & Extractor
- Nhận nhiệm vụ từ Collection Queue và gọi Connector tương ứng.
- Thu thập nội dung/metadata được phép từ website, RSS, Facebook và nền tảng có Connector khả dụng.
- Trích xuất nội dung thô (văn bản, bảng, metadata) từ HTML, PDF, tài liệu và hình ảnh, gồm cả OCR khi cần.
- Chuẩn hóa encoding, ngày giờ, tên trường, alias và cấu trúc bản ghi.
- Không trích xuất dữ kiện tuyển sinh có cấu trúc (điểm, chỉ tiêu, học phí...); việc này thuộc AI Agent 2.
- Phân tách nội dung và metadata; phát hiện dữ liệu thiếu, sai định dạng và trùng lặp sơ bộ.
- Gắn nguồn, URL/external ID, thời điểm đăng/thu thập, phương thức truy cập và bằng chứng.
- Đưa dữ liệu đã chuẩn hóa vào hàng đợi để AI Agent 2 phân tích.
- AI 1 là pipeline xử lý thực tế gồm bộ điều phối thu thập, Connector, bộ trích xuất và bộ chuẩn hóa; không chỉ là giao diện gọi AI hoặc mô tả mô phỏng. Cần phân biệt: Scrapy/Playwright/API Connector là công cụ thu thập, bản thân chúng không phải AI; phần AI/logic thông minh đảm nhiệm nhận diện cấu trúc, trích xuất, chuẩn hóa và đánh giá dữ liệu.

### AI Agent 2 — Data Analyst & Social Intelligence
- Phân loại chủ đề và nhận diện trường/ngành/tổ chức được nhắc đến.
- Từ nội dung do AI 1 cung cấp, trích xuất dữ kiện tuyển sinh: mã ngành, phương thức, tổ hợp, điểm trúng tuyển, ngưỡng đầu vào, thang điểm, học phí, chỉ tiêu và thời gian.
- Phân tích Sentiment; phân biệt ý kiến, phản ánh, cáo buộc và thông tin đã xác minh.
- Phát hiện chủ đề, xu hướng, thay đổi bất thường và mức độ lan truyền khi có đủ dữ liệu.
- Gom nhóm bài viết thành sự kiện; phát hiện dữ liệu mâu thuẫn giữa các nguồn.
- Tính Extraction Confidence/Classification Confidence và tạo bản tóm tắt có dẫn nguồn.
- AI 2 phải thực hiện phân tích trên dữ liệu thu thập thật; kết quả là tín hiệu hỗ trợ, không thay thế xác minh của con người. Có thể kết hợp mô hình phân loại tiếng Việt chạy cục bộ (ví dụ PhoBERT khi phù hợp), thuật toán thống kê và mô hình ngôn ngữ mã nguồn mở; lựa chọn mô hình phải dựa trên đánh giá thực nghiệm, không mặc định một mô hình đạt chất lượng chỉ vì đã tích hợp.

### AI Agent 3 — Content Writer
- Tóm tắt nội dung và tổng hợp nhiều nguồn.
- Viết lại theo Tone of Voice và mục tiêu truyền thông.
- Tạo nội dung tuyển sinh/Marketing, tiêu đề, nội dung đa kênh.
- Tạo báo cáo và bản nháp phản hồi.
- Kiểm tra dữ kiện với nguồn, đánh dấu thông tin chưa xác minh và gắn nguồn tham khảo.
- AI 3 phải tạo được bản nháp thực tế từ dữ liệu đầu vào; không tự động xuất bản nội dung. Ưu tiên mô hình chạy cục bộ hoặc lựa chọn miễn phí có giới hạn; không mặc định gọi LLM API trả phí. Nếu không có mô hình khả dụng, hệ thống phải báo chức năng tạm không sẵn sàng thay vì giả lập kết quả.

### Chức năng quản trị AI
- Chọn model/provider.
- Quản lý prompt/template.
- Quản lý version pipeline.
- Cấu hình ngưỡng confidence.
- Cấu hình retry và timeout.
- Theo dõi token/cost nếu nhà cung cấp hỗ trợ.
- Theo dõi thời gian xử lý.
- Chạy thử trên tập dữ liệu mẫu.
- So sánh version AI.
- Tắt pipeline khi có lỗi.
- Rollback về version ổn định.

<a id="ad-14"></a>
## 14. Kiểm duyệt dữ liệu AI

### Chức năng
- Xem hàng đợi kết quả confidence thấp.
- Xem Raw Data và nguồn gốc cạnh kết quả AI.
- Xem trường dữ liệu AI đã bóc tách.
- Chấp nhận kết quả.
- Sửa kết quả.
- Từ chối kết quả.
- Đánh dấu cần bổ sung nguồn.
- Ghi lý do kiểm duyệt.
- Chuyển trường hợp mâu thuẫn cho Data Manager.
- Ghi nhận kết quả kiểm duyệt làm dữ liệu đánh giá AI.

### Quy tắc
- Dữ liệu quan trọng như điểm chuẩn, mã ngành và học phí cần quy trình kiểm tra phù hợp trước khi công bố.
- Kết quả confidence cao không tự động đồng nghĩa với đúng.
- Người duyệt phải nhìn thấy nguồn và ngữ cảnh trích xuất.

### Hàng đợi phản hồi từ người dùng
Tiếp nhận báo cáo từ người dùng đã đăng nhập, tách riêng với hàng đợi confidence thấp.

- Loại phản hồi: gán nhầm trường, phân loại sai (chủ đề/cảm xúc/rủi ro), dữ liệu tuyển sinh sai.
- Thông tin: người báo, đối tượng bị báo, loại, mô tả, nguồn đối chiếu (nếu có), thời điểm.
- Phân công: AI Reviewer xử lý gán trường và phân loại; Data Manager xử lý dữ liệu tuyển sinh.
- Trạng thái: `New`, `In Review`, `Accepted`, `Rejected`. Đóng phản hồi phải ghi lý do; người báo được thông báo kết quả.
- Gộp các báo cáo trùng cùng một đối tượng và giữ danh sách người báo.
- Khi `Accepted`: sửa nhãn/bản ghi, lưu giá trị cũ và mới vào Audit Log, không sửa Raw Data. Dữ liệu tuyển sinh đã công bố được sửa bằng phiên bản mới.
- Phản hồi không tự động làm thay đổi dữ liệu đang hiển thị.

<a id="ad-15"></a>
## 15. Social Listening Configuration

### Chức năng
- Quản lý danh sách từ khóa theo trường/ngành/chủ đề.
- Cấu hình từ khóa bao gồm/loại trừ và bộ từ khóa theo nhóm: tuyển sinh, học phí, học bổng, đào tạo, hoạt động, sự kiện, phản ánh, khiếu nại, tranh cãi và nội dung tiêu cực.
- Cấu hình Topic Classification, Sentiment labels và ngưỡng phát hiện tăng bất thường.
- Cấu hình nhóm nguồn và nền tảng.
- Cấu hình quy tắc gán bài viết vào trường dựa trên tên chính thức, tên viết tắt, alias, đơn vị trực thuộc, ngữ cảnh và từ khóa loại trừ.
- Quản lý alias tên trường để giảm bỏ sót và tránh nhầm trường có tên gần giống.
- Kiểm tra kết quả lọc trên dữ liệu mẫu.
- Theo dõi độ bao phủ, false positive/false negative và số bài chưa xác định được trường.

### Phạm vi Facebook — phương án B (Fanpage + phát hiện bài viết công khai liên quan)
- **Nhánh Fanpage:** quản lý danh sách Fanpage chính thức, Fanpage đơn vị trực thuộc và Fanpage cộng đồng liên quan; thu thập bài viết/metadata/bình luận chỉ trong phạm vi Meta API và quyền được cấp cho ứng dụng.
- **Nhánh tìm kiếm nội dung công khai:** tiếp nhận từ khóa theo trường (tên chính thức, tên viết tắt, tên cũ, alias, tên đơn vị trực thuộc) kết hợp từ khóa tuyển sinh, hoạt động, sự kiện, phản ánh, tranh cãi và thông tin bất lợi; phát hiện URL/bài viết Facebook công khai thông qua API hoặc cơ chế tìm kiếm/chỉ mục công khai được phép và thực sự khả dụng; chỉ truy xuất phần nội dung/metadata mà nguồn cho phép.
- Kết quả từ nhánh tìm kiếm phải được xác định lại là nội dung Facebook và kiểm tra ngữ cảnh trước khi gán cho trường; không coi kết quả tìm kiếm hoặc snippet là bằng chứng đầy đủ.
- Nhóm Facebook, bài đăng cá nhân và bình luận chỉ được xử lý nếu có phương thức truy cập hợp lệ, khả dụng và phù hợp quyền; không suy diễn rằng Page Access bao gồm các loại nội dung này.
- Không khẳng định có thể tìm kiếm toàn bộ Facebook bằng Graph API; không thu thập nội dung riêng tư hoặc dùng phương thức né hạn chế, đăng nhập tự động bằng cookie cá nhân, vượt CAPTCHA hay vượt kiểm soát truy cập. Nếu không có quyền/cơ chế tìm kiếm phù hợp, ghi rõ `Unsupported`, `Restricted` hoặc `Partially Accessible`.
- Dữ liệu Facebook phải phân biệt với bài viết từ báo chí, website, YouTube, Threads hoặc nền tảng khác; mỗi bản ghi phải giữ URL/ID và thời điểm thu thập để người dùng mở nguồn gốc.
- Ưu tiên giải pháp miễn phí; không tự động chuyển sang Actor/dịch vụ trả phí. Không có dịch vụ miễn phí nào được mặc định bảo đảm thu thập toàn bộ Facebook.

<a id="ad-16"></a>
## 16. Reputation & Risk Management

### Chức năng
- Xem danh sách sự kiện rủi ro.
- Tạo/gộp/tách hồ sơ sự kiện.
- Gán trường và chủ đề liên quan.
- Xem bài viết bằng chứng.
- Xem Timeline.
- Xem tốc độ tăng thảo luận.
- Xác định nguồn chính thức và nguồn độc lập.
- Gán mức độ Low/Medium/High/Critical.
- Gán người phụ trách.
- Ghi nhận phản ánh và kết quả xác minh.
- Quản lý trạng thái `New`, `Investigating`, `Responding`, `Monitoring`, `Resolved`, `Closed`.
- Lưu phương án xử lý.
- Tạo báo cáo sự kiện.
- Theo dõi diễn biến sau phản hồi.

### Quy tắc
- AI chỉ đưa ra tín hiệu và đề xuất; người có thẩm quyền xác nhận mức độ.
- Không gắn nhãn vi phạm/sai phạm như một kết luận pháp lý nếu không có nguồn có thẩm quyền.
- Lưu lịch sử thay đổi mức độ rủi ro và lý do.

<a id="ad-17"></a>
## 17. Quản lý Follow và báo cáo tự động

### Chức năng
- Xem thống kê đối tượng đang được Follow.
- Quản lý danh sách Follow công khai hoặc theo tổ chức nếu có.
- Cấu hình Daily Digest/Weekly Digest.
- Cấu hình thời gian gửi.
- Cấu hình nhóm nội dung.
- Cấu hình mức ưu tiên.
- Quản lý mẫu báo cáo.
- Xem lịch sử tạo báo cáo.
- Thử tạo báo cáo với dữ liệu mẫu.
- Xử lý lỗi gửi báo cáo.

### Quy tắc
- Báo cáo chỉ tổng hợp nội dung mà người nhận có quyền xem.
- Báo cáo phải có link nguồn và thời gian dữ liệu được cập nhật.
- Không tạo báo cáo như thể hệ thống đã theo dõi toàn bộ nền tảng nếu độ bao phủ chỉ một phần.

<a id="ad-18"></a>
## 18. Second Brain Administration

### Chức năng
- Quản lý Knowledge Space theo tổ chức.
- Xem dung lượng sử dụng.
- Quản lý quyền chia sẻ.
- Quản lý trạng thái indexing.
- Re-index tài liệu khi cần.
- Xóa index theo yêu cầu hợp lệ.
- Theo dõi lỗi ingestion.
- Cấu hình retention.
- Kiểm tra quyền truy cập khi truy vấn.
- Quản lý embedding/model version.
- Theo dõi nguồn của các câu trả lời RAG.

### Quy tắc
- Không cho phép truy vấn vượt quyền Knowledge Space.
- Xóa tài liệu phải xử lý cả bản lưu và index liên quan theo chính sách.
- Câu trả lời AI phải có citation tới tài liệu được phép truy cập.

<a id="ad-19"></a>
## 19. AI Content Governance

### Chức năng
- Quản lý Tone of Voice theo tổ chức.
- Quản lý template nội dung.
- Quản lý prompt viết bài.
- Quản lý trạng thái bản nháp.
- Gán người duyệt.
- Duyệt/từ chối/yêu cầu chỉnh sửa.
- Kiểm tra nguồn và dữ kiện.
- Lưu lịch sử phiên bản.
- Gắn nhãn nội dung do AI hỗ trợ.
- Quản lý nội dung được phép xuất bản.

### Trạng thái bản nháp
- `Draft`.
- `Pending Review`.
- `Needs Revision`.
- `Approved`.
- `Rejected`.
- `Archived`.

Không tự động đăng nội dung lên mạng xã hội trong phạm vi hệ thống nếu chưa có yêu cầu tích hợp và quy trình phê duyệt riêng.

<a id="ad-20"></a>
## 20. Notification Management

### Chức năng
- Quản lý loại thông báo.
- Cấu hình template.
- Cấu hình kênh gửi: In-app (Web và Mobile), Push notification (Mobile), Email hoặc kênh được tích hợp.
- Quản lý đăng ký thiết bị nhận push; hủy đăng ký khi người dùng đăng xuất hoặc tắt thông báo. Người chưa cấp quyền push vẫn nhận In-app.
- Cấu hình điều kiện kích hoạt.
- Cấu hình tần suất và chống gửi trùng.
- Xem lịch sử gửi.
- Xem trạng thái gửi thành công/thất bại.
- Gửi lại thông báo lỗi theo chính sách.
- Cấu hình người nhận theo vai trò và phạm vi Follow.

<a id="ad-21"></a>
## 21. Report & Export Management

### Chức năng
- Quản lý mẫu báo cáo.
- Tạo báo cáo toàn hệ thống.
- Tạo báo cáo theo trường/ngành/nền tảng.
- Xuất PDF, Excel, CSV.
- Cấu hình quyền xuất dữ liệu.
- Giới hạn số lượng bản ghi và dung lượng export.
- Ghi log người xuất, thời gian và bộ lọc.
- Tự động hết hạn file export theo chính sách.

<a id="ad-22"></a>
## 22. System Configuration

### Chức năng
- Cấu hình tên hệ thống và thông tin tổ chức.
- Cấu hình timezone, lịch chạy, giới hạn upload và truy vấn.
- Cấu hình ngưỡng cảnh báo, retention và API endpoint/secret reference.
- Cấu hình AI provider/model; ưu tiên mô hình mã nguồn mở chạy nội bộ hoặc tài nguyên miễn phí trong giới hạn khả dụng.
- Cấu hình chính sách không sử dụng dịch vụ thu thập trả phí mặc định; nếu tương lai cho phép dùng dịch vụ trả phí thì phải có feature flag, phê duyệt và thông báo chi phí riêng.
- Cấu hình feature flags để bật/tắt phân hệ, chế độ bảo trì và trang thông báo hệ thống.
- Cấu hình giới hạn số trường được chọn trên giao diện University Staff (mặc định tối đa 30, có thể điều chỉnh).
- Cấu hình chính sách thu thập theo nền tảng, tốc độ, quota và số lần retry.

<a id="ad-23"></a>
## 23. Monitoring, Logs và Audit

### Chức năng
- Theo dõi API health.
- Theo dõi Database, Queue, Storage và AI service.
- Theo dõi thời gian phản hồi.
- Theo dõi lỗi Connector.
- Theo dõi tỷ lệ job thành công.
- Xem log theo thời gian, nguồn và loại tác vụ.
- Tìm kiếm theo Job ID, Source ID và User ID.
- Ghi Audit Log cho thao tác nhạy cảm.
- Cảnh báo khi dịch vụ ngừng hoạt động hoặc vượt ngưỡng.
- Xuất log theo quyền.

### Audit Log tối thiểu
- Người thực hiện.
- Thao tác.
- Đối tượng bị tác động.
- Thời điểm.
- Giá trị trước/sau nếu phù hợp.
- Lý do.
- Kết quả thao tác.

<a id="ad-24"></a>
## 24. Backup, Retention và Data Lifecycle

### Chức năng
- Sao lưu Database.
- Sao lưu metadata và file theo chính sách.
- Kiểm tra khả năng khôi phục.
- Cấu hình thời gian lưu Raw Data, Snapshot, log và file export.
- Xử lý yêu cầu xóa/hạn chế xử lý dữ liệu.
- Xóa hoặc ẩn dữ liệu theo chính sách và quyền.
- Lưu dấu vết thao tác xóa.
- Quản lý dữ liệu hết hạn.
- Theo dõi dung lượng và chi phí lưu trữ.

### Quy tắc
- Không giữ dữ liệu vô thời hạn nếu không có căn cứ hoặc nhu cầu hợp lệ.
- Phân biệt dữ liệu công khai, dữ liệu cá nhân và dữ liệu được cấp quyền.
- Việc xóa phải xét cả bản sao, cache, index và bản export theo quy trình áp dụng.

<a id="quy-trinh"></a>
## 25. Quy trình vận hành chính

### 25.1. Thêm nguồn và thu thập
1. Admin/Data Manager tạo Source hoặc tiếp nhận nguồn được phát hiện.
2. Chọn loại nguồn và phương thức truy cập.
3. Kiểm tra quyền truy cập, điều khoản, Connector và quota.
4. Gán trường/chủ đề liên quan; lưu alias và bằng chứng nhận diện trường.
5. Cấu hình lịch thu thập và chính sách incremental.
6. Chạy thử, đánh giá dữ liệu thực tế và xem Collection Log.
7. Chỉ bật lịch tự động khi quyền truy cập và chất lượng kết quả đạt yêu cầu.

### 25.2. Danh sách trường làm việc của University Staff
1. Hệ thống duy trì danh mục trường đại học toàn quốc độc lập với danh sách lựa chọn của từng nhân viên.
2. University Staff tìm và chọn tối đa 30 trường trong giao diện cá nhân.
3. Danh sách được lưu riêng theo tài khoản để phục vụ lọc, dashboard, báo cáo và yêu cầu quét.
4. Khi bỏ chọn/thay trường, chỉ cập nhật danh sách làm việc; dữ liệu lịch sử của trường cũ vẫn được giữ.
5. Lệnh quét do nhân viên gửi được tạo thành Collection Job, qua kiểm tra quyền, nguồn khả dụng, quota và lịch chạy.
6. Việc lựa chọn của một nhân viên không làm thay đổi danh sách hoặc quyền lựa chọn của nhân viên khác, không thu hẹp thu thập toàn hệ thống.

### 25.3. Xử lý dữ liệu tuyển sinh
1. Thu thập thông báo/đề án/tài liệu.
2. Lưu Raw Data và Evidence.
3. AI 1 lấy nội dung và chuẩn hóa; AI 2 trích xuất trường, ngành, mã ngành, năm, phương thức, tổ hợp, loại điểm và điểm.
4. Kiểm tra dữ liệu thiếu/mâu thuẫn.
5. Đưa bản ghi cần kiểm tra vào Review Queue.
6. Người duyệt xác nhận hoặc chỉnh sửa.
7. Data Manager công bố bản ghi đạt điều kiện (`Pending Review` → `Published`, mục 07).
8. Giữ lịch sử các phiên bản.

### 25.4. Theo dõi sự kiện truyền thông/rủi ro
1. Social Listening phát hiện bài viết/chủ đề có dấu hiệu liên quan.
2. AI nhận diện trường, phân loại chủ đề và gom nhóm nội dung liên quan.
3. Hệ thống tạo Risk Event ở trạng thái mới nếu đạt điều kiện cấu hình.
4. Reviewer kiểm tra nguồn, ngữ cảnh và bằng chứng.
5. Người phụ trách xác nhận mức độ và trạng thái xác minh.
6. Ghi nhận hướng xử lý và phản hồi.
7. Theo dõi diễn biến và đóng sự kiện khi đủ điều kiện.

### 25.5. Tạo báo cáo hằng ngày
1. Scheduler lấy danh sách Follow và cấu hình Digest.
2. Truy vấn dữ liệu mới trong khoảng thời gian.
3. AI phân loại, tóm tắt và nhóm nội dung.
4. Kiểm tra citation và quyền truy cập.
5. Tạo báo cáo.
6. Gửi thông báo cho người nhận.
7. Lưu lịch sử báo cáo.

### 25.6. Tạo nội dung Marketing
1. Người dùng chọn chủ đề và nguồn tham khảo.
2. AI Content Writer tạo bản nháp.
3. Hệ thống đối chiếu dữ kiện với nguồn.
4. Người viết chỉnh sửa.
5. Người có quyền duyệt.
6. Lưu bản cuối và lịch sử phiên bản.
7. Xuất nội dung; việc đăng lên nền tảng là quy trình riêng nếu được tích hợp.

### 25.7. Xử lý phản hồi người dùng
1. Người dùng gửi báo cáo từ bài viết hoặc bản ghi tuyển sinh.
2. Hệ thống đưa vào Hàng đợi phản hồi (mục 14) và gộp báo cáo trùng.
3. Người được phân công đối chiếu với nguồn.
4. Chấp nhận và sửa, hoặc từ chối kèm lý do.
5. Thông báo kết quả cho người báo.

### 25.8. Cấp vai trò University Staff
1. Public User gửi yêu cầu kèm thông tin công tác.
2. System Admin đối chiếu (mục 03).
3. Duyệt, yêu cầu bổ sung hoặc từ chối.
4. Khi duyệt, gán vai trò và phạm vi trường; ghi Audit Log và thông báo cho người yêu cầu.

<a id="phan-quyen"></a>
## 26. Phân quyền Admin

| Chức năng | Admin | Data Manager | AI Reviewer | Content Reviewer | University Staff |
|---|:---:|:---:|:---:|:---:|:---:|
| Quản lý tài khoản toàn hệ thống | Có | Không | Không | Không | Không |
| Quản lý Role/Permission | Có | Không | Không | Không | Không |
| Quản lý danh mục trường/ngành toàn quốc | Có | Có | Xem | Xem | Xem |
| Quản lý dữ liệu tuyển sinh | Có | Có | Duyệt kết quả AI | Không | Theo quyền được cấp |
| Quản lý nguồn/Connector toàn hệ thống | Có | Có | Không | Không | Không |
| Chạy Collection Jobs toàn hệ thống | Có | Có | Không | Không | Không; chỉ gửi yêu cầu quét theo trường được chọn nếu được cấp quyền |
| Kiểm duyệt Extraction | Có | Có | Có | Không | Không hoặc theo phân công |
| Công bố/thu hồi dữ liệu tuyển sinh | Có | Có | Không | Không | Không |
| Xử lý phản hồi người dùng | Có | Dữ liệu tuyển sinh | Gán trường, phân loại | Không | Chỉ gửi phản hồi |
| Xét duyệt yêu cầu University Staff | Có | Không | Không | Không | Không |
| Quản lý Risk Event | Có | Có | Theo phân công | Không | Theo quyền được cấp |
| Quản lý Second Brain | Có | Theo quyền | Không | Không | Không gian được cấp |
| Duyệt nội dung Marketing | Có | Không | Không | Có | Theo quyền Content Reviewer |
| Cấu hình AI/System | Có | Không | Không | Không | Không |
| Xem Audit Log | Có | Theo phạm vi | Không | Không | Không |

**Public User (Phụ huynh/Học sinh/Sinh viên)** chỉ được tra cứu và sử dụng các chức năng công khai; không có quyền quản trị nguồn, Connector hoặc Collection Job. Quyền của Guest và Public User xem chi tiết tại Đặc tả người dùng, mục 22.

<a id="ad-web-mobile"></a>
### 27. Hỗ trợ Web và Mobile
- Toàn bộ chức năng nghiệp vụ được cấp cho từng vai trò phải sử dụng được trên cả Web App và Mobile App (React Native/Expo), với cùng dữ liệu và quyền truy cập.
- Các màn hình cấu hình phức tạp có thể được tối ưu bố cục cho màn hình lớn, nhưng không được loại bỏ chức năng nghiệp vụ trên Mobile.
- Hỗ trợ đồng bộ trạng thái, bộ lọc, danh sách trường làm việc và thông báo giữa Web/Mobile.
- Không để việc chọn trường trên một thiết bị làm thay đổi dữ liệu lịch sử hoặc danh sách riêng của tài khoản khác.

Quyền thực tế phải được cấu hình theo nguyên tắc Least Privilege: mỗi vai trò chỉ có những quyền cần thiết để thực hiện công việc.


---

## Phụ lục A. Quy ước và tiêu chí nghiệm thu chức năng

### A.1. Quy ước thuật ngữ
- **Trường đại học:** trong hai tài liệu đặc tả, gồm đại học, trường đại học và học viện có tuyển sinh trình độ đại học.
- **Điểm trúng tuyển (điểm chuẩn)** và **Ngưỡng đầu vào:** định nghĩa tại mục 07.
- **Danh mục trường toàn quốc:** danh mục tất cả trường đại học thuộc phạm vi đề tài; độc lập với danh sách trường làm việc của từng nhân viên.
- **Danh sách trường làm việc:** tối đa 30 trường do mỗi University Staff tự chọn để lọc, xem và gửi yêu cầu quét.
- **Thu thập toàn hệ thống:** các nhiệm vụ do Admin/Data Manager lập lịch hoặc điều phối trên phạm vi toàn quốc, theo nguồn và quyền truy cập thực tế.
- **Yêu cầu quét cá nhân:** Collection Job được tạo khi University Staff chủ động yêu cầu đối với trường đã chọn; không bảo đảm chạy ngay nếu có quota/hàng đợi.
- **Nguồn công khai:** nội dung có thể truy cập hợp lệ theo điều khoản, quyền và cơ chế của nền tảng; không đồng nghĩa mọi nội dung nhìn thấy trên Internet đều được phép thu thập/lưu trữ.

### A.2. Tiêu chí nghiệm thu chức năng cốt lõi
- Có danh mục trường đại học toàn quốc và tra cứu được; dữ liệu tuyển sinh được gắn năm, trường, ngành, phương thức, thang điểm và nguồn.
- Có quy trình cập nhật dữ liệu tuyển sinh theo năm, lưu lịch sử và không ghi đè dữ liệu lịch sử.
- Có quản lý nguồn, quyền truy cập, Connector, Collection Job và log theo từng nguồn.
- Có thể thu thập thật từ ít nhất một nguồn website/RSS và thử nghiệm Facebook Connector với nguồn/quyền khả dụng; không dùng dữ liệu giả để báo cáo là đã thu thập thành công.
- Facebook có hai nhánh cấu hình: Fanpage đã xác định và phát hiện nội dung công khai liên quan; mỗi nhánh phải báo cáo rõ khả năng thực tế, quyền và giới hạn.
- Có quy trình chuẩn hóa/deduplicate và lưu provenance cho bản ghi.
- AI 1 thu thập, lấy nội dung và chuẩn hóa; AI 2 trích xuất dữ kiện, phân loại và phân tích; AI 3 tạo bản nháp/tóm tắt từ dữ liệu thật. Mỗi pipeline có log đầu vào/đầu ra và trạng thái xử lý.
- Chỉ bản ghi `Published` hiển thị cho người dùng; bản ghi `Unverified` không công bố mới được.
- Phản hồi người dùng vào đúng hàng đợi, xử lý được và người báo nhận được kết quả.
- Không tài khoản nào có vai trò University Staff khi chưa được duyệt.
- Guest tra cứu được dữ liệu công khai nhưng không dùng được chức năng cần đăng nhập.
- Mobile nhận được push notification khi người dùng đã cấp quyền.
- Có hàng đợi kiểm duyệt cho dữ liệu quan trọng, mâu thuẫn hoặc confidence thấp.
- Danh sách trường làm việc được lưu độc lập theo từng University Staff; kiểm thử giới hạn mặc định 30 trường, thay đổi danh sách không xóa dữ liệu và không ảnh hưởng người dùng khác.
- Web và Mobile hỗ trợ các luồng nghiệp vụ theo quyền; kiểm thử đồng bộ tài khoản, bộ lọc, danh sách trường và thông báo.
- Có phân quyền, audit log, sao lưu và quy trình xử lý yêu cầu dữ liệu.

### A.3. Chỉ số cần đo trong thử nghiệm
Các chỉ số dưới đây là số liệu phải đo, chưa phải cam kết chất lượng trước khi chạy thử: tỷ lệ nguồn truy cập thành công; tỷ lệ bài viết gán đúng trường; tỷ lệ trùng; precision/recall/F1 cho phân loại chủ đề và cảm xúc; tỷ lệ trích xuất đúng dữ liệu tuyển sinh; tỷ lệ cảnh báo sai; thời gian xử lý; tỷ lệ Collection Job hoàn tất/hoàn tất một phần/thất bại.
