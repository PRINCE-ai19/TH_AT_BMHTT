## 1. Thông tin sinh viên
- **Họ và tên:** Phạm Đỗ Hoàng Luân
- **Mã số sinh viên (MSSV):** 1150070026
- **Lớp:** 11_ĐH_TMĐT
- **Học phần:** Thực hành An toàn Hệ thống Thông tin
- **Link_youtube** : https://youtu.be/_agISKp8C1s


# LAB5_HamBam – Hàm băm, kiểm tra toàn vẹn tệp và chứng chỉ X.509

Bài thực hành số 5 môn Bảo mật hệ thống thông tin. Ứng dụng Java Swing minh họa các hàm băm (MD5, SHA), kiểm tra tính toàn vẹn của tệp và tạo chứng chỉ số X.509 tự ký. Lịch sử thao tác được lưu vào Microsoft SQL Server.

## Chức năng

| Bài | Chức năng | Lớp xử lý | Form giao diện |
|---|---|---|---|
| 5.1 | Băm MD5 (128 bit, 32 ký tự HEX) | `MD5Util` | `frm_MD5` |
| 5.2 | Băm SHA-1, SHA-256, SHA-512 | `SHAUtil` | `frm_SHA` |
| 5.3 | Kiểm tra toàn vẹn tệp bằng SHA-256 (Choose File, File Hash, Save Hash, Verify Hash) | `FileHashUtil` | `frm_FileHash` |
| 5.4 | Tạo chứng chỉ X.509 tự ký (RSA 2048 + SHA256withRSA), xuất PEM | `SSLUtil` | `frm_SSL` |
| Kết nối CSDL | Nhập thông tin và kiểm tra kết nối SQL Server | `DbConfig` | `frm_KetNoiSQL` |
| Lịch sử | Xem 50 thao tác băm mới nhất | `HistoryDao` | `frm_LichSu` |

Lớp dùng chung: `HashUtil` (băm chuỗi và băm tệp bằng `MessageDigest`), `FileTextIO` (mở và lưu tệp văn bản UTF-8).

## Công nghệ

- Java 17, giao diện Java Swing
- Apache NetBeans IDE 31, Maven (`pom.xml`)
- Thư viện BouncyCastle (tạo chứng chỉ X.509)
- Microsoft SQL Server 2019 (15.00.2210) và SQL Server Management Studio
- Package: `week_05`

## Cấu trúc mã nguồn

```
LAB5_HamBam
├── pom.xml
└── src/main/java/week_05
    ├── LAB5_HamBam.java      # lớp chạy chương trình
    ├── HashUtil.java         # băm chuỗi / băm tệp
    ├── MD5Util.java          # Bài 5.1
    ├── SHAUtil.java          # Bài 5.2
    ├── FileHashUtil.java     # Bài 5.3
    ├── SSLUtil.java          # Bài 5.4
    ├── FileTextIO.java       # đọc/ghi tệp văn bản
    ├── DbConfig.java         # cấu hình kết nối SQL Server
    ├── HistoryDao.java       # ghi/đọc lịch sử vào CSDL
    ├── frm_KetNoiSQL.java
    ├── frm_LichSu.java
    ├── frm_MD5.java
    ├── frm_SHA.java
    ├── frm_FileHash.java
    └── frm_SSL.java
```

## Cơ sở dữ liệu

Cơ sở dữ liệu `LAB5_HamBam` gồm ba bảng:

| Bảng | Mục đích |
|---|---|
| `dbo.HashHistory` | Lưu thuật toán, loại đầu vào (TEXT hoặc FILE), tên tệp, giá trị băm và thời điểm tạo |
| `dbo.PasswordUsers` | Lưu tên đăng nhập và mật khẩu đã băm |
| `dbo.CertificateHistory` | Lưu thông tin chủ thể, số serial và vân tay SHA-256 của chứng chỉ |

Tài khoản `lab5_user` được cấp quyền `SELECT`, `INSERT` trên cả ba bảng. Ứng dụng không lưu mật khẩu trong mã nguồn mà nhập trên form kết nối khi chạy.

## Hướng dẫn chạy

1. Mở SQL Server Management Studio, chạy script tạo cơ sở dữ liệu `LAB5_HamBam` và ba bảng, sau đó chạy script tạo đăng nhập `lab5_user` và cấp quyền.
2. Mở project `LAB5_HamBam` trong NetBeans, chờ Maven tải thư viện.
3. Chạy form `frm_KetNoiSQL`, nhập Server (ví dụ `127.0.0.1`), Port (ví dụ `14333`), Database `LAB5_HamBam`, User `lab5_user` và mật khẩu, rồi bấm **Test Connection**.
4. Khi hiện thông báo kết nối thành công, bấm **Xem lịch sử** để mở lịch sử thao tác.
5. Chạy `frm_MD5`, `frm_SHA`, `frm_FileHash`, `frm_SSL` để thử từng bài.

Nếu chưa kết nối SQL Server, các bài vẫn băm và tạo chứng chỉ bình thường, chỉ không lưu lịch sử.

## Kết quả mẫu

- MD5 của chuỗi `abc`: `900150983cd24fb0d6963f7d28e17f72`
- SHA-1 của chuỗi `abc`: `a9993e364706816aba3e25717850c26c9cd0d89d`
- Kiểm tra tệp `hopdong.txt`: **Save Hash** tạo tệp `hopdong.txt.sha256`, **Verify Hash** trả về `MATCH` khi tệp chưa bị thay đổi và `MISMATCH` khi đã bị sửa.
- Chứng chỉ X.509 được lưu thành tệp `lab5_certificate.pem.txt`.

Toàn bộ ảnh chụp màn hình minh họa nằm trong báo cáo `Doc3_co_chu_thich.docx` (Hình 1 đến Hình 35).

## Lưu ý

- MD5 và SHA-1 đã bị phá vỡ về mặt mật mã, bài này chỉ dùng để học tập. Nên dùng SHA-256 trở lên trong thực tế.
- Chứng chỉ tạo trong bài là chứng chỉ tự ký (không do CA cấp), chỉ dùng để thực hành.
