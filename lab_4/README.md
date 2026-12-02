# BÁO CÁO THỰC HÀNH AN TOÀN VÀ BẢO MẬT THÔNG TIN — LAB 4: TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET (ALICE – BOB – DESCS – SOCKET CLI – SOCKET SWING – SQL SERVER)

## 1. Thông tin sinh viên
- **Họ và tên:** Phạm Đỗ Hoàng Luân
- **Mã số sinh viên (MSSV):** 1150070026
- **Lớp:** 11_ĐH_TMĐT
- **Link YouTube:** https://www.youtube.com/watch?v=qWodAUeRUyg
- **Học phần:** An toàn và Bảo mật Thông tin (Thực hành)
- **Nền tảng & Công nghệ sử dụng:**
  - **Ngôn ngữ & SDK:** Java (JDK 17) – sử dụng thư viện mật mã chuẩn `java.security`, `javax.crypto` và lập trình mạng `java.net`
  - **Môi trường phát triển (IDE):** Apache NetBeans IDE 31 (NetBeans GUI Builder – Java Swing `JFrame`)
  - **Quản lý dự án & Phụ thuộc:** Apache Maven (`pom.xml`: thư viện `com.microsoft.sqlserver:mssql-jdbc:12.8.1.jre11`)
  - **Hệ quản trị Cơ sở dữ liệu:** Microsoft SQL Server 15.0.2210.4 (`127.0.0.1`, TCP Port `14333`, CSDL `LAB4_DHSocket`, bảng `dbo.EventHistory`, tài khoản phân quyền tối thiểu `lab4_user`) & SQL Server Management Studio (SSMS)

---

## 2. Danh sách tệp báo cáo và tài nguyên trong thư mục
- **Báo cáo Word hoàn chỉnh (đã điền đầy đủ thông tin, thuyết minh & bảng phân tích kỹ thuật chi tiết 41 hình):** `Huynh_cho.docx`
- **Tài liệu hướng dẫn thực hành gốc:** `LAB4_HuongDan.pdf`
- **Cấu trúc project Maven `LAB4_DHSocket` (package `week_04`):**
  - `pom.xml`: Cấu hình biên dịch Java 17 (`maven.compiler.release = 17`), mã hóa nguồn `UTF-8`, lớp chính `week_04.frm_Menu` và thư viện JDBC `mssql-jdbc:12.8.1.jre11`.
  - **Các lớp tiện ích & truy cập CSDL dùng chung (Phần 1):**
    - `CryptoUtil.java`: Tiện ích `SecureRandom`, chuyển đổi `HEX`/`Base64`, tạo cặp khóa Diffie–Hellman 2048-bit (`generateDhKeyPair()` cho Alice/Server và `generateDhKeyPair(PublicKey)` cho Bob/Client dùng chung $p, g$), tính bí mật chung `sharedSecret(...)`, tính dấu vân tay SHA-256 (`fingerprint`), dẫn xuất khóa DES 8 byte (`deriveDesKey`), dẫn xuất khóa AES 16 byte (`deriveAesKey`), mã hóa/giải mã `DES/CBC/PKCS5Padding` và `AES/GCM/NoPadding`.
    - `LocalExchange.java`: Kênh trao đổi tệp cục bộ trong thư mục `data_lab4` (`A.pub`, `B.pub` lưu khóa công khai Base64; `A.txt`, `B.txt` lưu khóa DES 8 byte HEX); khóa riêng tuyệt đối không ghi ra đĩa.
    - `FileTextIO.java`: Hộp thoại `JFileChooser` mở/lưu tệp văn bản `.txt` chuẩn `UTF-8`.
    - `DbConfig.java` & `HistoryDao.java`: Lưu thông tin kết nối SQL Server trong bộ nhớ RAM (mật khẩu dạng `char[]`, không hardcode), ghi và đọc 50 dòng lịch sử mới nhất từ bảng `dbo.EventHistory` bằng `PreparedStatement` chống SQL Injection.
    - `frm_KetNoiSQL.java` & `frm_LichSu.java`: Biểu mẫu cấu hình/kiểm tra kết nối SQL Server và xem lịch sử sự kiện từ `dbo.EventHistory`.
  - **Bài 4.1 – Giao thức Diffie–Hellman (Alice – Bob – DESCS):**
    1. `frm_Alice.java`: Biểu mẫu phía Alice tạo cặp khóa DH 2048-bit (xuất `A.pub`), đọc `B.pub`, tính bí mật chung (256 byte) + vân tay SHA-256 và xuất khóa DES `A.txt`.
    2. `frm_Bob.java`: Biểu mẫu phía Bob đọc `A.pub` để dùng chung tham số $(p, g)$, sinh cặp khóa DH (xuất `B.pub`), tính bí mật chung + vân tay SHA-256 và xuất khóa DES `B.txt`.
    3. `frm_DESCS.java`: Biểu mẫu mã hóa/giải mã DES-CBC bằng khóa chung (`Open Alice's Key` / `Open Bob's Key`), hỗ trợ lưu và mở tệp bản mã (`descs_ciphertext.txt`).
  - **Bài 4.2 – Diffie–Hellman với TCP Socket (CLI & Swing):**
    1. `SocketProtocol.java`: Định nghĩa giao thức bắt tay Diffie–Hellman trên TCP Socket (timeout 15 giây) và lớp `Channel` mã hóa/giải mã xác thực `AES-128-GCM` qua `writeUTF` / `readUTF`.
    2. `socket_Server.java` & `socket_Client.java`: Phiên bản dòng lệnh (CLI) chạy trên cổng TCP `12345`.
    3. `ServerWorker.java`: Chạy vòng lặp `ServerSocket.accept()` trên luồng nền (daemon thread) và đẩy nhật ký về giao diện an toàn qua `SwingUtilities.invokeLater`.
    4. `frm_socket_Server.java` & `frm_socket_Client.java`: Biểu mẫu Swing cho TCP Socket Server và Client, hiển thị vân tay khóa AES, bản mã Base64, bản rõ giải mã và hỗ trợ ngắt/kết nối lại nhiều phiên.

