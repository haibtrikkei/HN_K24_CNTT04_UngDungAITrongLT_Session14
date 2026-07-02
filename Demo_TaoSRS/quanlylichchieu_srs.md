# ĐẶC TẢ YÊU CẦU PHẦN MỀM (SOFTWARE REQUIREMENT SPECIFICATION - SRS)
## DỰ ÁN: HỆ THỐNG QUẢN LÝ LỊCH CHIẾU PHIM (MOVIE SHOWTIME MANAGEMENT SYSTEM)
### Chuẩn tài liệu: IEEE 830 / ISO 29148
### Phiên bản: 1.0.0
### Ngày ban hành: 02/07/2026
### Bộ phận phát triển: Đội ngũ Phát triển Backend API

---

## MỤC LỤC
1. [Giới thiệu](#1-giới-thiệu)
   - 1.1 Mục đích
   - 1.2 Phạm vi dự án
   - 1.3 Đối tượng sử dụng
   - 1.4 Thuật ngữ và định nghĩa
   - 1.5 Tài liệu tham khảo
2. [Tổng quan hệ thống](#2-tổng-quan-hệ-thống)
   - 2.1 Kiến trúc tổng quan
   - 2.2 Các phân hệ Core Backend API
3. [Danh sách Actor và phân quyền](#3-danh-sách-actor-và-phân-quyền)
4. [Yêu cầu chức năng (Functional Requirements)](#4-yêu-cầu-chức-năng-functional-requirements)
5. [Yêu cầu phi chức năng (Non-Functional Requirements)](#5-yêu-cầu-phi-chức-năng-non-functional-requirements)
6. [Quy tắc nghiệp vụ (Business Rules)](#6-quy-tắc-nghiệp-vụ-business-rules)
7. [Lược đồ quan hệ đối tượng (ORD - Object Relationship Diagram)](#7-lược-đồ-quan-hệ-đối-tượng-ord---object-relationship-diagram)
8. [Thiết kế Database chi tiết](#8-thiết-kế-database-chi-tiết)
9. [Biểu đồ Use Case tổng quan](#9-biểu-đồ-use-case-tổng-quan)
10. [Đặc tả chi tiết các Use Case](#10-đặc-tả-chi-tiết-các-use-case)
11. [Biểu đồ hoạt động (Activity Diagrams)](#11-biểu-đồ-hoạt-động-activity-diagrams)
12. [Biểu đồ tuần tự (Sequence Diagrams)](#12-biểu-đồ-tuần-tự-sequence-diagrams)
13. [Biểu đồ chuyển trạng thái (State Machine Diagrams)](#13-biểu-đồ-chuyển-trạng-thái-state-machine-diagrams)
14. [Biểu đồ lớp (Class Diagram)](#14-biểu-đồ-lớp-class-diagram)
15. [Tài liệu đặc tả API (API Specification)](#15-tài-liệu-đặc-tả-api-api-specification)
16. [Quy tắc Validation dữ liệu](#16-quy-tắc-validation-dữ-liệu)
17. [Bảng mã lỗi chi tiết (Error Codes)](#17-bảng-mã-lỗi-chi-tiết-error-codes)
18. [Ma trận phân quyền (Role-Permission Matrix)](#18-ma-trận-phân-quyền-role-permission-matrix)
19. [Chi tiết kiến trúc kỹ thuật API](#19-chi-tiết-kiến-trúc-kỹ-thuật-api)
20. [Phụ lục tổng hợp](#20-phụ-lục-tổng-hợp)

---

## 1. GIỚI THIỆU

### 1.1 Mục đích
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này định nghĩa toàn bộ các yêu cầu chức năng, phi chức năng, quy tắc nghiệp vụ, cấu trúc dữ liệu và đặc tả API cho **Hệ thống Quản lý Lịch Chiếu Phim (Movie Showtime Management System)**. Tài liệu tập trung thiết kế hoàn toàn vào phần **Backend RESTful API**, làm cơ sở kỹ thuật trực tiếp để các kỹ sư Backend phát triển, tối ưu hóa hệ thống mà không cần thêm bất kỳ tài liệu bổ sung nào khác.

### 1.2 Phạm vi dự án
Dự án chỉ giới hạn trong việc xây dựng hệ thống API dịch vụ phía Server:
*   **Hệ thống cung cấp dịch vụ:** RESTful Web Service hỗ trợ định dạng dữ liệu JSON.
*   **Đối tượng quản lý:** Phim, Thể loại, Chi nhánh, Rạp, Phòng chiếu, Ghế, Lịch chiếu, Suất chiếu, Vé, Đặt vé (Booking), Khuyến mãi (Vouchers/Promotions), Xác thực người dùng, và Nhật ký hệ thống (Audit Logs).
*   **Bên ngoài phạm vi:** Không xây dựng bất kỳ giao diện đồ họa (UI/UX) nào cho Client (Web, App di động hoặc hệ thống POS vật lý). Hệ thống API sẽ hỗ trợ kết nối từ các ứng dụng Client này.

### 1.3 Đối tượng sử dụng
*   **Đội ngũ phát triển Backend:** Lập trình các Controller, Service, Repository, Database.
*   **Đội ngũ Kiểm thử (QA/QC):** Lập kế hoạch kiểm thử tự động, tích hợp và kiểm thử hiệu năng API.
*   **Solution Architect / Tech Lead:** Theo dõi tính đúng đắn của giải pháp thiết kế và phát triển.

### 1.4 Thuật ngữ và định nghĩa
*   **Branch (Chi nhánh):** Một cụm rạp tại một vị trí địa lý cụ thể.
*   **Cinema (Rạp):** Tập hợp các phòng chiếu nằm trong cùng một chi nhánh.
*   **Room (Phòng chiếu):** Không gian vật lý chứa màn hình và các ghế ngồi để chiếu phim.
*   **SeatType (Loại ghế):** Phân hạng ghế ngồi (ví dụ: Standard, VIP, Sweetbox/Couple).
*   **Showtime (Suất chiếu/Lịch chiếu):** Một khoảng thời gian cụ thể được phân bổ để chiếu một bộ phim tại một phòng chiếu xác định.
*   **Booking (Đặt vé):** Giao dịch lưu giữ và mua các ghế ngồi cho một Showtime cụ thể.

### 1.5 Tài liệu tham khảo
*   Chuẩn thiết kế tài liệu IEEE 830-1998 cho tài liệu SRS.
*   Chuẩn ISO/IEC/IEEE 29148:2018.
*   Đặc tả RESTful API Design Guidelines (Microsoft & OpenAPI Initiative).

---

## 2. TỔNG QUAN HỆ THỐNG

### 2.1 Kiến trúc tổng quan
Hệ thống được phát triển theo mô hình phân lớp chuẩn doanh nghiệp (Multi-layered Architecture) bao gồm các lớp:
1.  **API Gateway / Middleware Layer:** Quản lý Rate Limiting, CORS, Authentication (JWT), Authorization, Input Validation và Sanitize dữ liệu chống các lỗi bảo mật (XSS, SQL Injection, NoSQL Injection).
2.  **Controller Layer (REST Controllers):** Tiếp nhận yêu cầu HTTP, kiểm tra cú pháp và điều hướng đến Service tương ứng.
3.  **Service Layer (Business Logic):** Xử lý nghiệp vụ chính của hệ thống như kiểm tra trùng lịch chiếu, tính toán giá vé động, quản lý voucher và tích hợp cổng thanh toán.
4.  **Repository Layer (Data Access):** Giao tiếp trực tiếp với Database thông qua ORM/Query Builder.
5.  **Database & Cache Layer:** Cơ sở dữ liệu PostgreSQL cho dữ liệu nhất quán và Redis Cache để tối ưu hóa truy vấn lịch chiếu và sơ đồ ghế trống.

#### Hình 2.1: Sơ đồ kiến trúc tổng quan hệ thống Backend API
![Kiến trúc Tổng quan](http://www.plantuml.com/plantuml/png/TLMnRjim4Dtv5GTFoH1ay9QXY9CqHGedSAsq7O8YE5DdYp156kJ9XblqtmkA5aKvwc9GxptntJlTmUBMCpfkQYtyLfaTEgoXGbCUd68c0slKdZAkjiRAojcQFb0xb5lSKC57JU18SiQLjCP6ywCr_88rmMJc5Eg942ZPEhXlFDkQ7A07sNW-mREoLYPWMDQT4dsbJaBqbH0dLvZC5a_m1PaEU8HhA4WsJl4HvdWaDu4_0W3WRObCC5UrOdA_mYLEHsBMS4M6bKHMri2pAajD1tG45rz_lbwsMcouYkedisiOVg1MPTHVGu56iVhTFhRgFMhnDwjl-RbuNJSQxgrXPxKcvrDPmJqZslSbE_tUMpxRlQ9HJHsOA2egUs1LZ-lyYOpIEsktocn6bQl8HU42ZpKP7XNk8ZV8UTTuPSXxACZjbQIpb2UqlSFlvOU4v_nOkdFDUB9prMYgSr6Ng1MzM5RhRYJEbIQGW-GFo0WpAKFuYoNjh5TidI9_cLhmtPE3GCNXevrzRpovl053TYp-K34UVgWPZJwKP9-oHCOLUeB9mdhUE2g-pU7X14x26-Kg4osfL1xkKLRAR5hQ1KIyFIfDKB1reJiNnVHwRYNgk4j-AaJOTBYw-XIM4CkwEuQzxix2wVROJaduQP_2QeazHghVam4I6pU0KgS6QDUR0TXrGwJRMouDR6-Hy6WuC4fSSiuT4zjLa3idCbNIUSVMfCb9rZqUAybzUovLaXdtxEfKIMRSauDASilm-M_Q0I2OMxjjTcFc_r4DcZ656oXmJ_2gv9OO5W-FGgIihQPSHQ0le4C6VXsONzzXUR9o9SGjcJBy0_u3)
*Chú thích Hình 2.1: Mô hình dòng dữ liệu đi qua các tầng Middleware, Controller, Service và Repository của hệ thống Backend.*

### 2.2 Các phân hệ Core Backend API
*   **Authentication & Session Management:** Xác thực qua JWT (Access Token ngắn hạn và Refresh Token lưu trữ bảo mật trong database).
*   **Database Service:** Đảm bảo tính toàn vẹn dữ liệu, các transaction thanh toán đặt vé thực hiện dưới mức độ cách ly nghiêm ngặt (Serializable/Repeatable Read) để chống bán trùng ghế (Double Booking).
*   **Notification Engine:** Gửi email xác nhận đặt vé, OTP thông qua queue (RabbitMQ/Kafka) để tránh block luồng xử lý chính.
*   **Caching Manager:** Quản lý cache Redis cho danh sách phim đang chiếu và lịch chiếu trong ngày, giảm tải truy vấn cho Database.
*   **Audit Logger:** Ghi vết tự động mọi thao tác sửa đổi dữ liệu nhạy cảm (thay đổi giá vé, sửa lịch chiếu, cập nhật quyền người dùng).

---

## 3. DANH SÁCH ACTOR VÀ PHÂN QUYỀN

| Mã Actor | Tên Actor | Mô tả quyền hạn trong hệ thống |
|:---|:---|:---|
| **SA** | Super Admin | Quản trị viên tối cao của toàn bộ hệ thống API. Có toàn quyền (CRUD) trên User, Role, Permission, chi nhánh, rạp và cấu hình hệ thống toàn cục. |
| **CA** | Cinema Admin | Quản lý rạp và chi nhánh cụ thể được phân công. Có quyền quản lý phòng chiếu (Room), loại ghế, sơ đồ ghế mặc định của phòng đó. |
| **MM** | Movie Manager | Quản lý kho nội dung phim. Thực hiện CRUD phim, thể loại, thông tin đạo diễn, diễn viên, poster và các metadata của phim. |
| **SM** | Schedule Manager | Quản lý lịch chiếu phim. Thiết lập, sửa đổi các Showtime và kiểm tra các điều kiện xung đột lịch chiếu. |
| **CS** | Cashier | Nhân viên rạp phim. Sử dụng các API để thực hiện check-in mã vé điện tử cho khách hàng trực tiếp, bán vé hộ khách qua hệ thống POS. |
| **CU** | Customer | Khách hàng đã đăng ký tài khoản. Có quyền xem phim, lịch chiếu, đặt vé (Booking), thanh toán trực tuyến, xem lịch sử đặt vé, áp dụng voucher. |
| **GU** | Guest | Khách vãng lai chưa đăng nhập. Chỉ có quyền đọc thông tin: xem danh sách phim, tìm rạp, tra cứu lịch chiếu và kiểm tra trạng thái ghế trống. |
| **SYS** | System | Actor hệ thống tự động. Thực thi các tác vụ nền (Cron Jobs) như tự động giải phóng ghế sau 10 phút giữ chỗ không thanh toán, gửi thông báo nhắc lịch chiếu. |

---

## 4. FUNCTIONAL REQUIREMENTS

Hệ thống được chia thành các Module chức năng cốt lõi sau:

### 4.1 Module Authentication & Authorization
*   **UC-AUTH-01 (Đăng nhập):** Nhận email/password, kiểm tra mã hóa bcrypt, trả về cặp JWT Access Token (hạn 15 phút) và Refresh Token (hạn 7 ngày).
*   **UC-AUTH-02 (Đăng xuất):** Hủy Refresh Token hiện tại trong Database.
*   **UC-AUTH-03 (Làm mới Token):** Nhận Refresh Token hợp lệ và cấp lại cặp token mới (áp dụng cơ chế Refresh Token Rotation).
*   **UC-AUTH-04 (Quên mật khẩu):** Gửi email chứa token reset mật khẩu dùng 1 lần (hạn 10 phút).
*   **UC-AUTH-05 (Đổi mật khẩu):** Đổi mật khẩu dựa trên password cũ và token xác thực.
*   **UC-AUTH-06 (Kích hoạt Email):** Gửi mã kích hoạt tài khoản khi đăng ký mới.

### 4.2 Module Quản lý người dùng & Vai trò
*   **UC-USER-01 (CRUD User):** Quản lý hồ sơ người dùng.
*   **UC-USER-02 (Khóa/Mở khóa tài khoản):** Vô hiệu hóa tài khoản vi phạm hoặc nghi ngờ gian lận.
*   **UC-USER-03 (Phân quyền người dùng):** Gán vai trò (Role) cho User.
*   **UC-ROLE-01 (CRUD Role & Permission):** Quản lý phân quyền chi tiết (Fine-grained Access Control).

### 4.3 Module Quản lý rạp & phòng chiếu
*   **UC-CINE-01 (CRUD Branch & Cinema):** Quản lý chuỗi rạp chiếu.
*   **UC-ROOM-01 (CRUD Room):** Thiết lập thông tin phòng chiếu và loại hình (2D, 3D, IMAX).
*   **UC-ROOM-02 (Quản lý trạng thái phòng):** Đóng/Mở phòng chiếu phục vụ bảo trì thiết bị.

### 4.4 Module Quản lý ghế
*   **UC-SEAT-01 (CRUD Seat):** Định nghĩa sơ đồ ghế ngồi vật lý của phòng chiếu theo dòng/cột.
*   **UC-SEAT-02 (Thiết lập loại ghế & Giá ghế):** Cấu hình giá phụ thu cho từng loại ghế (Standard, VIP, Double).

### 4.5 Module Quản lý phim
*   **UC-MOVE-01 (CRUD Movie):** Thêm, sửa, xóa phim kèm theo phân loại độ tuổi (T13, T16, T18, P), thời lượng và ngày khởi chiếu.
*   **UC-MOVE-02 (Upload Media):** Lưu trữ hình ảnh poster phim, video trailer lên Cloud Storage thông qua API.

### 4.6 Module Quản lý lịch chiếu (Showtime)
*   **UC-SHOW-01 (CRUD Showtime):** Tạo suất chiếu mới bằng cách liên kết Movie, Room và thời gian bắt đầu.
*   **UC-SHOW-02 (Kiểm tra xung đột lịch chiếu):** Tự động phát hiện và ngăn chặn việc xếp lịch chồng chéo trong cùng một phòng chiếu.

### 4.7 Module Đặt vé & Thanh toán
*   **UC-BOOK-01 (Giữ ghế tạm thời):** Tạm khóa ghế trong 10 phút để người dùng thanh toán.
*   **UC-BOOK-02 (Thanh toán hóa đơn):** Tích hợp với VnPay, Momo qua IPN API để cập nhật trạng thái thanh toán.
*   **UC-BOOK-03 (Hủy vé & Hoàn tiền):** Hủy đặt vé trực tuyến trước giờ chiếu 60 phút theo chính sách rạp.
*   **UC-BOOK-04 (Check-in soát vé):** Quét mã QR Ticket để chuyển trạng thái vé thành "USED".

### 4.8 Module Khuyến mãi (Voucher)
*   **UC-PROM-01 (CRUD Voucher):** Quản lý mã giảm giá theo số tiền cố định hoặc phần trăm.
*   **UC-PROM-02 (Áp dụng Voucher):** Tính toán giảm trừ hóa đơn đặt vé tự động.

### 4.9 Module Báo cáo & Nhật ký hệ thống
*   **UC-REP-01 (Báo cáo doanh thu):** Xuất báo cáo theo chi nhánh, phim, khung giờ.
*   **UC-REP-02 (Nhật ký Audit Log):** Lưu trữ hành vi thay đổi dữ liệu của Admin.

---

## 5. NON-FUNCTIONAL REQUIREMENTS

### 5.1 Hiệu năng và Độ tin cậy (Performance & Reliability)
*   **NFR-PERF-01:** Thời gian phản hồi trung bình (Response Time) của các API xem phim và lịch chiếu nhỏ hơn 150ms với 1000 người dùng đồng thời (CCU).
*   **NFR-PERF-02:** API đặt vé phải chịu được tải đỉnh tối thiểu 300 giao dịch/giây (Transactions Per Second - TPS) trong các đợt mở bán phim bom tấn.
*   **NFR-AVAIL-01:** Mức độ sẵn sàng của hệ thống đạt tỷ lệ Uptime tối thiểu 99.9%.

### 5.2 Khả năng bảo trì và mở rộng (Maintainability & Scalability)
*   **NFR-SCAL-01:** Stateless API hoàn toàn, sẵn sàng chạy trong môi trường Containerization (Docker, Kubernetes) để scale ngang.
*   **NFR-MAINT-01:** Tỷ lệ phủ của unit test tối thiểu phải đạt 80% mã nguồn cốt lõi.

### 5.3 Bảo mật và Tuân thủ (Security & Compliance)
*   **NFR-SEC-01:** Tất cả API đầu ra bắt buộc chạy dưới giao thức mã hóa HTTPS với chuẩn mã hóa TLS 1.3.
*   **NFR-SEC-02:** Sử dụng chuẩn mã hóa Argon2 hoặc bcrypt (với Work Factor >= 10) để lưu trữ mật khẩu.
*   **NFR-SEC-03:** Áp dụng Rate Limiting tối đa 60 requests/phút đối với mỗi địa chỉ IP người dùng để chống tấn công từ chối dịch vụ (DDoS) và brute-force.
*   **NFR-SEC-04:** Chống các lỗi bảo mật theo khuyến nghị của OWASP Top 10 thông qua cơ chế Input Sanitization và ORM Parameterization.

---

## 6. QUY TẮC NGHIỆP VỤ (BUSINESS RULES)

*   **BR-01:** Một phòng chiếu (Room) tại một thời điểm chỉ được phép tổ chức duy nhất một suất chiếu (Showtime).
*   **BR-02:** Khoảng thời gian trống tối thiểu giữa hai suất chiếu liên tiếp trong cùng một phòng chiếu là **15 phút** (phục vụ dọn dẹp phòng chiếu).
*   **BR-03:** Lịch chiếu chỉ được phép tạo cho các bộ phim có trạng thái hoạt động là "NOW_SHOWING" hoặc "COMING_SOON", và thời gian chiếu phải lớn hơn hoặc bằng ngày phát hành (releaseDate) của phim.
*   **BR-04:** Hệ thống chỉ cho phép tạm giữ ghế (Hold Seat) tối đa trong vòng **10 phút**. Quá thời gian này mà không ghi nhận thanh toán thành công, hệ thống tự động giải phóng ghế trở lại trạng thái trống (AVAILABLE).
*   **BR-05:** Khách hàng chỉ được phép hủy đặt vé trực tuyến và nhận hoàn tiền khi thời gian yêu cầu cách giờ chiếu phim tối thiểu **60 phút**.
*   **BR-06:** Không được phép xóa hoặc thay đổi thông tin một suất chiếu (Showtime) nếu suất chiếu đó đã phát sinh tối thiểu một vé được đặt thành công (Paid Ticket).
*   **BR-07:** Mỗi giao dịch đặt vé trực tuyến tối đa chỉ được đặt **8 ghế** cùng một lúc để hạn chế tình trạng gom vé đầu cơ.
*   **BR-08:** Giá vé cuối cùng của một ghế trong suất chiếu được tính bằng công thức:
    $$\text{Giá vé thực tế} = (\text{Giá gốc Showtime} + \text{Phụ thu loại ghế}) \times \text{Hệ số khung giờ/ngày chiếu} - \text{Giá trị giảm giá của Voucher}$$
    *Trong đó: Hệ số ngày chiếu cuối tuần (T6, T7, CN) là 1.2; khung giờ vàng (18:00 - 22:00) là 1.1.*

---

## 7. LƯỢC ĐỒ QUAN HỆ ĐỐI TƯỢNG (ORD - OBJECT RELATIONSHIP DIAGRAM)

Mô hình dữ liệu của hệ thống được cấu trúc dựa trên các thực thể đảm bảo chuẩn hóa dữ liệu tối thiểu dạng 3NF.

#### Hình 7.1: Lược đồ quan hệ đối tượng (ORD)
![Object Relationship Diagram](http://www.plantuml.com/plantuml/png/fLTBRzim3BxxLmWvRHbIjCLw2NPOkc8FhEsAFhR3i0CZ4OaGMJ8akMtGzhyFacLBZX_jkbCYVXJvaP98EljeB6XRvY8p6ouBq90JAi0Oyf0HGiWnqCrAgrAoJqeeJNwjkKMFBBHMTvNmM03TLEfACzIfz2dBK5fkj-J6e0vMtv7IeFvsGkRavkRR2VbzyVsF1sOp_pFrk8GSoPpSWgPhq6-Ezjy647FW8a4EzXke06Fkb6PVmQmJZSEZeqgZM2kP6Zq8yYcX6i4YMrWo9vRdQ2paHS2uML3BRzt6fL82GIPnNIg1JLnQ2HoBo-7d_N4nD5Jpmd8b7GMyjucJ2zGvDyPXjQkY4OqvZ5exRfkaZVezrY3fkl6vzCinVpk7bXmDCARHcDf7oBfpqir5tp55Kf-un1mQKjGlnqXrQ7yE6iDynnbSAfKdPwxoCUyTVeFUunMdK4383PTrifoZwssHxZXiTXWBjZGxK6HyXM0RnWR1Zj_ILaIHhrPtfx34zF4TDWGGx7cPBr6tI3kn8xrZhytCHvMoszdHOMYtnT0xcX9JUiaApqfXUI6ufyIGyXn4ulbCtVBeDdUhKP_S2kmhAbF2IWtX0IN7XGB1u0bOjuj1A9nJ0Yky1ClbgdNnAbjcArLXUEkP5CfOr3UNfttEhGOk1j5dxyKNb3hcOELMOpdm2Zs9ZmPFk4PgLIprB0Z-jMf4aukMFVW_OrThTUVgUxnkGJ1cSlTkf2zYuAdundhj77Nx2KesW2p1u8Nc59CB-w9pF5PgusvKKwchzNCzjfzwDoCH38R3hTxbRvK5iSXLAUtB8d3GhIhfkiCbndRDwGPZzR9-ELhlEy4dmRLhNmIArwJz0hOvoiYjgDQl9HUsdw5TAzPRswm6QO2wOdEk1XfjV_g3xO63UoREdzKHDN5sZwpRzXJhBy-C6-eO_WHHTXDUeuED3kyBhhVTgffp-SDDdxjcapfICcvFLNmaGeqyaC7dKMM_F_SzmrGO8Oj5C__K-zu_Ctm-PPaVcYToGfvciyT7CZcO-7apyqDda3_uFyc4EFSwKP25ASxjdivcNhsQeR8mIgM8csqoF-2aKjUbCpz4jDdKtJkhcccBKjLRvbMVzOi-hQPX1CLwtQUxI1Nz8ZBzK3CDrQlUtmTLQKsGK3wpfZlqWNMDJVDIrQQGcMHFaATRFBI_jtSmgSj6XAiWLOs7vzRbML_XBFk8ahdljhy=)
*Chú thích Hình 7.1: Sơ đồ chi tiết thực thể và các mối quan hệ logic, khóa ngoại, số lượng liên kết (cardinality) trong hệ thống.*

---

## 8. THIẾT KẾ DATABASE CHI TIẾT

Dưới đây là thiết kế chi tiết cho các bảng dữ liệu chính trong Database PostgreSQL.

### Bảng 8.1: Bảng tổng hợp các bảng trong Cơ sở dữ liệu
| Tên Bảng | Ý nghĩa nghiệp vụ | khóa chính | khóa ngoại |
|:---|:---|:---|:---|
| `users` | Lưu trữ thông tin tài khoản người dùng | `user_id` | `role_id` |
| `roles` | Phân quyền vai trò | `role_id` | Không |
| `permissions` | Danh sách quyền chi tiết | `permission_id`| Không |
| `branches` | Quản lý cụm rạp/chi nhánh | `branch_id` | Không |
| `cinemas` | Quản lý các rạp trong cụm | `cinema_id` | `branch_id` |
| `rooms` | Quòng chiếu phim | `room_id` | `cinema_id` |
| `seat_types` | Cấu hình loại ghế | `seat_type_id` | Không |
| `seats` | Vị trí ghế vật lý | `seat_id` | `room_id`, `seat_type_id` |
| `movies` | Thông tin chi tiết phim | `movie_id` | Không |
| `genres` | Thể loại phim | `genre_id` | Không |
| `showtimes` | Lịch chiếu phim chi tiết | `showtime_id` | `movie_id`, `room_id` |
| `bookings` | Hóa đơn đặt vé | `booking_id` | `user_id`, `showtime_id`, `voucher_id` |
| `tickets` | Chi tiết vé cho từng ghế đặt | `ticket_id` | `booking_id`, `seat_id` |
| `payments` | Lịch sử giao dịch thanh toán | `payment_id` | `booking_id` |
| `vouchers` | Quản lý mã giảm giá | `voucher_id` | Không |
| `audit_logs` | Lưu nhật ký hệ thống | `log_id` | `user_id` |

---

### Chi tiết các bảng nghiệp vụ chính:

#### 8.2 Bảng `users`
*   **Ý nghĩa:** Lưu trữ thông tin tài khoản của khách hàng, nhân viên, quản trị viên.
*   **Danh sách cột:**
    *   `user_id` (UUID, PK, NOT NULL, Default: `uuid_generate_v4()`)
    *   `username` (VARCHAR(50), NOT NULL, UNIQUE)
    *   `email` (VARCHAR(100), NOT NULL, UNIQUE)
    *   `password_hash` (VARCHAR(255), NOT NULL)
    *   `phone` (VARCHAR(15), NULL)
    *   `role_id` (UUID, FK referencing `roles(role_id)`, NOT NULL)
    *   `is_active` (BOOLEAN, NOT NULL, Default: `true`)
    *   `created_at` (TIMESTAMP, NOT NULL, Default: `CURRENT_TIMESTAMP`)
*   **Index:** UNIQUE Index trên `email`, B-Tree Index trên `role_id`.

#### 8.3 Bảng `showtimes`
*   **Ý nghĩa:** Xác định cụ thể phim nào được chiếu tại phòng nào vào giờ nào.
*   **Danh sách cột:**
    *   `showtime_id` (UUID, PK, NOT NULL, Default: `uuid_generate_v4()`)
    *   `movie_id` (UUID, FK referencing `movies(movie_id)`, NOT NULL)
    *   `room_id` (UUID, FK referencing `rooms(room_id)`, NOT NULL)
    *   `start_time` (TIMESTAMP, NOT NULL)
    *   `end_time` (TIMESTAMP, NOT NULL)
    *   `base_price` (NUMERIC(10,2), NOT NULL)
    *   `status` (VARCHAR(20), NOT NULL, Default: `'DRAFT'`)
*   **Constraints:**
    *   `CHECK (end_time > start_time)`
    *   `CHECK (base_price >= 0)`
*   **Index:** B-Tree Index trên (`room_id`, `start_time`, `end_time`) để tối ưu hóa truy vấn xung đột lịch chiếu.

#### 8.4 Bảng `bookings`
*   **Ý nghĩa:** Hóa đơn chính chứa thông tin đặt vé của khách hàng.
*   **Danh sách cột:**
    *   `booking_id` (UUID, PK, NOT NULL)
    *   `user_id` (UUID, FK referencing `users(user_id)`, NOT NULL)
    *   `showtime_id` (UUID, FK referencing `showtimes(showtime_id)`, NOT NULL)
    *   `booking_date` (TIMESTAMP, NOT NULL, Default: `CURRENT_TIMESTAMP`)
    *   `total_amount` (NUMERIC(12,2), NOT NULL)
    *   `status` (VARCHAR(20), NOT NULL, Default: `'PENDING'`)
    *   `voucher_id` (UUID, FK referencing `vouchers(voucher_id)`, NULL)
*   **Constraints:**
    *   `status` phải là một trong các giá trị: `PENDING`, `PAID`, `EXPIRED`, `CANCELLED`.
*   **Index:** B-Tree Index trên `user_id`, B-Tree Index trên `showtime_id`.

#### 8.5 Bảng `tickets`
*   **Ý nghĩa:** Chi tiết từng ghế ngồi được đặt trong một Booking.
*   **Danh sách cột:**
    *   `ticket_id` (UUID, PK, NOT NULL)
    *   `booking_id` (UUID, FK referencing `bookings(booking_id)` ON DELETE CASCADE, NOT NULL)
    *   `seat_id` (UUID, FK referencing `seats(seat_id)`, NOT NULL)
    *   `price` (NUMERIC(10,2), NOT NULL)
    *   `status` (VARCHAR(20), NOT NULL, Default: `'HELD'`)
*   **Constraints:**
    *   `status` thuộc: `HELD`, `ACTIVE`, `USED`, `CANCELLED`.
    *   Ràng buộc UNIQUE ghép nhóm (`booking_id`, `seat_id`) để không thể đặt trùng ghế trong cùng một booking.

---

## 9. BIỂU ĐỒ USE CASE TỔNG QUAN

Biểu đồ mô tả sự tương tác giữa các tác nhân (Actors) với các chức năng thông qua các API endpoints tương ứng.

#### Sơ đồ 9.1: Biểu đồ Use Case tổng quan toàn bộ hệ thống
![Use Case Overview](http://www.plantuml.com/plantuml/png/RPJFYjim4CRlUeeXXz0Umhv0ARlrqcvX5uBTxJLCvQaiR4b1Vn9CstSlSYJP3hvblcz-rcXc5FReF5eVrC06-kt16x1IT1vQQObxQJHplTHdjAZWZBn7GOqV1u9eCuRS6mlV0ZaFw40aeGhE6qKsQZnhw3gP97HTKdTlvY89tb2Z8BkBhbBPQtX7RHZMjYjs9JKfXATMIJrP70iPpcGNZaF6KldvoAOpLoyLmTFnEpIZywHsy8S100H771t1xjK8gU41NeqmmKzV2lmqH7MTM9EGpiSZEJT1brIRz7NsLsE5yV00LOTQ41pHkQknRQRErtO2rjHFILUOQdUmXsVoA0UNaOkawqb5SmFALurSG-YXyUZ3cdKfP-FWByRqy4FodZpiuSKCxVILmlyofbyJHnmXKbABSYSSrpaLQax3VHgVr8qxf3nuaSuRE-RyxXPkL5rrnFk3rAdoSa2Kq_ZMm6t9SeS_LFNxyyTCgQtU9c3kxZspwkazbhPt3xKnglHIdVYaRoBlZcoSOMq6MX31tI_ORUhJJiCUda8hVTpX1JCOuJQOcYwa0q5DPsFd2QkJlGdi7sC2Flqz780pddx4rym470wVvzTHml82H5OMgxhMIhiOptfy2IMOzcosS9o3j3Obpcl1Od4bAOsUAPMbF5UtK4eP76SnJSKjfAdjIs7gwLB8JMEFfDlu7_iV)
*Chú thích Sơ đồ 9.1: Mối quan hệ giữa 8 tác nhân hệ thống với các nhóm Use Case nghiệp vụ lõi.*

---

## 10. ĐẶC TẢ CHI TIẾT CÁC USE CASE

### Bảng 10.1: Đặc tả chi tiết Use Case Đặt vé xem phim (UC-BOOK-01)
| Trường dữ liệu | Nội dung đặc tả chi tiết |
|:---|:---|
| **ID** | **UC-BOOK-01** |
| **Use Case Name** | Đặt vé & Giữ ghế (Book Ticket & Hold Seats) |
| **Actor** | Customer, Cashier |
| **Description** | Cho phép khách hàng chọn suất chiếu và giữ các ghế trống mong muốn trong 10 phút để thực hiện thanh toán. |
| **Preconditions** | Người dùng đã được xác thực thành công (đăng nhập) và suất chiếu (`Showtime`) ở trạng thái `ACTIVE`. |
| **Trigger** | Khách hàng gửi yêu cầu API chọn danh sách ghế cho suất chiếu. |
| **Main Flow** | 1. Hệ thống tiếp nhận danh sách `seat_id` và `showtime_id`. <br>2. Kiểm tra trạng thái của các ghế yêu cầu trong Database bằng transaction cô lập. <br>3. Nếu tất cả ghế đều trống (`AVAILABLE`), chuyển trạng thái ghế tạm thời sang `HOLD`. <br>4. Lưu giữ lịch giữ ghế trên cache Redis với Time-To-Live (TTL) là 10 phút. <br>5. Tạo bản ghi mới trong bảng `bookings` với trạng thái `PENDING`. <br>6. Tạo bản ghi tương ứng trong bảng `tickets` với trạng thái `HELD`. <br>7. Trả về thông tin `booking_id`, thời gian hết hạn và tổng tiền hóa đơn dự kiến. |
| **Alternative Flow** | **Ghế đã bị giữ hoặc mua bởi người khác:** Hệ thống từ chối yêu cầu, gửi thông tin chi tiết các mã ghế bị xung đột và trả về HTTP Status Code `422 Unprocessable Entity` kèm thông báo lỗi. |
| **Exception Flow** | **Lỗi kết nối CSDL hoặc Cache:** Hệ thống rollback transaction, ghi log lỗi hệ thống và trả về mã lỗi `500 Internal Server Error`. |
| **Business Rules** | BR-04 (Giữ ghế tối đa 10 phút), BR-07 (Tối đa 8 ghế/giao dịch), BR-08 (Cách thức tính giá vé). |
| **Post Conditions** | Các ghế được chọn bị khóa tạm thời, không ai có thể đặt cho đến khi hết hạn hoặc hoàn thành thanh toán. |
| **Priority** | Rất cao (Critical) |
| **Frequency** | Khoảng 5,000 - 10,000 lần mỗi ngày. |

---

### Bảng 10.2: Đặc tả chi tiết Use Case Thanh toán đặt vé (UC-BOOK-02)
| Trường dữ liệu | Nội dung đặc tả chi tiết |
|:---|:---|
| **ID** | **UC-BOOK-02** |
| **Use Case Name** | Thanh toán đặt vé (Process Booking Payment) |
| **Actor** | Customer, Payment Gateway, System |
| **Description** | Thực hiện xử lý giao dịch thanh toán qua cổng điện tử để xác nhận hóa đơn đặt vé. |
| **Preconditions** | Tồn tại bản ghi đặt vé ở trạng thái `PENDING` và thời hạn giữ ghế chưa hết hạn. |
| **Trigger** | Hệ thống nhận được phản hồi IPN/Webhook từ cổng thanh toán của bên thứ ba. |
| **Main Flow** | 1. Hệ thống xác thực chữ ký số (Checksum) của Webhook gửi tới. <br>2. Lấy thông tin `booking_id` từ payload dữ liệu. <br>3. Kiểm tra trạng thái booking hiện tại trong hệ thống. <br>4. Cập nhật trạng thái trong bảng `bookings` thành `PAID`. <br>5. Cập nhật trạng thái các vé liên quan trong bảng `tickets` thành `ACTIVE`. <br>6. Xóa cờ lưu giữ ghế tạm thời trong cache Redis. <br>7. Gọi dịch vụ `Notification Engine` để tạo vé PDF kèm mã QR Code và gửi email cho khách hàng. <br>8. Trả về phản hồi xác nhận `200 OK` cho Gateway. |
| **Alternative Flow** | **Thanh toán thất bại từ Gateway:** Hệ thống cập nhật trạng thái Booking thành `FAILED`, giải phóng ghế ngay lập tức và thông báo lỗi. |
| **Exception Flow** | **Yêu cầu thanh toán gửi đến sau khi đã hết hạn giữ ghế (10 phút):** Hệ thống tự động kích hoạt tiến trình hoàn tiền (Refund) tự động cho người dùng thông qua API của cổng thanh toán, đồng thời ghi nhận log sự kiện lỗi. |
| **Business Rules** | BR-04, BR-08 |
| **Post Conditions** | Booking chuyển sang `PAID`, ghế chuyển từ trạng thái khóa tạm thời sang đã đặt cố định. |
| **Priority** | Rất cao (Critical) |
| **Frequency** | Bằng tần suất của UC-BOOK-01 khi thanh toán thành công. |

---

### Bảng 10.3: Đặc tả chi tiết Use Case Quản lý lịch chiếu (UC-SHOW-01)
| Trường dữ liệu | Nội dung đặc tả chi tiết |
|:---|:---|
| **ID** | **UC-SHOW-01** |
| **Use Case Name** | Tạo lịch chiếu phim (Create Showtime) |
| **Actor** | Schedule Manager |
| **Description** | Thêm mới một suất chiếu cho một bộ phim cụ thể tại một phòng chiếu trong một rạp nhất định. |
| **Preconditions** | Phim (`Movie`) và Phòng chiếu (`Room`) đã tồn tại và đang hoạt động trong hệ thống. |
| **Trigger** | Schedule Manager gửi yêu cầu POST thông tin lịch chiếu. |
| **Main Flow** | 1. Hệ thống tiếp nhận thông tin: `movie_id`, `room_id`, `start_time`, `base_price`. <br>2. Lấy thông tin thời lượng phim (`duration`) từ Database. <br>3. Tính toán thời gian kết thúc dự kiến: `end_time` = `start_time` + `duration` + 15 phút (thời gian dọn dẹp). <br>4. Thực hiện truy vấn kiểm tra trùng lặp thời gian trong phòng chiếu đó. <br>5. Nếu không trùng, lưu lịch chiếu mới với trạng thái ban đầu là `ACTIVE`. <br>6. Trả về thông tin chi tiết lịch chiếu vừa tạo và mã `201 Created`. |
| **Alternative Flow** | **Trùng lịch chiếu hoặc ngoài khung giờ hoạt động:** Hệ thống trả về mã lỗi `409 Conflict` kèm thông tin suất chiếu bị xung đột. |
| **Exception Flow** | **Nhập sai định dạng thời gian:** Trả về lỗi `400 Bad Request`. |
| **Business Rules** | BR-01, BR-02, BR-03, BR-06. |
| **Post Conditions** | Bản ghi suất chiếu mới được tạo thành công trong hệ thống. |
| **Priority** | Cao |
| **Frequency** | Khoảng 50 - 100 lần mỗi tuần. |

---

## 11. BIỂU ĐỒ HOẠT ĐỘNG (ACTIVITY DIAGRAMS)

Các luồng quy trình nghiệp vụ quan trọng được thiết kế chi tiết dưới đây.

### 11.1 Luồng hoạt động Xác thực Đăng nhập
Quy trình kiểm tra thông tin tài khoản, tăng số lần đăng nhập sai để khóa tài khoản khi bị tấn công brute-force.
![Activity Login](http://www.plantuml.com/plantuml/png/RPAzRjim58LtFSMP2XiTwXJDOgDDcgPe4QC_I1LaPYtQ92nHgaYvGBSYWsTF6Oe22JG4AH1qI2Tow22_o7sJWbG1sOWt_jppdNiF6HrgmqfJPMaK5j7mlI1xL-1CyrAnZ3zvdJ6POj5SuIFJ-cjU9gDe-9RS4aQGMwaPvfBSHGPJCXZH_54p6AcmNf6zgRmm7qLoYjunkTz89Rbb1K6kBf2IMnxqOGHNwBrgxliH00pVDJL4Sy-GaRqpc0kojm7acMubCH6IxDyAnqUZeF3qiI3tezXim0jCSoKn5pdPMe5DZ5pmXuR1D2PxdUFbPCArHfpFVSN9UTp78vpoQScrQ4z7dUIDa4Zp6TQhzOMQGONWDkxZacoD1RdlU3eOuCCOZt5o7hSStHLganTXmrFD_IH-XCtM0bwJMo4bUwEs3Q6Px5W-YazC8fNDBmNZSohmuZdsM-dkuOFBE4I-5PWXUvs5P_ufqTlRHo4QQ_gTsrOCdydMUVjcNGLNYPpkZ2GbTodnRB27CyKg8_9IVkF9hbG2uc4sks037B44f_nBnVN_BWAdPHnobVYV_Wy=)
*Hình 11.1: Quy trình hoạt động xử lý đăng nhập và cấp token.*

### 11.2 Luồng hoạt động Đặt giữ ghế
Quy trình khóa ghế tạm thời bằng cơ chế kiểm tra đồng thời (concurrency control) để chống bán trùng.
![Activity Booking](http://www.plantuml.com/plantuml/png/NP6_Ji9G5CRtFiKtjec34YSOv4y9D3J417M_bD9xGtjAsWl6qJ0uEJWv6Mnu08qwzGuEJNoF-oQcfII4xIJd-ttV-MEqKyaIkOf2eogCPezhzKoOyFXUYiW_mumHHrfa7iV4PzAnMqPpgDKJ9DVgXG8iX5QR239Xa8dECmeWUP49U4Nc8U0w_sqPOWvpK9RmYYygXHLhTkuwZjlfkdthoeBaFi7i5T-M0G3D4TTgAo1rdiMbFwNCaoAcrhxTuwi7hJPq4bib8cKKODXtRPWb7o4GMdrODUh-VQwg1Tu40i5etwrHy-8SIrxayg2-gGQOwdn72BX0DuuNWW9ejJt9lkwFRMSyE729pdTOQ_LuG1mRw-Az5F-KZ218NjvNnaLMhvNAU6duOUh375Mo-XX7Pg5MhmANZKRr4TmIMpCHicde7rlGJCoDja-pyhl_)
*Hình 11.2: Quy trình hoạt động khóa ghế tạm thời trên hệ thống.*

### 11.3 Luồng hoạt động Thanh toán
Quy trình đồng bộ dữ liệu giao dịch với bên thứ ba, chuyển trạng thái vé và phát hành QR Code.
![Activity Payment](http://www.plantuml.com/plantuml/png/ZPAnJzj05CPt_nNVw0WaO4s6OX8JB4ALeYZgQjc7xuHpZfmpLKRKWQ5JXug1eRKOgbQo6C9qDsGu_f7tdw2pYKItRazwtwVt-zvxtl5AnQMg5hdN5bx_8oVTI2XkdsK69LmPImvLs5h2dnTLmbcvZmkcU97s1bv_PXlN9_EZDP2vbLZ55J91-d61JDWQlYIzhP3OZNECoJG2Q_ktGaBwT_NF24NcGM0SA_ObNWyySGL_BE82APbl2NTWloH7ul0-zA0ua_27TjFp0A0_9Dqi8Lq8XPEYk1OEglDCWsWqU9FnQatcguGgITUTf1QOYUIQgPq-6CwYUVZcw9ZP8XOvRkmVl7mNPEvQt0R-T7IAFNowxEtKN7GG4cdHPkDLrrgfOkcnVCNWdxSxFZWZlLNWZWD7Xyl_278QH9DmT11-daQNuIxIsArROCdjHcR8EEaj5EdQNO3C4tnLalc9d7Gj4Co3Q1ASJC8TyAma_OWRChV8oToBzoTv3ovJSUKTCvcwbta5)
*Hình 11.3: Quy trình xử lý thanh toán qua webhook.*

### 11.4 Luồng hoạt động Quản lý lịch chiếu
Quy trình nghiệp vụ kiểm tra xung đột thời gian chiếu của các phòng chiếu.
![Activity Showtime](http://www.plantuml.com/plantuml/png/PLBBQXin5DthAyxIfbaufLtKNYInqnTfIt7c1yICB0bcfEcC9kssTD55wIAhKaeenej2mP3KXTBHeWk5_CVzawAnGmpUI1UTnxtd8dPOErwvfiXPLx3XAqNjiiHBUwR5y-CzJAqjudqQuKGNOWzZNelNbKx5Y0sJi3GAZqqM8MJahpXS5NuQE4N-GYE_kII_C1AbqWNkOVyXIXLQ5xcVJQn_6JbYmnDD_aC1Lt6yQup4zJdvhmuv-K-fGgeqjVyQE6hdUYF2zNbOZPYUeJS9grkcgy9V8v5J-wSywCCfOJgypm1WE0vp6wbVD1uC7c5YpIpNgKClkTLjz-kFEbNjRCb4NWlqJbJuRUJ6R6lcJLgfkK4QLZ3KNaN46WcfoL-W8FyTAVabZ-SFZehQUNcmxX13F2E_AEC07tVdxjgzkBbiSAhiMnTtNP3_fX5DNNGo4aw5kSRnzEX9idRjL4-LHcubZffCkwttfA9sWJFoxt5_i8z99RWJsHsX2nsBtU2xcnnWp3DCnPj6r5jDxZnCfcTiVHuAayKFzny=)
*Hình 11.4: Luồng xử lý kiểm tra điều kiện xếp lịch chiếu.*

### 11.5 Luồng hoạt động Thêm phim mới
Quy trình thêm siêu dữ liệu phim và đồng bộ hóa lưu trữ file ảnh/video.
![Activity Movie](http://www.plantuml.com/plantuml/png/PP6nIWD148RxUug_l428frWbe8aNK514Oh1VivFRXSrUt9rBRvNQDr1IM8c2LhdonFVODv7SdH2m6sQ-_v_vcMZeMJWk5YQgYwX_hSBsRGbMrPVDmDfYgVG2yLIpeIx6XHEiSzl5AAE9O6spNg_N6KJzEs6q54oGeNo7qQ5S5_X-2jlN0glgEKVyfyK9aYuS6HAUneAfST1pn1UXt2nXGha-xO0LMSHfzTc90A1_zVDH_3kijXuB5lV2qs0Fd6j3kCazapkOEg4DkGQ-vTo9x8zDwxXsbvgHYfaYI64LVFKoK_MA5ZnN6YRFC2gavhOtTM6xmIgKZpXA3f4w4aoo6NhEbn4PJuWlwvlR57kQuoJ1cP2Oq4D1lZLjT5RgUJGaAtUl-GK=)
*Hình 11.5: Luồng xử lý lưu trữ và phân phối nội dung phim.*

### 11.6 Luồng hoạt động Hủy vé và Hoàn tiền
Quy trình hủy vé có điều kiện thời gian tối thiểu trước 60 phút.
![Activity Cancel](http://www.plantuml.com/plantuml/png/TL8zQzjG5DtrAyueRwAK3ZPj8pkc2JOj55FeA2H5xsBvoP6kJ3k631swj4FfK0eM6Km3Xa8wwGqPNiZ_kFyao98Wb7QxNCx7FUSzvwZW8ETobJg7mHc-jzSbGgbt9PIOtKUCisn9EZaz7Zd36OcvN87p07TVISn5YIM9-QGxhBl8xt-B-H4Y8J4_4IgI-hR4Y-Tuvc6jRCs3aKDdSE--YDdz9V9o05QnXZknDmC708Od1zc4WWoHcC-X0kVsMYCKyqqdO1Le1SvifU6UP7QhmOsY7enQ_aJg_HfQIRtdFWbOsQrMcFYl9zFvV7hyBsnegn0B2fSn8wN6yhmCzF-ehqZgAse2tkW4YPBw5Xin5-1Swggrh0Z-E_zqxe_dqvucPa-8Lm6b-D0O7ipxCZVs5pPs2_KeLqzKX3HBu9SHSRTRv59VjQvFF0zlPks-u6pjn6aHmvqf-qSdNREFuAcOxuIddeTn4E5jV5x61VTmi19psPrKs8hRf-qARjLrH6VEKQoZvXyz00==)
*Hình 11.6: Luồng nghiệp vụ hủy vé và xử lý hoàn tiền tự động.*

---

## 12. BIỂU ĐỒ TUẦN TỰ (SEQUENCE DIAGRAMS)

Đặc tả thứ tự tương tác giữa Client, API Controller, Business Service, Repository và Database.

### 12.1 Biểu đồ tuần tự: Đăng nhập hệ thống
![Sequence Login](http://www.plantuml.com/plantuml/png/TLDDRzim3BthLn0vTLY3fCDEmJ2qZWki-seGkzsPaTb6i29b4kqX-_M3FcAxtNQm8P5yZtpFjBZsZ8wxWnROiJNTOKTEe6JhOAqL6HOxsva6tGbcDntlOMqDEwirkHcWXpKxBMIAvOgANAyanNJLop5RsvOCR9pjLPFXjMr5Wumxz0IpCfzYgYo4I2F0_6FiiuBDVLN30ezgqLyjiEFzGjjdPU223gZq9HpH-r_MDM-21DKZKneml4QMHzIg2RaxS-nOeEPqWZlJXvG0WAmUFipd6VL-kOG26zZIpuuy2z8-CoJ2XCgDgbwk80n8XfL4fhyd3EN3bC6d4AXw6U1biO9duWTFhZZT1cJ2lqALHRoN1SpFFGC4RWqhFiLSGw-hSujO_KXEFPrWauU2J-ZtgONcCVhTCdn3bYdr7tEkuC44mTQftvJCY0uDB2yPyXIrRODIGmwPudxuYo0X2NqXjhRj4AnjEqg-aPAyZ-1BsDAJ8x-Fjw5yOiAKPM9sXJsTiQ5c0evLm-vy3Vks9Tzf_XVz-JkEkn2GqQqLl5ikuVuBl8NFF-hKn2UVJ2F2C-69MtjDfWb_vXy=)
*Hình 12.1: Tuần tự tương tác xác thực người dùng.*

### 12.2 Biểu đồ tuần tự: Tiến trình đặt vé
![Sequence Booking](http://www.plantuml.com/plantuml/png/VPF1Rjim38RlUWeY9mTeaIROAK27DhQt1GZQe7OUW9QuMOWi1HBjnMy_o7RQ16XtCMpf8_d_92sU0gFdjZ42MtQsRIho0YKx3wdHP5bKhhKAVG-pZND7RVz0wYnxPmpv6M20bBqHSZpxW0hodPOq44KdXKB62WF1B9lUXgjiStNpHag7CIVAceGO9S3zzw786lQlHGaBFEb5jrnKOwK0IQZTNzODRTKT14BUgZ2F9dI7JAE--8XvYawkGNf2fabfqWRoG-H_iqGFHITZZcopXhGcUOHY2W4wwy01q2fuZX7q2KiOYGwrmKeRpJre6xGYA3tQ40iv2qcHx_AqX1-lRt3OPyzbFXTe-19jFA7g8Led1Sv3JKO908ZwuFwzKH4_sAcOeVmiwHJp3-ZOYyWExLt3jzKA3lRadQGG8W-vPSsz81FeLhYXZsgJkw6PS9bx4XYv3O_x_2NRlloSVu6NMXw9u-n6_5U-osxOOGEY4ORQ6GN6oIFyTluo6aZASlUuV6YkejxjJs8oOjJcSy-hX-MaHK5o4R_DxY0_dxJlIztGN91LGj7D3bnz3elrH5R5t-SV)
*Hình 12.2: Tuần tự tương tác khóa ghế tạm thời.*

### 12.3 Biểu đồ tuần tự: Xử lý webhook thanh toán
![Sequence Payment](http://www.plantuml.com/plantuml/png/ZLFFRzem5BxxhtZYK169Xcv73bE1q2vQrjA4TkU7_MWj71lPJYR--yc9eo2ux99OplU-NuxPe_DeVLChXeqtkgdtP1boRooibIJjsTuqMg0zmsIBvvgqXxNHtXgbo4u07QozLOptUoEe8jjAJXsYQlaju1az_SLp1uXh9j3Z7Xt198khxdEsOgnt0_S_Ehq5R5-h7Spn9EVjj_cfvtGmtHjpbFep5pE8cx_9VncHX52oHK-zt_08P5NB5t2oXfDpqTd_S8H4LSi3GxPQm2VvLJ-KaKUftCYH3BYOSG5IIx-pg5rWCtgAjMcqdu6nWcok3-P2PoWclk5-i7n1y5uMC8UtaWcwcUkqnyxwD2K9QOdxe1MB292ku0LyVtY0rrym7SwfaFgOC9QcQOJ0YUp1sDeDxK2Qfcoq61t-eVsNCKUOGxvzWQdpw1it0pyQVp5NZQBoWqUe6XxEvD0e1W1mKVRxIOI1M3XCjyiyI-0ETf8VAVm3o_Kk_zWartDhIs5k42Y96okkGIKf2Z_WJwC458OVBm5ThegqY5hX9XoahJ6aWKsDKZ5IRjHuGgdeHkCwmDCoBpRPZT_1IaNOfVfOviLoLMmIHbfS7dQexf6q2BVu7m==)
*Hình 12.3: Tuần tự tương tác đồng bộ giao dịch thanh toán.*

### 12.4 Biểu đồ tuần tự: Tạo lịch chiếu
![Sequence Showtime](http://www.plantuml.com/plantuml/png/bPBDJXin58NtVegZh19158Beef50m0GX5XIaYRg_iI-DLOyTUUwuxJFqYTekkkYJy2QLFPEGIXKIc_dpyNVEzHbrsGf5wHgdg9FWksRDKP6M475b6klLEdJUKFo6KRq9NyGsZ2fuYS4vZYDGYqgYKxh_Tg2gEIQhkKZgf9KXeJMrZD5oU2fBoskbYXEc5mMrmED3lSACjdQMvhDsuBKODo5PlZF7Y24q-Lwohsp3nyYynsWrJt9wcqYu3vOl6LqdlO2EJCAxY6y6vZ7gf3DkURt0BGlkCmAcYoGs-DrgCQl8wSxbVUnDXkBynG17-qqumlnTSmYkDgm_8oIEZhOO7wGQI1CyXJYaLkG43uFMiB0MDWf0Je7f_bHtKrV1FpchvUQhvcq9dRNzCKql-jONE3jvdtikIenNySyF_mdk-TTtlO7UsEUVlxk9OjSoFeIT-ujfFqPDYVUsPGpfslEhQdNtyMRoIi8b2rdttrYd9tDKfKIZs1jb-9zo3bvB-PViJVwt_m8=)
*Hình 12.4: Tuần tự tương tác kiểm tra điều kiện tạo lịch chiếu.*

### 12.5 Biểu đồ tuần tự: Hủy vé đã mua
![Sequence Cancel](http://www.plantuml.com/plantuml/png/TLF1Zjem4BtxAqOSAf0MGQkg1wH56qAqGarfjKbxD_OiM3WsjSUXgEg_LtR24hMxbsWoVczctlEOFNZYZaAZ6GzaJMXsw1WNP1taMg4XjhF1IEukC5fPUrHc3xarvApMw4R0FUJaD1DTxWQgqBLAO49KhRW1ll5BWuRWaHEU-IK1-fX9Jdp7FS9etKVfUBrYh9i6filKRm7heYpg0cRyf6Rj-zckQ-jdlvNy0-ES6u4Q-kmaAb8j9-o6ZPzOgMh50aI2zcEFWqUtaNTNvaOEk556rOh8NAyMi4UwiWRe7f1AvmSKHr3Fa4okLOCm1MFFiBo7JtDeb0c4dd5DK5iBGbkFG1RymPv9DSW085Q2wOliJjZMKgQrFQCiVWayaR8cOJjX4PpSMi37-HnMNC8J_WpeYQ7s66lqgcyDbjSxM833vs1axRZnKRerOxh5Mti7lB71q2IHNyovNc5Czd6Q91dnb4f25OH0xnD6uglKWR_VJpAUNXVg7THA794yZFDicnTbMQox6GQSBzmTeK9EFkvDzYFRbDcgBFw5FHuKQBk7B4X5Rxey7FS_Pp_Cv_3rCumxQIWd38ra0rLnMmQ_QV4UqCZurlu2)
*Hình 12.5: Tuần tự tương tác hoàn tiền hủy vé.*

---

## 13. BIỂU ĐỒ CHUYỂN TRẠNG THÁI (STATE MACHINE DIAGRAMS)

Kiểm soát chặt chẽ trạng thái vòng đời của các thực thể cốt lõi trong hệ thống.

### 13.1 Vòng đời của Vé (Ticket State)
![State Ticket](http://www.plantuml.com/plantuml/png/JP6nIiD07CRtFCKtfeL2NHmwI6joj84GYbPHIeUIbbneUutr8lW4hdOMmP2Xr4K7GRmC7Ixu7lScSY6nsUxkVx_l-nrdTE_vTCFZrT8ODoTejSum8AwD3lfKYGFoxU-dob8VGQYo3vZdw_KYP066nBCThzymYjiQwraZvvgWWn6TCWg-bWa3f_ADKVZoYmKrkEVODPBS39qBeZi7IXmug189Amk3mi8yQIEYKl0QPVKyYxXkmNc1jdmDCPC_B01LsUuH-LQ9Rmw-qRCN7_pePPIoEkVgieZ8dsMAkrZkELOoXK_d_g8LCd0baX0R9PAeJjNRR-Lx35-9NLmsFyYzNgKHbYfxWlclSDgE6aPHg3F6pObHlRtQ7tEha-wSpVJt_04=)
*Hình 13.1: Các trạng thái của vé từ lúc giữ chỗ đến khi soát vé.*

### 13.2 Vòng đời của Đặt vé (Booking State)
![State Booking](http://www.plantuml.com/plantuml/png/LP6nIiDG58RtFCK_Qg6WQmTfQ6C8ZJ6eWr8wnAJq1kfDYJTAHmTnw6AUG4kGek8c2FSE3ZSlSjv4affgjtCE__UV_t2CxhK8Kf5TJOrXQuHs-m2-vVKTpqO70qRgAOOWkKnGvYI_16xqgz4eQhNfzD51-QWBS4RoWqF4fEuu1Abts84OtmRpBSGwzvqJgw86J7_o2GGBE8D8z993f0cVO7yFCwQbsE8EJSUjCJiE4aIa5Y739Qd5UbN8IEMnKGUgv3tJwrdkchZGRnb2agiCZDHgNfrHLSKCKr8Fs669VcwIx_xpE3xoNUkizZZDIBu8X2mc-PsXp7M1A2Prpv46nc-u2XgsHaPpOzF_XTbCDjRDf3lcKVM87m==)
*Hình 13.2: Sự dịch chuyển trạng thái hóa đơn đặt vé.*

### 13.3 Vòng đời của Giao dịch Thanh toán (Payment State)
![State Payment](http://www.plantuml.com/plantuml/png/NP2zIWD158NxUOfJQY3Ofv18TZS6moAkMuKKcqdOEoJEY8vAIYiB6tq2imGHiRNQAISlSjz4HioVxUNxpZbSqRwrnOszkvg9GME8PlCOvt4QzT8kMZWZTcyAbklAe5I5mPZTioInHWAUvPrEd6L9taSBtS9E7eevHhuoiEGNcY3zjoxtbEIaru-ZW6ypOOdhTuiHrvN24IxPVK4IkrUrvrx4IPv6l_RgnIz1nYyqh6Btg279O4g-aeJGNU9WIWh4xcEEU_zvA7R6_WixtSqXTijhpDWzYR-jWHuqXc9Zh0_jYHw7x_q0)
*Hình 13.3: Trạng thái của một giao dịch thanh toán tài chính.*

### 13.4 Vòng đời của Phim (Movie State)
![State Movie](http://www.plantuml.com/plantuml/png/ut8eBaaiAYdDpU6ArefLqDMrKt3sz_NqSuyFzlVtKx1IE3BXI7DUkaBsuRqA9Hc7j-IbAvHavYaKP6JcSY4h16dqym-F3_Rm3_VqSmThVBXhVvv2NlhX1PKA1Hc75vOeP1nUa9UXK7PuWKBouSqAEGztToTdA2HdP3xSjR-K2rato3HNFvTuVpUma8ALWb_wmzshyz9XgXKqF1xksby2DKCJmocecZqUxbwEuWOkP7cG-cYjM2w7rBmKK3W000==)
*Hình 13.4: Trạng thái phân phối phát hành của phim.*

### 13.5 Vòng đời của Suất chiếu (Showtime State)
![State Showtime](http://www.plantuml.com/plantuml/png/ut8eBaaiAYdDpU6ArefLqDMrKt09SdGBKR1I27cuQs6-Gix3tTt96Geb6OUtS45aG6eSdKCymrmLh1GYIX_kMbgYaFHmr-8ycDhaZCo7k_QNSa4LWTJx-3jxkxf03SrLoCuul3bHuSZ4XxkR5OvCp7oukx5K8JdZuUxEl0o5z8o7k_PpGJMWsENxSFTygDQSXxiMPY9RuERfvndi0RRYo8J3Ys5kKAZ8pqldWak2L4PhnN8vfEQbWBmC00==)
*Hình 13.5: Trạng thái hiển thị của suất chiếu ngoài rạp.*

---

## 14. BIỂU ĐỒ LỚP (CLASS DIAGRAM)

Biểu đồ lớp UML thể hiện cấu trúc thiết kế hướng đối tượng (OOP) cho tầng Service và Domain Models của Backend.

#### Hình 14.1: Biểu đồ lớp UML của hệ thống
![Class Diagram](http://www.plantuml.com/plantuml/png/bLR1Jjmm4BtxAwmzbQ95S4LL1NGh5QbGn0BtYJDDB1mxiiTBjnN_Njbn4fD4xNBQzNlElF5avZdimX5OyerYxbdg5YmqN2XmxfB8oi8JNWkZj_8tybF68iCV7Lh-Xt7E-PfxX_Pwmy_vu-Fr9iCqDCZF-PQir5N2iG6ffc0BphqOMtu3Ly-uskXP5Eak1SbTm0jZ58AEn35NffBwmr5QMQoa8xG386hG5TubkGz7xBK_qBrHE1p86eNJ0mNiTk509JfXPKlIw94QmjwXRQHpWUo3jmCqbHYPzmjTMT2Y7aIAk9mABBqGA4kBparX8Mc_8FD5QcnWa15nUOZCv3LcTJTDLdVJ719CG0ifGQafU_XXtyusEmBoRa5wYq23j4EW-Ij_-Gu5pjerxBtrJO4s9V0cPCmX3nk0QMZQjulTvBmLDTWARxmYsIePDKhZ2uMZp8tPoL6Z2QkPW2GrRo5l8VLFLZTK20utG65_-Eaxey9x8Ach_rMqcwqAQOC4KhbyhhQrUI7PP1L9m3JXQ48FOMUNHFZRUuOkbua27DvPAN2iqRyo5A24Lq3ujGius89qFtPe5RHvvbV6F8V33oFLhQTv9pWhNvOW6G9rsHYlwS0KBG9XaXvj2xH0DQ93ZWzIFEFOn1INCrivf4AZOy6-GJt6RBlrB6W7to3Lffms25dG3aHejLipCvntbAErHg1pcQ7_zFgDRpyPB-hiBjfrwscwmfJpQP1EX5IUGFbPVNfooL7mLoljVZemntm7IfP0eQzU6OjNv4gl-7hzcQ_ELl6AOV6U6L2zocu8bZmyxFsuNaUsyrkMR3TdWd6ow9uvkaKW5eqjL-vjQTp_gT-Vff5rbh98TGV9cDI8R9Zj9R8VdpoxhbrJVjap2SyVYTJfoSdPgk_8aUvFrj6f0nYxG5s6hvY_)
*Chú thích Hình 14.1: Cấu trúc các lớp đối tượng, các thuộc tính, phương thức xử lý và mối liên kết logic.*

---

## 15. TÀI LIỆU ĐẶC TẢ API (API SPECIFICATION)

Dưới đây là đặc tả chi tiết một số API nghiệp vụ cốt lõi. Định dạng dữ liệu trao đổi mặc định là `application/json`.

### 15.1 API Đặt giữ ghế tạm thời (Hold Seats)
*   **Endpoint:** `/api/v1/bookings`
*   **Method:** `POST`
*   **Authentication:** Bắt buộc (Bearer Token)
*   **Authorization:** Khách hàng (`CU`), Nhân viên (`CS`)
*   **Mô tả:** Gửi danh sách ghế yêu cầu giữ chỗ cho suất chiếu tương ứng.

#### Dữ liệu đầu vào (Request Body JSON):
```json
{
  "showtime_id": "8f8a44b6-455b-4394-8094-1a98263155f8",
  "seats": [
    "e9c60e3e-473d-4c3e-b9bb-2771234a56b1",
    "e9c60e3e-473d-4c3e-b9bb-2771234a56b2"
  ]
}
```

#### Dữ liệu phản hồi thành công (Response JSON - 201 Created):
```json
{
  "success": true,
  "data": {
    "booking_id": "a50c82fb-c12e-4b44-9f20-b4bd5d19c351",
    "status": "PENDING",
    "total_amount": 180000.00,
    "created_at": "2026-07-02T08:00:00Z",
    "expires_at": "2026-07-02T08:10:00Z",
    "payment_url": "https://gateway.vn/pay?order=a50c82fb-c12e-4b44-9f20-b4bd5d19c351"
  }
}
```

#### Phản hồi lỗi (Response JSON - 422 Unprocessable Entity):
```json
{
  "success": false,
  "error_code": "SEATS_ALREADY_HELD",
  "message": "Một hoặc nhiều ghế bạn chọn đã có người giữ chỗ hoặc đã được bán trước đó.",
  "conflicted_seats": [
    "e9c60e3e-473d-4c3e-b9bb-2771234a56b1"
  ]
}
```

---

### 15.2 API Tạo lịch chiếu mới (Create Showtime)
*   **Endpoint:** `/api/v1/showtimes`
*   **Method:** `POST`
*   **Authentication:** Bắt buộc (Bearer Token)
*   **Authorization:** Quản lý lịch chiếu (`SM`), Super Admin (`SA`)
*   **Mô tả:** Thiết lập giờ chiếu cho một bộ phim tại phòng chiếu cụ thể.

#### Dữ liệu đầu vào (Request Body JSON):
```json
{
  "movie_id": "5f2c5d1e-257a-4ab7-b8fe-98e6d234a101",
  "room_id": "cc3a8b2d-114a-4e2b-bf2f-0d923bb19a02",
  "start_time": "2026-07-03T19:00:00Z",
  "base_price": 85000.00
}
```

#### Dữ liệu phản hồi thành công (Response JSON - 201 Created):
```json
{
  "success": true,
  "data": {
    "showtime_id": "de3a992b-884c-4a30-bf12-92bb3ac133f8",
    "movie_id": "5f2c5d1e-257a-4ab7-b8fe-98e6d234a101",
    "room_id": "cc3a8b2d-114a-4e2b-bf2f-0d923bb19a02",
    "start_time": "2026-07-03T19:00:00Z",
    "end_time": "2026-07-03T21:15:00Z",
    "base_price": 85000.00,
    "status": "ACTIVE"
  }
}
```

---

### 15.3 API Hủy đặt vé (Cancel Booking)
*   **Endpoint:** `/api/v1/bookings/{id}`
*   **Method:** `DELETE`
*   **Authentication:** Bắt buộc (Bearer Token)
*   **Authorization:** Khách hàng sở hữu vé (`CU`), Super Admin (`SA`)
*   **Mô tả:** Hủy đặt vé và bắt đầu quy trình hoàn tiền tự động qua cổng thanh toán.

#### Phản hồi thành công (Response JSON - 200 OK):
```json
{
  "success": true,
  "message": "Hủy đặt vé thành công. Yêu cầu hoàn tiền đã được gửi tới cổng thanh toán.",
  "refund_details": {
    "booking_id": "a50c82fb-c12e-4b44-9f20-b4bd5d19c351",
    "refund_amount": 180000.00,
    "status": "REFUND_PENDING"
  }
}
```

---

## 16. QUY TẮC VALIDATION DỮ LIỆU

Mọi yêu cầu đầu vào gửi lên hệ thống API bắt buộc phải đi qua Middleware xác thực định dạng dữ liệu (ví dụ: sử dụng Joi/Zod/Spring Validation).

| Thực thể | Tên Trường | Kiểu dữ liệu | Bắt buộc | Quy tắc Validation |
|:---|:---|:---|:---|:---|
| `User` | `email` | String | Có | Phải đúng định dạng RFC 5322 Email. Độ dài từ 5-100 ký tự. |
| `User` | `password` | String | Có | Tối thiểu 8 ký tự, bao gồm ít nhất: 1 chữ hoa, 1 chữ thường, 1 số và 1 ký tự đặc biệt. |
| `User` | `phone` | String | Không | Định dạng số điện thoại Việt Nam (ví dụ: `/^(03|05|07|08|09)\d{8}$/`). |
| `Movie` | `duration` | Integer | Có | Lớn hơn 0 và nhỏ hơn 600 (phút). |
| `Movie` | `age_rating` | String | Có | Chỉ chấp nhận giá trị thuộc Enum: `['P', 'T13', 'T16', 'T18', 'K']`. |
| `Showtime`| `start_time` | Timestamp | Có | Phải là thời gian trong tương lai, tối thiểu sau thời điểm hiện tại 2 giờ. |
| `Showtime`| `base_price` | Decimal | Có | Giá trị phải nằm trong khoảng từ `50000.00` đến `500000.00`. |
| `Booking` | `seats` | Array | Có | Mảng chứa tối thiểu 1 phần tử và tối đa 8 phần tử UUID. |
| `Voucher` | `discount` | Decimal | Có | Nếu loại giảm giá là phần trăm, giá trị phải từ 1 đến 100. |

---

## 17. BẢNG MÃ LỖI CHI TIẾT (ERROR CODES)

Hệ thống sử dụng các mã lỗi chuẩn hóa kèm theo HTTP status code để Client dễ dàng phân tích và xử lý.

| Mã lỗi (Error Code) | HTTP Status | Thông báo hiển thị (Message) | Nguyên nhân kích hoạt lỗi | Hướng xử lý cho Client |
|:---|:---|:---|:---|:---|
| **`AUTH_INVALID_CREDENTIALS`**| 401 | Tên đăng nhập hoặc mật khẩu không chính xác. | Nhập sai email hoặc password. | Yêu cầu người dùng kiểm tra lại thông tin đăng nhập. |
| **`AUTH_ACCOUNT_LOCKED`** | 403 | Tài khoản đã bị khóa do đăng nhập sai nhiều lần. | Sai mật khẩu liên tiếp 5 lần. | Hướng dẫn đợi 15 phút hoặc liên hệ hỗ trợ reset. |
| **`TOKEN_EXPIRED`** | 401 | Mã xác thực đã hết hạn. | Access Token JWT hết hiệu lực. | Sử dụng Refresh Token để gọi API làm mới Token. |
| **`SEATS_ALREADY_HELD`** | 422 | Ghế đã bị giữ chỗ tạm thời bởi người khác. | Ghế đang ở trạng thái `HOLD`. | Load lại sơ đồ ghế của suất chiếu và chọn ghế khác. |
| **`SHOWTIME_CONFLICT`** | 409 | Phòng chiếu đã có lịch chiếu khác trong thời gian này. | Suất chiếu mới bị đè lên lịch cũ. | Chọn phòng chiếu khác hoặc thay đổi thời gian bắt đầu. |
| **`BOOKING_EXPIRED`** | 400 | Hóa đơn đặt vé đã quá hạn thanh toán. | Quá 10 phút chưa thanh toán. | Yêu cầu người dùng thực hiện lại quy trình đặt vé mới. |
| **`CANCEL_TIME_EXPIRED`** | 400 | Không thể hủy vé do đã quá hạn thời gian quy định. | Thời gian hiện tại cách giờ chiếu < 60p. | Thông báo chính sách không hoàn tiền sát giờ chiếu. |
| **`INVALID_INPUT_DATA`** | 400 | Dữ liệu đầu vào không hợp lệ. | Vi phạm các quy tắc Validation. | Hiển thị chi tiết lỗi ở các trường để người dùng sửa. |

---

## 18. MA TRẬN PHÂN QUYỀN (ROLE-PERMISSION MATRIX)

Bảng ma trận quyền hạn kiểm soát truy cập đối với các API endpoints của hệ thống.

| Tên Quyền (Permission) / Vai trò | Super Admin (SA) | Cinema Admin (CA) | Movie Manager (MM) | Schedule Manager (SM) | Customer (CU) | Guest (GU) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **`USER_CREATE_EDIT`** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **`CINEMA_MANAGE`** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **`MOVIE_CRUD`** | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **`SHOWTIME_CRUD`** | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| **`BOOKING_CREATE`** | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| **`BOOKING_CANCEL`** | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| **`VIEW_REPORTS`** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **`VIEW_PUBLIC_INFO`** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 19. CHI TIẾT KIẾN TRÚC KỸ THUẬT API

### 19.1 Chuẩn giao tiếp RESTful API
*   **URI Format:** Sử dụng danh từ số nhiều và định dạng chữ thường, ngăn cách bằng dấu gạch ngang (ví dụ: `/api/v1/showtimes`).
*   **API Versioning:** Đặt tiền tố phiên bản trực tiếp trên đường dẫn URL (ví dụ: `/v1/`, `/v2/`) để đảm bảo không ảnh hưởng đến client khi nâng cấp.
*   **HTTP Methods:** Sử dụng đúng ngữ nghĩa:
    *   `GET` để đọc dữ liệu.
    *   `POST` để tạo mới thực thể.
    *   `PUT` để cập nhật đè toàn bộ thực thể.
    *   `PATCH` để cập nhật một vài trường dữ liệu.
    *   `DELETE` để xóa thực thể (hệ thống mặc định sử dụng cơ chế **Soft Delete** - xóa mềm thông qua trường `deleted_at`).

### 19.2 Phân trang, Tìm kiếm, Lọc và Sắp xếp
Tất cả các API lấy danh sách (ví dụ: lấy danh sách phim, danh sách lịch chiếu) bắt buộc phải tích hợp các tham số truy vấn chuẩn:
*   **Phân trang (Pagination):** Tham số `page` (trang hiện tại, mặc định = 1) và `limit` (số bản ghi trên mỗi trang, mặc định = 20, tối đa = 100). Dữ liệu trả về định dạng:
    ```json
    {
      "metadata": {
        "total_records": 150,
        "current_page": 1,
        "limit": 20,
        "total_pages": 8
      }
    }
    ```
*   **Lọc (Filtering):** Lọc theo các trường bằng query params (ví dụ: `/api/v1/movies?genre=action&status=now-showing`).
*   **Sắp xếp (Sorting):** Tham số `sort_by` xác định trường sắp xếp và `order` xác định chiều sắp xếp (ví dụ: `?sort_by=release_date&order=desc`).
*   **Tìm kiếm (Search):** Tham số `q` hỗ trợ tìm kiếm văn bản (ví dụ: `?q=avenger` tìm kiếm theo tiêu đề phim).

---

## 20. PHỤ LỤC TỔNG HỢP

### 20.1 Danh mục từ viết tắt
*   **API:** Application Programming Interface
*   **JWT:** JSON Web Token
*   **ORD:** Object Relationship Diagram
*   **MFA:** Multi-Factor Authentication
*   **TTL:** Time-To-Live
*   **IPN:** Instant Payment Notification

### 20.2 Danh sách hình ảnh minh họa trong tài liệu
*   [Hình 2.1: Sơ đồ kiến trúc tổng quan hệ thống Backend API](http://www.plantuml.com/plantuml/png/TLMnRjim4Dtv5GTFoH1ay9QXY9CqHGedSAsq7O8YE5DdYp156kJ9XblqtmkA5aKvwc9GxptntJlTmUBMCpfkQYtyLfaTEgoXGbCUd68c0slKdZAkjiRAojcQFb0xb5lSKC57JU18SiQLjCP6ywCr_88rmMJc5Eg942ZPEhXlFDkQ7A07sNW-mREoLYPWMDQT4dsbJaBqbH0dLvZC5a_m1PaEU8HhA4WsJl4HvdWaDu4_0W3WRObCC5UrOdA_mYLEHsBMS4M6bKHMri2pAajD1tG45rz_lbwsMcouYkedisiOVg1MPTHVGu56iVhTFhRgFMhnDwjl-RbuNJSQxgrXPxKcvrDPmJqZslSbE_tUMpxRlQ9HJHsOA2egUs1LZ-lyYOpIEsktocn6bQl8HU42ZpKP7XNk8ZV8UTTuPSXxACZjbQIpb2UqlSFlvOU4v_nOkdFDUB9prMYgSr6Ng1MzM5RhRYJEbIQGW-GFo0WpAKFuYoNjh5TidI9_cLhmtPE3GCNXevrzRpovl053TYp-K34UVgWPZJwKP9-oHCOLUeB9mdhUE2g-pU7X14x26-Kg4osfL1xkKLRAR5hQ1KIyFIfDKB1reJiNnVHwRYNgk4j-AaJOTBYw-XIM4CkwEuQzxix2wVROJaduQP_2QeazHghVam4I6pU0KgS6QDUR0TXrGwJRMouDR6-Hy6WuC4fSSiuT4zjLa3idCbNIUSVMfCb9rZqUAybzUovLaXdtxEfKIMRSauDASilm-M_Q0I2OMxjjTcFc_r4DcZ656oXmJ_2gv9OO5W-FGgIihQPSHQ0le4C6VXsONzzXUR9o9SGjcJBy0_u3)
*   [Hình 7.1: Lược đồ quan hệ đối tượng (ORD)](http://www.plantuml.com/plantuml/png/fLTBRzim3BxxLmWvRHbIjCLw2NPOkc8FhEsAFhR3i0CZ4OaGMJ8akMtGzhyFacLBZX_jkbCYVXJvaP98EljeB6XRvY8p6ouBq90JAi0Oyf0HGiWnqCrAgrAoJqeeJNwjkKMFBBHMTvNmM03TLEfACzIfz2dBK5fkj-J6e0vMtv7IeFvsGkRavkRR2VbzyVsF1sOp_pFrk8GSoPpSWgPhq6-Ezjy647FW8a4EzXke06Fkb6PVmQmJZSEZeqgZM2kP6Zq8yYcX6i4YMrWo9vRdQ2paHS2uML3BRzt6fL82GIPnNIg1JLnQ2HoBo-7d_N4nD5Jpmd8b7GMyjucJ2zGvDyPXjQkY4OqvZ5exRfkaZVezrY3fkl6vzCinVpk7bXmDCARHcDf7oBfpqir5tp55Kf-un1mQKjGlnqXrQ7yE6iDynnbSAfKdPwxoCUyTVeFUunMdK4383PTrifoZwssHxZXiTXWBjZGxK6HyXM0RnWR1Zj_ILaIHhrPtfx34zF4TDWGGx7cPBr6tI3kn8xrZhytCHvMoszdHOMYtnT0xcX9JUiaApqfXUI6ufyIGyXn4ulbCtVBeDdUhKP_S2kmhAbF2IWtX0IN7XGB1u0bOjuj1A9nJ0Yky1ClbgdNnAbjcArLXUEkP5CfOr3UNfttEhGOk1j5dxyKNb3hcOELMOpdm2Zs9ZmPFk4PgLIprB0Z-jMf4aukMFVW_OrThTUVgUxnkGJ1cSlTkf2zYuAdundhj77Nx2KesW2p1u8Nc59CB-w9pF5PgusvKKwchzNCzjfzwDoCH38R3hTxbRvK5iSXLAUtB8d3GhIhfkiCbndRDwGPZzR9-ELhlEy4dmRLhNmIArwJz0hOvoiYjgDQl9HUsdw5TAzPRswm6QO2wOdEk1XfjV_g3xO63UoREdzKHDN5sZwpRzXJhBy-C6-eO_WHHTXDUeuED3kyBhhVTgffp-SDDdxjcapfICcvFLNmaGeqyaC7dKMM_F_SzmrGO8Oj5C__K-zu_Ctm-PPaVcYToGfvciyT7CZcO-7apyqDda3_uFyc4EFSwKP25ASxjdivcNhsQeR8mIgM8csqoF-2aKjUbCpz4jDdKtJkhcccBKjLRvbMVzOi-hQPX1CLwtQUxI1Nz8ZBzK3CDrQlUtmTLQKsGK3wpfZlqWNMDJVDIrQQGcMHFaATRFBI_jtSmgSj6XAiWLOs7vzRbML_XBFk8ahdljhy=)
*   [Sơ đồ 9.1: Biểu đồ Use Case tổng quan toàn bộ hệ thống](http://www.plantuml.com/plantuml/png/RPJFYjim4CRlUeeXXz0Umhv0ARlrqcvX5uBTxJLCvQaiR4b1Vn9CstSlSYJP3hvblcz-rcXc5FReF5eVrC06-kt16x1IT1vQQObxQJHplTHdjAZWZBn7GOqV1u9eCuRS6mlV0ZaFw40aeGhE6qKsQZnhw3gP97HTKdTlvY89tb2Z8BkBhbBPQtX7RHZMjYjs9JKfXATMIJrP70iPpcGNZaF6KldvoAOpLoyLmTFnEpIZywHsy8S100H771t1xjK8gU41NeqmmKzV2lmqH7MTM9EGpiSZEJT1brIRz7NsLsE5yV00LOTQ41pHkQknRQRErtO2rjHFILUOQdUmXsVoA0UNaOkawqb5SmFALurSG-YXyUZ3cdKfP-FWByRqy4FodZpiuSKCxVILmlyofbyJHnmXKbABSYSSrpaLQax3VHgVr8qxf3nuaSuRE-RyxXPkL5rrnFk3rAdoSa2Kq_ZMm6t9SeS_LFNxyyTCgQtU9c3kxZspwkazbhPt3xKnglHIdVYaRoBlZcoSOMq6MX31tI_ORUhJJiCUda8hVTpX1JCOuJQOcYwa0q5DPsFd2QkJlGdi7sC2Flqz780pddx4rym470wVvzTHml82H5OMgxhMIhiOptfy2IMOzcosS9o3j3Obpcl1Od4bAOsUAPMbF5UtK4eP76SnJSKjfAdjIs7gwLB8JMEFfDlu7_iV)
*   [Hình 11.1: Quy trình hoạt động xử lý đăng nhập và cấp token](http://www.plantuml.com/plantuml/png/RPAzRjim58LtFSMP2XiTwXJDOgDDcgPe4QC_I1LaPYtQ92nHgaYvGBSYWsTF6Oe22JG4AH1qI2Tow22_o7sJWbG1sOWt_jppdNiF6HrgmqfJPMaK5j7mlI1xL-1CyrAnZ3zvdJ6POj5SuIFJ-cjU9gDe-9RS4aQGMwaPvfBSHGPJCXZH_54p6AcmNf6zgRmm7qLoYjunkTz89Rbb1K6kBf2IMnxqOGHNwBrgxliH00pVDJL4Sy-GaRqpc0kojm7acMubCH6IxDyAnqUZeF3qiI3tezXim0jCSoKn5pdPMe5DZ5pmXuR1D2PxdUFbPCArHfpFVSN9UTp78vpoQScrQ4z7dUIDa4Zp6TQhzOMQGONWDkxZacoD1RdlU3eOuCCOZt5o7hSStHLganTXmrFD_IH-XCtM0bwJMo4bUwEs3Q6Px5W-YazC8fNDBmNZSohmuZdsM-dkuOFBE4I-5PWXUvs5P_ufqTlRHo4QQ_gTsrOCdydMUVjcNGLNYPpkZ2GbTodnRB27CyKg8_9IVkF9hbG2uc4sks037B44f_nBnVN_BWAdPHnobVYV_Wy=)
*   [Hình 11.2: Quy trình hoạt động khóa ghế tạm thời trên hệ thống](http://www.plantuml.com/plantuml/png/NP6_Ji9G5CRtFiKtjec34YSOv4y9D3J417M_bD9xGtjAsWl6qJ0uEJWv6Mnu08qwzGuEJNoF-oQcfII4xIJd-ttV-MEqKyaIkOf2eogCPezhzKoOyFXUYiW_mumHHrfa7iV4PzAnMqPpgDKJ9DVgXG8iX5QR239Xa8dECmeWUP49U4Nc8U0w_sqPOWvpK9RmYYygXHLhTkuwZjlfkdthoeBaFi7i5T-M0G3D4TTgAo1rdiMbFwNCaoAcrhxTuwi7hJPq4bib8cKKODXtRPWb7o4GMdrODUh-VQwg1Tu40i5etwrHy-8SIrxayg2-gGQOwdn72BX0DuuNWW9ejJt9lkwFRMSyE729pdTOQ_LuG1mRw-Az5F-KZ218NjvNnaLMhvNAU6duOUh375Mo-XX7Pg5MhmANZKRr4TmIMpCHicde7rlGJCoDja-pyhl_)
*   [Hình 11.3: Quy trình xử lý thanh toán qua webhook](http://www.plantuml.com/plantuml/png/ZPAnJzj05CPt_nNVw0WaO4s6OX8JB4ALeYZgQjc7xuHpZfmpLKRKWQ5JXug1eRKOgbQo6C9qDsGu_f7tdw2pYKItRazwtwVt-zvxtl5AnQMg5hdN5bx_8oVTI2XkdsK69LmPImvLs5h2dnTLmbcvZmkcU97s1bv_PXlN9_EZDP2vbLZ55J91-d61JDWQlYIzhP3OZNECoJG2Q_ktGaBwT_NF24NcGM0SA_ObNWyySGL_BE82APbl2NTWloH7ul0-zA0ua_27TjFp0A0_9Dqi8Lq8XPEYk1OEglDCWsWqU9FnQatcguGgITUTf1QOYUIQgPq-6CwYUVZcw9ZP8XOvRkmVl7mNPEvQt0R-T7IAFNowxEtKN7GG4cdHPkDLrrgfOkcnVCNWdxSxFZWZlLNWZWD7Xyl_278QH9DmT11-daQNuIxIsArROCdjHcR8EEaj5EdQNO3C4tnLalc9d7Gj4Co3Q1ASJC8TyAma_OWRChV8oToBzoTv3ovJSUKTCvcwbta5)
*   [Hình 11.4: Luồng xử lý kiểm tra điều kiện xếp lịch chiếu](http://www.plantuml.com/plantuml/png/PLBBQXin5DthAyxIfbaufLtKNYInqnTfIt7c1yICB0bcfEcC9kssTD55wIAhKaeenej2mP3KXTBHeWk5_CVzawAnGmpUI1UTnxtd8dPOErwvfiXPLx3XAqNjiiHBUwR5y-CzJAqjudqQuKGNOWzZNelNbKx5Y0sJi3GAZqqM8MJahpXS5NuQE4N-GYE_kII_C1AbqWNkOVyXIXLQ5xcVJQn_6JbYmnDD_aC1Lt6yQup4zJdvhmuv-K-fGgeqjVyQE6hdUYF2zNbOZPYUeJS9grkcgy9V8v5J-wSywCCfOJgypm1WE0vp6wbVD1uC7c5YpIpNgKClkTLjz-kFEbNjRCb4NWlqJbJuRUJ6R6lcJLgfkK4QLZ3KNaN46WcfoL-W8FyTAVabZ-SFZehQUNcmxX13F2E_AEC07tVdxjgzkBbiSAhiMnTtNP3_fX5DNNGo4aw5kSRnzEX9idRjL4-LHcubZffCkwttfA9sWJFoxt5_i8z99RWJsHsX2nsBtU2xcnnWp3DCnPj6r5jDxZnCfcTiVHuAayKFzny=)
*   [Hình 11.5: Luồng xử lý lưu trữ và phân phối nội dung phim](http://www.plantuml.com/plantuml/png/PP6nIWD148RxUug_l428frWbe8aNK514Oh1VivFRXSrUt9rBRvNQDr1IM8c2LhdonFVODv7SdH2m6sQ-_v_vcMZeMJWk5YQgYwX_hSBsRGbMrPVDmDfYgVG2yLIpeIx6XHEiSzl5AAE9O6spNg_N6KJzEs6q54oGeNo7qQ5S5_X-2jlN0glgEKVyfyK9aYuS6HAUneAfST1pn1UXt2nXGha-xO0LMSHfzTc90A1_zVDH_3kijXuB5lV2qs0Fd6j3kCazapkOEg4DkGQ-vTo9x8zDwxXsbvgHYfaYI64LVFKoK_MA5ZnN6YRFC2gavhOtTM6xmIgKZpXA3f4w4aoo6NhEbn4PJuWlwvlR57kQuoJ1cP2Oq4D1lZLjT5RgUJGaAtUl-GK=)
*   [Hình 11.6: Luồng nghiệp vụ hủy vé và xử lý hoàn tiền tự động](http://www.plantuml.com/plantuml/png/TL8zQzjG5DtrAyueRwAK3ZPj8pkc2JOj55FeA2H5xsBvoP6kJ3k631swj4FfK0eM6Km3Xa8wwGqPNiZ_kFyao98Wb7QxNCx7FUSzvwZW8ETobJg7mHc-jzSbGgbt9PIOtKUCisn9EZaz7Zd36OcvN87p07TVISn5YIM9-QGxhBl8xt-B-H4Y8J4_4IgI-hR4Y-Tuvc6jRCs3aKDdSE--YDdz9V9o05QnXZknDmC708Od1zc4WWoHcC-X0kVsMYCKyqqdO1Le1SvifU6UP7QhmOsY7enQ_aJg_HfQIRtdFWbOsQrMcFYl9zFvV7hyBsnegn0B2fSn8wN6yhmCzF-ehqZgAse2tkW4YPBw5Xin5-1Swggrh0Z-E_zqxe_dqvucPa-8Lm6b-D0O7ipxCZVs5pPs2_KeLqzKX3HBu9SHSRTRv59VjQvFF0zlPks-u6pjn6aHmvqf-qSdNREFuAcOxuIddeTn4E5jV5x61VTmi19psPrKs8hRf-qARjLrH6VEKQoZvXyz00==)
*   [Hình 12.1: Tuần tự tương tác xác thực người dùng](http://www.plantuml.com/plantuml/png/TLDDRzim3BthLn0vTLY3fCDEmJ2qZWki-seGkzsPaTb6i29b4kqX-_M3FcAxtNQm8P5yZtpFjBZsZ8wxWnROiJNTOKTEe6JhOAqL6HOxsva6tGbcDntlOMqDEwirkHcWXpKxBMIAvOgANAyanNJLop5RsvOCR9pjLPFXjMr5Wumxz0IpCfzYgYo4I2F0_6FiiuBDVLN30ezgqLyjiEFzGjjdPU223gZq9HpH-r_MDM-21DKZKneml4QMHzIg2RaxS-nOeEPqWZlJXvG0WAmUFipd6VL-kOG26zZIpuuy2z8-CoJ2XCgDgbwk80n8XfL4fhyd3EN3bC6d4AXw6U1biO9duWTFhZZT1cJ2lqALHRoN1SpFFGC4RWqhFiLSGw-hSujO_KXEFPrWauU2J-ZtgONcCVhTCdn3bYdr7tEkuC44mTQftvJCY0uDB2yPyXIrRODIGmwPudxuYo0X2NqXjhRj4AnjEqg-aPAyZ-1BsDAJ8x-Fjw5yOiAKPM9sXJsTiQ5c0evLm-vy3Vks9Tzf_XVz-JkEkn2GqQqLl5ikuVuBl8NFF-hKn2UVJ2F2C-69MtjDfWb_vXy=)
*   [Hình 12.2: Tuần tự tương tác khóa ghế tạm thời](http://www.plantuml.com/plantuml/png/VPF1Rjim38RlUWeY9mTeaIROAK27DhQt1GZQe7OUW9QuMOWi1HBjnMy_o7RQ16XtCMpf8_d_92sU0gFdjZ42MtQsRIho0YKx3wdHP5bKhhKAVG-pZND7RVz0wYnxPmpv6M20bBqHSZpxW0hodPOq44KdXKB62WF1B9lUXgjiStNpHag7CIVAceGO9S3zzw786lQlHGaBFEb5jrnKOwK0IQZTNzODRTKT14BUgZ2F9dI7JAE--8XvYawkGNf2fabfqWRoG-H_iqGFHITZZcopXhGcUOHY2W4wwy01q2fuZX7q2KiOYGwrmKeRpJre6xGYA3tQ40iv2qcHx_AqX1-lRt3OPyzbFXTe-19jFA7g8Led1Sv3JKO908ZwuFwzKH4_sAcOeVmiwHJp3-ZOYyWExLt3jzKA3lRadQGG8W-vPSsz81FeLhYXZsgJkw6PS9bx4XYv3O_x_2NRlloSVu6NMXw9u-n6_5U-osxOOGEY4ORQ6GN6oIFyTluo6aZASlUuV6YkejxjJs8oOjJcSy-hX-MaHK5o4R_DxY0_dxJlIztGN91LGj7D3bnz3elrH5R5t-SV)
*   [Hình 12.3: Tuần tự tương tác đồng bộ giao dịch thanh toán](http://www.plantuml.com/plantuml/png/ZLFFRzem5BxxhtZYK169Xcv73bE1q2vQrjA4TkU7_MWj71lPJYR--yc9eo2ux99OplU-NuxPe_DeVLChXeqtkgdtP1boRooibIJjsTuqMg0zmsIBvvgqXxNHtXgbo4u07QozLOptUoEe8jjAJXsYQlaju1az_SLp1uXh9j3Z7Xt198khxdEsOgnt0_S_Ehq5R5-h7Spn9EVjj_cfvtGmtHjpbFep5pE8cx_9VncHX52oHK-zt_08P5NB5t2oXfDpqTd_S8H4LSi3GxPQm2VvLJ-KaKUftCYH3BYOSG5IIx-pg5rWCtgAjMcqdu6nWcok3-P2PoWclk5-i7n1y5uMC8UtaWcwcUkqnyxwD2K9QOdxe1MB292ku0LyVtY0rrym7SwfaFgOC9QcQOJ0YUp1sDeDxK2Qfcoq61t-eVsNCKUOGxvzWQdpw1it0pyQVp5NZQBoWqUe6XxEvD0e1W1mKVRxIOI1M3XCjyiyI-0ETf8VAVm3o_Kk_zWartDhIs5k42Y96okkGIKf2Z_WJwC458OVBm5ThegqY5hX9XoahJ6aWKsDKZ5IRjHuGgdeHkCwmDCoBpRPZT_1IaNOfVfOviLoLMmIHbfS7dQexf6q2BVu7m==)
*   [Hình 12.4: Tuần tự tương tác kiểm tra điều kiện tạo lịch chiếu](http://www.plantuml.com/plantuml/png/bPBDJXin58NtVegZh19158Beef50m0GX5XIaYRg_iI-DLOyTUUwuxJFqYTekkkYJy2QLFPEGIXKIc_dpyNVEzHbrsGf5wHgdg9FWksRDKP6M475b6klLEdJUKFo6KRq9NyGsZ2fuYS4vZYDGYqgYKxh_Tg2gEIQhkKZgf9KXeJMrZD5oU2fBoskbYXEc5mMrmED3lSACjdQMvhDsuBKODo5PlZF7Y24q-Lwohsp3nyYynsWrJt9wcqYu3vOl6LqdlO2EJCAxY6y6vZ7gf3DkURt0BGlkCmAcYoGs-DrgCQl8wSxbVUnDXkBynG17-qqumlnTSmYkDgm_8oIEZhOO7wGQI1CyXJYaLkG43uFMiB0MDWf0Je7f_bHtKrV1FpchvUQhvcq9dRNzCKql-jONE3jvdtikIenNySyF_mdk-TTtlO7UsEUVlxk9OjSoFeIT-ujfFqPDYVUsPGpfslEhQdNtyMRoIi8b2rdttrYd9tDKfKIZs1jb-9zo3bvB-PViJVwt_m8=)
*   [Hình 12.5: Tuần tự tương tác hoàn tiền hủy vé](http://www.plantuml.com/plantuml/png/TLF1Zjem4BtxAqOSAf0MGQkg1wH56qAqGarfjKbxD_OiM3WsjSUXgEg_LtR24hMxbsWoVczctlEOFNZYZaAZ6GzaJMXsw1WNP1taMg4XjhF1IEukC5fPUrHc3xarvApMw4R0FUJaD1DTxWQgqBLAO49KhRW1ll5BWuRWaHEU-IK1-fX9Jdp7FS9etKVfUBrYh9i6filKRm7heYpg0cRyf6Rj-zckQ-jdlvNy0-ES6u4Q-kmaAb8j9-o6ZPzOgMh50aI2zcEFWqUtaNTNvaOEk556rOh8NAyMi4UwiWRe7f1AvmSKHr3Fa4okLOCm1MFFiBo7JtDeb0c4dd5DK5iBGbkFG1RymPv9DSW085Q2wOliJjZMKgQrFQCiVWayaR8cOJjX4PpSMi37-HnMNC8J_WpeYQ7s66lqgcyDbjSxM833vs1axRZnKRerOxh5Mti7lB71q2IHNyovNc5Czd6Q91dnb4f25OH0xnD6uglKWR_VJpAUNXVg7THA794yZFDicnTbMQox6GQSBzmTeK9EFkvDzYFRbDcgBFw5FHuKQBk7B4X5Rxey7FS_Pp_Cv_3rCumxQIWd38ra0rLnMmQ_QV4UqCZurlu2)
*   [Hình 13.1: Các trạng thái của vé từ lúc giữ chỗ đến khi soát vé](http://www.plantuml.com/plantuml/png/JP6nIiD07CRtFCKtfeL2NHmwI6joj84GYbPHIeUIbbneUutr8lW4hdOMmP2Xr4K7GRmC7Ixu7lScSY6nsUxkVx_l-nrdTE_vTCFZrT8ODoTejSum8AwD3lfKYGFoxU-dob8VGQYo3vZdw_KYP066nBCThzymYjiQwraZvvgWWn6TCWg-bWa3f_ADKVZoYmKrkEVODPBS39qBeZi7IXmug189Amk3mi8yQIEYKl0QPVKyYxXkmNc1jdmDCPC_B01LsUuH-LQ9Rmw-qRCN7_pePPIoEkVgieZ8dsMAkrZkELOoXK_d_g8LCd0baX0R9PAeJjNRR-Lx35-9NLmsFyYzNgKHbYfxWlclSDgE6aPHg3F6pObHlRtQ7tEha-wSpVJt_04=)
*   [Hình 13.2: Sự dịch chuyển trạng thái hóa đơn đặt vé](http://www.plantuml.com/plantuml/png/LP6nIiDG58RtFCK_Qg6WQmTfQ6C8ZJ6eWr8wnAJq1kfDYJTAHmTnw6AUG4kGek8c2FSE3ZSlSjv4affgjtCE__UV_t2CxhK8Kf5TJOrXQuHs-m2-vVKTpqO70qRgAOOWkKnGvYI_16xqgz4eQhNfzD51-QWBS4RoWqF4fEuu1Abts84OtmRpBSGwzvqJgw86J7_o2GGBE8D8z993f0cVO7yFCwQbsE8EJSUjCJiE4aIa5Y739Qd5UbN8IEMnKGUgv3tJwrdkchZGRnb2agiCZDHgNfrHLSKCKr8Fs669VcwIx_xpE3xoNUkizZZDIBu8X2mc-PsXp7M1A2Prpv46nc-u2XgsHaPpOzF_XTbCDjRDf3lcKVM87m==)
*   [Hình 13.3: Trạng thái của một giao dịch thanh toán tài chính](http://www.plantuml.com/plantuml/png/NP2zIWD158NxUOfJQY3Ofv18TZS6moAkMuKKcqdOEoJEY8vAIYiB6tq2imGHiRNQAISlSjz4HioVxUNxpZbSqRwrnOszkvg9GME8PlCOvt4QzT8kMZWZTcyAbklAe5I5mPZTioInHWAUvPrEd6L9taSBtS9E7eevHhuoiEGNcY3zjoxtbEIaru-ZW6ypOOdhTuiHrvN24IxPVK4IkrUrvrx4IPv6l_RgnIz1nYyqh6Btg279O4g-aeJGNU9WIWh4xcEEU_zvA7R6_WixtSqXTijhpDWzYR-jWHuqXc9Zh0_jYHw7x_q0)
*   [Hình 13.4: Trạng thái phân phối phát hành của phim](http://www.plantuml.com/plantuml/png/ut8eBaaiAYdDpU6ArefLqDMrKt3sz_NqSuyFzlVtKx1IE3BXI7DUkaBsuRqA9Hc7j-IbAvHavYaKP6JcSY4h16dqym-F3_Rm3_VqSmThVBXhVvv2NlhX1PKA1Hc75vOeP1nUa9UXK7PuWKBouSqAEGztToTdA2HdP3xSjR-K2rato3HNFvTuVpUma8ALWb_wmzshyz9XgXKqF1xksby2DKCJmocecZqUxbwEuWOkP7cG-cYjM2w7rBmKK3W000==)
*   [Hình 13.5: Trạng thái hiển thị của suất chiếu ngoài rạp](http://www.plantuml.com/plantuml/png/ut8eBaaiAYdDpU6ArefLqDMrKt09SdGBKR1I27cuQs6-Gix3tTt96Geb6OUtS45aG6eSdKCymrmLh1GYIX_kMbgYaFHmr-8ycDhaZCo7k_QNSa4LWTJx-3jxkxf03SrLoCuul3bHuSZ4XxkR5OvCp7oukx5K8JdZuUxEl0o5z8o7k_PpGJMWsENxSFTygDQSXxiMPY9RuERfvndi0RRYo8J3Ys5kKAZ8pqldWak2L4PhnN8vfEQbWBmC00==)
*   [Hình 14.1: Biểu đồ lớp UML của hệ thống](http://www.plantuml.com/plantuml/png/bLR1Jjmm4BtxAwmzbQ95S4LL1NGh5QbGn0BtYJDDB1mxiiTBjnN_Njbn4fD4xNBQzNlElF5avZdimX5OyerYxbdg5YmqN2XmxfB8oi8JNWkZj_8tybF68iCV7Lh-Xt7E-PfxX_Pwmy_vu-Fr9iCqDCZF-PQir5N2iG6ffc0BphqOMtu3Ly-uskXP5Eak1SbTm0jZ58AEn35NffBwmr5QMQoa8xG386hG5TubkGz7xBK_qBrHE1p86eNJ0mNiTk509JfXPKlIw94QmjwXRQHpWUo3jmCqbHYPzmjTMT2Y7aIAk9mABBqGA4kBparX8Mc_8FD5QcnWa15nUOZCv3LcTJTDLdVJ719CG0ifGQafU_XXtyusEmBoRa5wYq23j4EW-Ij_-Gu5pjerxBtrJO4s9V0cPCmX3nk0QMZQjulTvBmLDTWARxmYsIePDKhZ2uMZp8tPoL6Z2QkPW2GrRo5l8VLFLZTK20utG65_-Eaxey9x8Ach_rMqcwqAQOC4KhbyhhQrUI7PP1L9m3JXQ48FOMUNHFZRUuOkbua27DvPAN2iqRyo5A24Lq3ujGius89qFtPe5RHvvbV6F8V33oFLhQTv9pWhNvOW6G9rsHYlwS0KBG9XaXvj2xH0DQ93ZWzIFEFOn1INCrivf4AZOy6-GJt6RBlrB6W7to3Lffms25dG3aHejLipCvntbAErHg1pcQ7_zFgDRpyPB-hiBjfrwscwmfJpQP1EX5IUGFbPVNfooL7mLoljVZemntm7IfP0eQzU6OjNv4gl-7hzcQ_ELl6AOV6U6L2zocu8bZmyxFsuNaUsyrkMR3TdWd6ow9uvkaKW5eqjL-vjQTp_gT-Vff5rbh98TGV9cDI8R9Zj9R8VdpoxhbrJVjap2SyVYTJfoSdPgk_8aUvFrj6f0nYxG5s6hvY_)

### 20.3 Danh sách bảng biểu trong tài liệu
*   [Bảng 3.1: Danh sách Actor và quyền hạn tương ứng](#3-danh-sách-actor-và-phân-quyền)
*   [Bảng 8.1: Bảng tổng hợp các bảng trong Cơ sở dữ liệu](#bảng-81-bảng-tổng-hợp-các-bảng-trong-cơ-sở-dữ-liệu)
*   [Bảng 10.1: Đặc tả chi tiết Use Case Đặt vé xem phim (UC-BOOK-01)](#bảng-101-đặc-tả-chi-tiết-use-case-đặt-vé-xem-phim-uc-book-01)
*   [Bảng 10.2: Đặc tả chi tiết Use Case Thanh toán đặt vé (UC-BOOK-02)](#bảng-102-đặc-tả-chi-tiết-use-case-thanh-toán-đặt-vé-uc-book-02)
*   [Bảng 10.3: Đặc tả chi tiết Use Case Quản lý lịch chiếu (UC-SHOW-01)](#bảng-103-đặc-tả-chi-tiết-use-case-quản-lý-lịch-chiếu-uc-show-01)
*   [Bảng 16.1: Quy tắc Validation dữ liệu](#16-quy-tắc-validation-dữ-liệu)
*   [Bảng 17.1: Bảng mã lỗi chi tiết (Error Codes)](#17-bảng-mã-lỗi-chi-tiết-error-codes)
*   [Bảng 18.1: Ma trận phân quyền (Role-Permission Matrix)](#18-ma-trận-phân-quyền-role-permission-matrix)

---

*Tài liệu đặc tả kết thúc tại đây. Bản quyền dự án thuộc về Đơn vị Phát triển Backend.*
