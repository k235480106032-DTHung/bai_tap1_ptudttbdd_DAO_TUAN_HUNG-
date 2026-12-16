# BÀI TẬP 1: PHÁT TRIỂN PHẦN MỀM TRÊN THIẾT BỊ DI ĐỘNG

* **Họ và tên:** Đào Tuấn Hưng
* **Lớp:** K59KMT.K01
* **Mã số sinh viên:** K235480106032
* **Trường:** Đại học Kỹ thuật Công Nghiệp Thái Nguyên - TNUT

---

## Mục lục
1. [Phần 1: Trình bày hiểu biết về MIT App Inventor](#phần-1-trình-bày-hiểu-biết-về-mit-app-inventor)
2. [Phần 2: Hướng dẫn tạo App 3 màn hình trên MIT App Inventor](#phần-2-hướng-dẫn-tạo-app-3-màn-hình-trên-mit-app-inventor)
3. [Phần 3: Giải thích kết quả xuất File APK và Mã QR](#phần-3-giải-thích-kết-quả-xuất-file-apk-và-mã-qr)
4. [Phần 4: Cài đặt trình giả lập Android trên Ubuntu 22.04.5 và chạy APK](#phần-4-cài-đặt-trình-giả-lập-android-trên-ubuntu-22045-virtualbox-và-chạy-apk)
5. [Phần 5: Cài đặt trên điện thoại thật Android & Đánh giá kết quả](#phần-5-cài-đặt-trên-điện-thoại-thật-android--đánh-giá-kết-quả)

---

## Phần 1: Trình bày hiểu biết về MIT App Inventor

* **Khái niệm:** MIT App Inventor là môi trường phát triển ứng dụng di động mã nguồn mở, hoạt động trực tiếp trên trình duyệt web, do Google phát triển ban đầu và hiện được Viện Công nghệ Massachusetts (MIT) duy trì.
* **Cơ chế hoạt động (Lập trình kéo thả & Hướng sự kiện):** Thay vì viết các dòng mã phức tạp (như Java/Kotlin), người dùng sử dụng mô hình lập trình hướng sự kiện (Event-Driven Programming) thông qua các khối lệnh trực quan (Blocks) ghép nối với nhau như trò chơi xếp hình Lego.
* **Cấu trúc gồm 2 phần chính:**
  * **Designer (Thiết kế giao diện):** Nơi kéo thả các thành phần giao diện (Nút bấm, Nhãn chữ, Ô nhập liệu, Hình ảnh...) và điều chỉnh thuộc tính (màu sắc, kích thước).
  * **Blocks (Lập trình logic):** Nơi lắp ghép các khối lệnh sự kiện (khi bấm nút, chuyển màn hình, tính toán công thức) để điều khiển ứng dụng hoạt động.
* **Ưu điểm:** Dễ tiếp cận với người mới bắt đầu, kiểm thử thời gian thực qua kết nối không dây, xuất trực tiếp ra file cài đặt chuẩn Android (`.apk`).

---

## Phần 2: Hướng dẫn tạo App 3 màn hình trên MIT App Inventor

Bài toán lựa chọn: **Tính diện tích hình chữ nhật** (S = a x b).

### Bước 1: Tạo dự án mới
1. Mở trình duyệt trên Ubuntu, truy cập `https://ai2.appinventor.mit.edu` và đăng nhập tài khoản Google.
2. Chọn **Start new project** -> Đặt tên dự án: `TinhDienTichHCN` -> **OK**.

### Bước 2: Thiết kế & Lập trình Màn hình 1 (`Screen1` - Trang chủ)

#### 1. Phần Designer (Giao diện)
Kéo thả từ bảng **Palette** (bên trái) vào màn hình điện thoại ở giữa:
* `Label` (đổi tên thành `lblTieuDe`): Sửa thuộc tính `Text` thành `"ỨNG DỤNG GIẢI TOÁN HÌNH CHỮ NHẬT"`.
* `Label` (đổi tên thành `lblDeBai`): Sửa `Text` thành `"Bài toán: Tính diện tích hình chữ nhật khi biết chiều dài (a) và chiều rộng (b)."`.
* `Button` (đổi tên thành `btnGiaiToan`): Sửa `Text` thành `"Giải toán"`.
* `Button` (đổi tên thành `btnTacGia`): Sửa `Text` thành `"Thông tin tác giả"`.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/5a6cd79c-8631-45d2-a397-8a554c86927d" />

#### 2. Phần Blocks (Khối lệnh)
* Nhấn nút **Blocks** (góc trên bên phải).
* Bấm vào `btnGiaiToan` -> kéo khối `when btnGiaiToan.Click do`.
* Bấm vào nhóm `Control` -> kéo khối `open another screen screenName` lắp vào trong -> gắn thêm khối `Text` (rỗng) và gõ chính xác chữ `Screen3`.
* Làm tương tự với `btnTacGia` để mở màn hình tên là `Screen2`.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/bb2e08c1-09e7-4b3e-a4cb-75acb3a62343" />

### Bước 3: Thiết kế & Lập trình Màn hình 2 (`Screen2` - Thông tin tác giả)

1. Trên thanh công cụ phía trên, nhấn **Add Screen...** -> giữ nguyên tên mặc định là `Screen2` -> **OK**.
2. **Phần Designer:**
   * Kéo thả `Label`: Sửa `Text` thành ghi rõ Họ tên, Lớp, Mã sinh viên của bản thân.
   * Kéo thả `Button` (đổi tên thành `btnQuayLai2`): Sửa `Text` thành `"Quay lại trang chủ"`.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/cbfd9885-27d1-401f-94f9-f10185a072b0" />

3. **Phần Blocks:**
   * Bấm `btnQuayLai2` -> kéo `when btnQuayLai2.Click do` -> lắp khối `close screen` (trong mục `Control`).

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/0fca0877-b76e-4698-b18d-bf4c8b7bc30b" />

### Bước 4: Thiết kế & Lập trình Màn hình 3 (`Screen3` - Giải toán)

1. Nhấn **Add Screen...** -> giữ nguyên tên mặc định là `Screen3` -> **OK**.
2. **Phần Designer:**
   * Kéo thả `TextBox` (đổi tên thành `txtChieuDai`): Sửa `Hint` thành `"Nhập chiều dài a"`, tích chọn `NumbersOnly`.
   * Kéo thả `TextBox` (đổi tên thành `txtChieuRong`): Sửa `Hint` thành `"Nhập chiều rộng b"`, tích chọn `NumbersOnly`.
   * Kéo thả `Button` (đổi tên thành `btnTinh`): Sửa `Text` thành `"Tính diện tích"`.
   * Kéo thả `Label` (đổi tên thành `lblKetQua`): Sửa `Text` thành `"Kết quả sẽ hiển thị ở đây"`.
   * Kéo thả `Button` (đổi tên thành `btnQuayLai3`): Sửa `Text` thành `"Quay lại trang chủ"`.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/fb12c4f4-3e54-46a6-9e76-0103af5de963" />

3. **Phần Blocks:**
   * **Xử lý nút Tính diện tích:**
     * Kéo khối `when btnTinh.Click do`.
     * Kéo khối `set lblKetQua.Text to` lắp vào trong.
     * Vào mục `Text` -> kéo khối `join` gắn vào.
     * Ô trên của `join`: gắn khối chuỗi chữ `"Diện tích là: "`.
     * Ô dưới của `join`: vào mục `Math` -> kéo khối phép nhân `×` gắn vào. Sau đó gắn `txtChieuDai.Text` vào vế trái phép nhân và `txtChieuRong.Text` vào vế phải phép nhân.
   * **Xử lý nút Quay lại:**
     * Kéo khối `when btnQuayLai3.Click do` -> lắp khối `close screen`.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/f1131e48-9a11-42e3-8a6f-d420fe0ccd4b" />

---

## Phần 3: Giải thích kết quả xuất File APK và Mã QR

Trên thanh menu trên cùng của MIT App Inventor, chọn **Build** -> **Android App (.apk)**. Sau vài chục giây, hệ thống trả về 2 lựa chọn:

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/19d466c9-1c86-4333-83d8-95c2a3c243ed" />

1. **File `.apk` (Tải về máy tính):**
   * **Ý nghĩa:** Là gói cài đặt ứng dụng hoàn chỉnh (Android Package Kit) dành riêng cho hệ điều hành Android (tương tự file `.exe` trên Windows).
   * **Công dụng:** Lưu trữ nộp bài cho giảng viên, gửi qua USB/Zalo/Drive cho người khác cài đặt, hoặc cài đặt trực tiếp vào phần mềm giả lập Android trên máy tính để chạy thử.
2. **Mã QR (Hiển thị trên màn hình):**
   * **Ý nghĩa:** Là đường dẫn tải trực tiếp file `.apk` vừa biên dịch từ máy chủ của MIT. Mã này có hiệu lực trong vòng **2 giờ**.
   * **Công dụng:** Dùng camera điện thoại Android (hoặc app MIT AI2 Companion) quét mã để tải và cài đặt thẳng lên điện thoại thật mà không cần dây cáp kết nối với máy tính.

---

## Phần 4: Cài đặt trình giả lập Android trên Ubuntu 22.04.5 (VirtualBox) và chạy APK

Vì đang chạy Ubuntu bên trong máy ảo VirtualBox, giải pháp nhẹ và mượt nhất trên Ubuntu 22.04 là dùng **Waydroid** (chạy Android trực tiếp dưới dạng container).

### Bước 1: Bật tính năng hỗ trợ Wayland trên Ubuntu 22.04 (Nếu đang dùng X11)
Waydroid yêu cầu giao diện Wayland để hiển thị cửa sổ.

1. Mở Terminal (`Ctrl + Alt + T`), gõ lệnh kiểm tra:
   ```bash
   echo $XDG_SESSION_TYPE
   ```
2. Nếu kết quả hiện `wayland` thì bỏ qua bước này. Nếu hiện `x11`:
   * Mở file cấu hình GDM3:
     ```bash
     sudo nano /etc/gdm3/custom.conf
     ```
   * Tìm dòng `#WaylandEnable=false`, xóa dấu `#` và sửa thành `WaylandEnable=true`.
   * Nhấn `Ctrl + O` -> `Enter` để lưu, `Ctrl + X` để thoát. Sau đó khởi động lại máy ảo Ubuntu.

### Bước 2: Cài đặt Waydroid trên Ubuntu 22.04.5
Mở Terminal và chạy lần lượt các lệnh sau:
```bash
sudo apt update
sudo apt install curl ca-certificates -y
curl -s https://repo.waydro.id | sudo bash
sudo apt install waydroid -y
```

Khởi tạo hệ điều hành Android cho Waydroid (tải bản Android chuẩn không kèm Google Apps cho nhẹ):
```bash
sudo waydroid init
```
*(Chờ quá trình tải image hoàn tất, dung lượng khoảng 600MB - 800MB).*

> **Lưu ý khắc phục lỗi màn hình đen trên VirtualBox:**  
> Nếu khi mở Waydroid bị màn hình đen do không tương thích đồ họa 3D của máy ảo, thêm 2 dòng cấu hình render phần mềm vào `/var/lib/waydroid/waydroid.cfg` dưới mục `[properties]`:
> ```ini
> ro.hardware.gralloc=default
> ro.hardware.egl=swiftshader
> ```
> Sau đó chạy `sudo waydroid init -f` và khởi động lại dịch vụ.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/95723e30-3301-4da0-9e40-cc10e0c468ff" />

### Bước 3: Khởi động giả lập và cài file `.apk`
1. Khởi động dịch vụ nền và mở giao diện Android:
   ```bash
   sudo systemctl start waydroid-container
   waydroid show-full-ui
   ```
2. Mở một tab Terminal mới, dùng lệnh sau để cài trực tiếp file `.apk` đã tải ở Phần 3 vào giả lập:
   ```bash
   waydroid app install ~/Downloads/TinhDienTichHCN.apk
   ```
   *(Thay `TinhDienTichHCN.apk` bằng đúng tên file trong thư mục Downloads).*
3. Quay lại cửa sổ Waydroid, vuốt từ dưới lên để mở danh sách ứng dụng, bấm vào biểu tượng app vừa cài để chạy.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/ec8f3d3f-cb17-4ce3-b7ef-68097d1926c7" />

---

## Phần 5: Cài đặt trên điện thoại thật Android & Đánh giá kết quả

### Bước 1: Cài đặt trên điện thoại thật
1. Dùng điện thoại Android thật, mở ứng dụng quét mã QR (Camera mặc định hoặc Zalo) quét mã QR ở Phần 3 (hoặc gửi file `.apk` từ máy tính qua điện thoại rồi bấm mở).
2. Điện thoại sẽ hiện cảnh báo bảo mật -> chọn **Vẫn tải xuống** -> mở file vừa tải -> chọn **Cài đặt** (cấp quyền cài đặt từ nguồn không xác định nếu được hỏi).

<img width="393" height="851" alt="image" src="https://github.com/user-attachments/assets/03ee09ac-932c-4842-a9a2-888a21acc8ae" />

### Bước 2: Tương tác giao diện và kiểm thử (Nhận kết quả)
Thực hiện lần lượt các thao tác trên điện thoại thật:
1. Mở app -> Màn hình 1 hiện đề bài và 2 nút.
2. Bấm nút **Thông tin tác giả** -> Kiểm tra thông tin cá nhân -> Bấm **Quay lại**.
3. Bấm nút **Giải toán** -> Nhập chiều dài `a = 5`, chiều rộng `b = 4` -> Bấm **Tính diện tích** -> Màn hình hiển thị `"Diện tích là: 20"`.

> *Giao diện chính của ứng dụng trên điện thoại thật.*
<img width="401" height="870" alt="image" src="https://github.com/user-attachments/assets/832c1c57-f888-4209-8e77-83028f3544e9" />


> *Thông tin tác giả của ứng dụng trên điện thoại thật.*
<img width="380" height="824" alt="image" src="https://github.com/user-attachments/assets/5d0bc64a-666c-495f-9858-f648d519c8e9" />


> *Màn hình đã tính ra kết quả 20 của ứng dụng trên điện thoại thật.*
<img width="382" height="829" alt="image" src="https://github.com/user-attachments/assets/d56727ab-427c-4625-b67c-797d96cff59a" />

### Bước 3: Đánh giá kết quả
* **Về giao diện:** Các nút bấm hiển thị rõ ràng, chuyển đổi giữa 3 màn hình mượt mà, không bị lỗi đứng ứng dụng.
* **Về chức năng:** Nhập liệu chỉ cho phép nhập số, phép tính thực hiện chính xác tuyệt đối với các số nguyên và số thập phân.
* **Hạn chế cần khắc phục:** Nếu người dùng để trống ô nhập liệu mà bấm nút "Tính diện tích" ngay thì app sẽ báo lỗi phép toán. 
* **Hướng phát triển:** Thêm khối lệnh điều kiện `if is empty` để kiểm tra và hiển thị thông báo (`Notifier`) nhắc người dùng nhập đủ số trước khi thực hiện phép tính.