---

## 3. Tóm tắt Lý thuyết & Kết quả Kiểm thử Thực tế

### 3.1. Bảng tổng hợp dữ liệu kiểm thử thực tế trên máy thực hành

| Bài | Thuật toán / Chức năng | Lớp xử lý & Form GUI | Dữ liệu đầu vào | Tham số / Khóa | Kết quả đầu ra / Quan sát |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phần 1** | **SQL Server & Lịch sử** | `DbConfig`, `HistoryDao` / `frm_KetNoiSQL`, `frm_LichSu` | `127.0.0.1`, Port `14333`, DB `LAB4_DHSocket` | User: `lab4_user` (quyền `SELECT`, `INSERT` trên `dbo.EventHistory`) | `Kết nối thành công: Microsoft SQL Server 15.00.2210 - database LAB4_DHSocket`; tải thành công bảng 5 cột |
| **4.1** | **Diffie–Hellman (Alice & Bob)** | `CryptoUtil`, `LocalExchange` / `frm_Alice`, `frm_Bob` | Trao đổi `A.pub`, `B.pub` và xuất `A.txt`, `B.txt` trong `data_lab4` | DH 2048-bit; Vân tay SHA-256 (16 HEX); DES 8 byte (16 HEX) | Shared secret 2 bên trùng khớp (`DFD90615B2029D3E...`); Vân tay: `96A16AD287E4AF2D`; Khóa DES: `D3F155797E9BCFE7` |
| **4.1** | **DESCS (DES-CBC)** | `CryptoUtil`, `FileTextIO` / `frm_DESCS` | `"nà ná ná anh Phùng Thanh Độ"` | Khóa DES `D3F155797E9BCFE7` (`DES/CBC/PKCS5Padding`) | Bản mã Base64: `LbcLfCSCKQ6aMEAruii3EeqVT0sLx2ftKaJtkc/Z/WnjntOboMoeFrRO1bilLu5m` |
| **4.2** | **TCP Socket CLI** | `SocketProtocol`, `socket_Server`, `socket_Client` | `"ha"` (`127.0.0.1:12345`) | DH 2048-bit $\rightarrow$ AES-128-GCM; Vân tay AES: `3FB3A8F9EC18CF63` | Server (`/127.0.0.1:50608`) nhận `ecAm/R1fhJW7394j8EJrgk8bJMctT7uNYKCOqwjk` và giải mã đúng `"ha"` |
| **4.2** | **TCP Socket Swing** | `ServerWorker` / `frm_socket_Server`, `frm_socket_Client` | Chuỗi Unicode 108 ký tự tiếng Việt; thử Disconnect & Connect lại | Phiên 1 (`:61026`): `276337FB096BA8E8`; Phiên 2 (`:61035`): `7583DF017C858024` | Giải mã nguyên văn 108 ký tự tiếng Việt; mỗi lần kết nối mới sinh một khóa phiên AES mới (Forward Secrecy) |

### 3.2. So sánh cơ chế mật mã giữa Bài 4.1 và Bài 4.2

| Tiêu chí | Bài 4.1 (Alice – Bob – DESCS) | Bài 4.2 (TCP Socket CLI & Swing) |
| :--- | :--- | :--- |
| **Kênh trao đổi khóa công khai** | Tệp cục bộ `data_lab4\A.pub`, `B.pub` | Truyền trực tiếp qua luồng TCP (`DataInputStream` / `DataOutputStream`) |
| **Dẫn xuất khóa phiên (KDF)** | 8 byte đầu của $\text{SHA-256}(\text{"LAB4-DES"} \parallel \text{secret})$ | 16 byte đầu của $\text{SHA-256}(\text{"LAB4-AES"} \parallel \text{secret})$ |
| **Thuật toán mã hóa** | `DES/CBC/PKCS5Padding` ($\text{Base64}(\text{IV}_{8\text{B}} \parallel \text{Ciphertext})$) | `AES/GCM/NoPadding` ($\text{Base64}(\text{IV}_{12\text{B}} \parallel \text{Ciphertext} \parallel \text{Tag}_{16\text{B}})$) |
| **Bảo vệ toàn vẹn & Forward Secrecy** | DES-CBC không có thẻ xác thực; minh họa dùng khóa qua tệp | AES-GCM phát hiện mọi sửa đổi bản mã; mỗi phiên TCP sinh cặp khóa DH tạm thời mới |

### 3.3. Tóm tắt cơ chế toán học & an ninh của Diffie–Hellman
1. **Thiết lập khóa chung:** Alice (hoặc Server) chọn số nguyên tố $p$ (2048-bit) và phần tử sinh $g$, giữ khóa riêng $a$ và gửi $A = g^a \bmod p$. Bob (hoặc Client) dùng cùng $(p, g)$, giữ khóa riêng $b$ và gửi $B = g^b \bmod p$. Cả hai tự tính bí mật chung $K = B^a \bmod p = A^b \bmod p$.
2. **Phòng chống tấn công đứng giữa (MITM):** Diffie–Hellman thuần không xác thực danh tính, do đó hai bên so sánh **vân tay SHA-256** (16 ký tự HEX đầu) qua kênh ngoài để đảm bảo khóa công khai không bị đánh tráo.
3. **Bảo mật luồng mạng & CSDL:** Trong bài 4.2, mọi bản tin được bảo vệ bởi **AES-128-GCM** với IV 12 byte sinh ngẫu nhiên mỗi gói tin; lịch sử lưu trong SQL Server (`dbo.EventHistory`) chỉ ghi tác nhân, thao tác và kết quả (`SUCCESS`/`FAIL`), không bao giờ lưu bản rõ hay khóa bí mật.

---

## 4. Danh mục 41 Hình ảnh Minh chứng trong Báo cáo Word (`Huynh_cho.docx`)

### 4.1. Phần 1 – Project Maven, Lớp tiện ích, SQL Server & Form Kết nối / Lịch sử (`Hình 1` $\rightarrow$ `Hình 12`)
- **Hình 1 (`image1.png`):** Khởi tạo project Maven `LAB4_DHSocket` và cài đặt lớp tiện ích `CryptoUtil.java`.
- **Hình 2 (`image2.png`):** Cài đặt lớp kênh trao đổi tệp cục bộ `LocalExchange.java` (`data_lab4`).
- **Hình 3 (`image3.png`):** Cài đặt lớp đọc/ghi tệp văn bản UTF-8 `FileTextIO.java`.
- **Hình 4 (`image4.png`):** Thực thi script tạo CSDL `LAB4_DHSocket` và bảng `dbo.EventHistory` trên SSMS.
- **Hình 5 (`image5.png`):** Tạo tài khoản SQL `lab4_user` và cấp quyền tối thiểu `SELECT, INSERT` trên `dbo.EventHistory`.
- **Hình 6 (`image6.png`):** Cài đặt lớp quản lý cấu hình kết nối SQL Server `DbConfig.java`.
- **Hình 7 (`image7.png`):** Thiết kế giao diện biểu mẫu kết nối SQL Server `frm_KetNoiSQL.java`.
- **Hình 8 (`image8.png`):** Cài đặt mã nguồn xử lý sự kiện nút `Test Connection` (`btn_testActionPerformed`) trong `frm_KetNoiSQL.java`.
- **Hình 9 (`image9.png`):** Thiết kế giao diện biểu mẫu xem lịch sử thao tác `frm_LichSu.java`.
- **Hình 10 (`image10.png`):** Cài đặt constructor và phương thức `loadData()` trong `frm_LichSu.java`.
- **Hình 11 (`image11.png`):** Chạy kiểm thử kết nối Microsoft SQL Server thành công trên `frm_KetNoiSQL` (`15.00.2210 - database LAB4_DHSocket`).
- **Hình 12 (`image12.png`):** Chạy kiểm thử biểu mẫu xem lịch sử `frm_LichSu` (tải 0 dòng ban đầu từ `dbo.EventHistory`).

### 4.2. Bài 4.1 – Giao thức Diffie–Hellman: Alice – Bob – DESCS (`Hình 13` $\rightarrow$ `Hình 30`)
- **Hình 13 (`image13.png`):** Thiết kế giao diện biểu mẫu `frm_Alice.java`.
- **Hình 14 (`image14.png`):** Cài đặt sự kiện nút `Alice's Key Generate` (`btn_generateActionPerformed`) trong `frm_Alice.java`.
- **Hình 15 (`image15.png`):** Cài đặt sự kiện nút `Bob's Key Display` (`btn_displayActionPerformed`) trong `frm_Alice.java`.
- **Hình 16 (`image16.png`):** Cài đặt sự kiện nút `Make Secret Key` (`btn_secretActionPerformed`) trong `frm_Alice.java`.
- **Hình 17 (`image17.png`):** Cài đặt sự kiện nút `Encrypt Secret Key` (`btn_encryptkeyActionPerformed`) trong `frm_Alice.java`.
- **Hình 18 (`image18.png`):** Thiết kế giao diện biểu mẫu `frm_Bob.java` (nhân bản từ `frm_Alice`).
- **Hình 19 (`image19.png`):** Cài đặt sự kiện nút `Bob's Key Generate` (`btn_generateActionPerformed` – dùng chung $p, g$ từ `A.pub`) trong `frm_Bob.java`.
- **Hình 20 (`image20.png`):** Cài đặt sự kiện nút `Alice's Key Display` (`btn_displayActionPerformed`) trong `frm_Bob.java`.
- **Hình 21 (`image21.png`):** Cài đặt sự kiện nút `Make Secret Key` (`btn_secretActionPerformed`) trong `frm_Bob.java`.
- **Hình 22 (`image22.png`):** Chạy kiểm thử song song `frm_Alice` và `frm_Bob`: vân tay SHA-256 (`96A16AD287E4AF2D`) và khóa DES (`D3F155797E9BCFE7`) trùng khớp 100%.
- **Hình 23 (`image23.png`):** Kiểm tra 4 tệp khóa (`A.pub`, `A.txt`, `B.pub`, `B.txt`) trong thư mục `data_lab4` trên Windows Explorer.
- **Hình 24 (`image24.png`):** Thiết kế giao diện biểu mẫu mã hóa DES bằng khóa chung `frm_DESCS.java`.
- **Hình 25 (`image25.png`):** Cài đặt sự kiện nút `Open Alice's Key` (`btn_alicekeyActionPerformed`) trong `frm_DESCS.java`.
- **Hình 26 (`image26.png`):** Cài đặt sự kiện nút `Open Bob's Key` trong `frm_DESCS.java`.
- **Hình 27 (`image27.png`):** Cài đặt sự kiện nút `Encrypt` (`btn_encryptActionPerformed`) trong `frm_DESCS.java`.
- **Hình 28 (`image28.png`):** Cài đặt sự kiện nút `Decrypt` (`btn_decryptActionPerformed`) trong `frm_DESCS.java`.
- **Hình 29 (`image29.png`):** Cài đặt sự kiện nút `Save to File` và `Open File` trong `frm_DESCS.java`.
- **Hình 30 (`image30.png`):** Chạy kiểm thử mã hóa DES trên `frm_DESCS` với bản rõ `"nà ná ná anh Phùng Thanh Độ"` và khóa `D3F155797E9BCFE7`.

### 4.3. Bài 4.2 – Diffie–Hellman với TCP Socket: CLI & Swing (`Hình 31` $\rightarrow$ `Hình 41`)
- **Hình 31 (`image31.png`):** Chạy kiểm thử `socket_Client.java` (CLI): kết nối `127.0.0.1:12345`, vân tay AES `3FB3A8F9EC18CF63`, gửi `"ha"`.
- **Hình 32 (`image32.png`):** Chạy kiểm thử `socket_Server.java` (CLI): nhận kết nối `/127.0.0.1:50608`, trùng vân tay `3FB3A8F9EC18CF63`, giải mã đúng `"ha"`.
- **Hình 33 (`image33.png`):** Thiết kế giao diện biểu mẫu `frm_socket_Server.java`.
- **Hình 34 (`image34.png`):** Cài đặt sự kiện nút `Start` (`btn_startActionPerformed`) khởi chạy `ServerWorker` trong `frm_socket_Server.java`.
- **Hình 35 (`image35.png`):** Cài đặt sự kiện nút `Stop` (`btn_stopActionPerformed`) dừng `ServerWorker` trong `frm_socket_Server.java`.
- **Hình 36 (`image36.png`):** Thiết kế giao diện biểu mẫu `frm_socket_Client.java`.
- **Hình 37 (`image37.png`):** Cài đặt sự kiện nút `Connect` (`btn_connectActionPerformed`) trong `frm_socket_Client.java`.
- **Hình 38 (`image38.png`):** Cài đặt sự kiện nút `Send to Server` (`btn_sendActionPerformed`) trong `frm_socket_Client.java`.
- **Hình 39 (`image39.png`):** Cài đặt sự kiện nút `Disconnect` (`btn_disconnectActionPerformed`) trong `frm_socket_Client.java`.
- **Hình 40 (`image40.png`):** Chạy kiểm thử truyền thông điệp Unicode 108 ký tự mã hóa AES-GCM giữa `frm_socket_Server` và `frm_socket_Client` (vân tay `276337FB096BA8E8`).
- **Hình 41 (`image41.png`):** Kiểm thử ngắt kết nối và kết nối lại phiên mới (cổng `:61035`) sinh vân tay khóa AES mới hoàn toàn (`7583DF017C858024`).

---

## 5. Hướng dẫn chạy lại dự án trên máy cá nhân
1. **Khởi động SQL Server:** Đảm bảo dịch vụ SQL Server đang chạy, bật `TCP/IP` cổng `14333` và bật chế độ xác thực `Mixed Mode`.
2. **Tạo CSDL & tài khoản:** Chạy `01_Tao_CSDL.sql` và `02_Tao_User_SQL.sql` trong SSMS để tạo `LAB4_DHSocket`, bảng `dbo.EventHistory` và tài khoản `lab4_user` (mật khẩu `LabUser@2026`).
3. **Mở dự án trong NetBeans:** Mở project Maven `LAB4_DHSocket` $\rightarrow$ **Clean and Build (`Shift+F11`)**.
4. **Chạy chương trình:**
   - **Bài 4.1 (Alice – Bob – DESCS):** Chạy đồng thời `frm_Alice` và `frm_Bob` (`Shift+F6`), thực hiện lần lượt Alice Generate $\rightarrow$ Bob Generate $\rightarrow$ Display $\rightarrow$ Make Secret Key $\rightarrow$ Encrypt Secret Key, sau đó mở `frm_DESCS` để mã hóa/giải mã.
   - **Bài 4.2 CLI:** Chạy `socket_Server.java` trước (`Shift+F6`), sau đó chạy `socket_Client.java`; nhớ bấm **Stop** (nút đỏ) ở tab Output Server trước khi chạy bản giao diện.
   - **Bài 4.2 Swing:** Chạy `frm_socket_Server` và bấm **Start** trước, sau đó chạy `frm_socket_Client` $\rightarrow$ bấm **Connect** $\rightarrow$ nhập thông điệp $\rightarrow$ **Send to Server**.
