# HoloImage – Không gian trình chiếu 3D tương tác chạm

**HoloImage** chiếu hình ảnh 3D lơ lửng lên một tấm lưới hologram trong suốt và cho phép người dùng **thao tác trực tiếp bằng tay trong không khí**, như đang chạm vào một màn hình cảm ứng vô hình. Hệ thống kết hợp máy chiếu với camera điện thoại để nhận diện cử chỉ bàn tay theo thời gian thực.

Dự án được thực hiện trong tiểu luận học phần **PSYC2801**, vận dụng **phương pháp đối tượng tiêu điểm** để tạo ý tưởng.

![Mô hình thử nghiệm HoloImage](docs/images/mo-hinh-thu-nghiem.jpg)

---

## Tính năng của bản demo

Bản demo trong repo (`index.html`) là phần phần mềm của hệ thống: nhận diện bàn tay qua camera và điều khiển mô hình não bộ 3D.

| Cử chỉ | Tác dụng |
|---|---|
| ✌️ Chụm ngón cái + ngón trỏ (1 tay), rồi di chuyển | Xoay mô hình |
| 🤲 Chụm cả 2 tay, kéo ra / thu vào | Phóng to / thu nhỏ |
| ☝️ Chỉ ngón trỏ vào một vùng não | Hiện tên và chức năng vùng não đó |
| 🖐️ Xòe bàn tay, giữ khoảng 1 giây | Đặt lại mô hình |
| 🖱️ Không có camera | Kéo chuột để xoay, cuộn chuột để phóng to |

Mô hình não được chia thành 6 vùng, mỗi vùng một màu: thùy trán, thùy đỉnh, thùy thái dương, thùy chẩm, tiểu não và thân não.

Màn hình demo còn có:
- khung xem camera, vẽ 21 điểm mốc của mỗi bàn tay;
- bảng trạng thái hiển thị số tay, cử chỉ, góc xoay, tỷ lệ và FPS;
- nhật ký ghi lại các cử chỉ theo thời gian;
- ô chọn camera, để dùng webcam hoặc camera điện thoại (qua DroidCam, Iriun…).

## Công nghệ sử dụng

- [Three.js](https://threejs.org/): dựng và hiển thị mô hình 3D trên trình duyệt (WebGL)
- [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker): nhận diện 21 điểm mốc trên mỗi bàn tay theo thời gian thực
- HTML, CSS và JavaScript thuần; không cần cài đặt hay build

## Cách chạy

### Cách 1: VS Code + Live Server (khuyên dùng)
1. Tải repo về (`Code` → `Download ZIP`, hoặc `git clone`).
2. Mở thư mục bằng VS Code và cài tiện ích **Live Server**.
3. Chuột phải vào `index.html` → **Open with Live Server**.
4. Bấm **Allow** khi trình duyệt hỏi quyền truy cập camera.

### Cách 2: Python
```bash
python -m http.server 8000
```
Sau đó mở `http://localhost:8000` trên trình duyệt.

### Cách 3: Chạy online bằng GitHub Pages
Vào **Settings → Pages**, mục *Source* chọn nhánh `main` và thư mục `/ (root)`, rồi bấm **Save**. Sau khoảng 1 phút, demo sẽ chạy tại `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

> **Lưu ý:** máy cần có kết nối internet để tải thư viện Three.js và MediaPipe từ CDN. Nên dùng Chrome hoặc Edge. Camera chỉ hoạt động khi trang chạy qua `localhost` hoặc `https`.

## Cấu tạo hệ thống

![Sơ đồ cấu tạo và nguyên lý hoạt động](docs/images/so-do-he-thong.png)

1. **Khối hiển thị:** máy chiếu chiếu hình lên lưới hologram trong suốt, đặt trước phông vải đen, tạo cảm giác ảnh 3D lơ lửng trong không khí.
2. **Khối cảm ứng:** camera điện thoại theo dõi bàn tay trong vùng phía trước lưới, tạo thành một "màn hình cảm ứng tàng hình".
3. **Khối xử lý:** laptop nhận tọa độ bàn tay, nhận diện cử chỉ, dựng lại cảnh 3D rồi gửi hình qua HDMI sang máy chiếu.

### Vật liệu chế tạo
Ống và co nối PVC, lưới hologram, vải đen làm phông nền, dây rút, kẹp, máy chiếu, laptop, điện thoại và giá đỡ ba chân.

## Hình ảnh quá trình thực hiện

| | |
|---|---|
| ![Vật liệu](docs/images/vat-lieu.jpg) | ![Căng lưới](docs/images/cang-luoi-hologram.jpg) |
| Vật liệu chế tạo | Căng lưới hologram lên khung PVC |
| ![Dựng khung](docs/images/dung-khung.jpg) | ![Căn chỉnh camera](docs/images/can-chinh-camera.jpg) |
| Dựng khung, bố trí thiết bị | Căn chỉnh camera điện thoại |
| ![Lập trình](docs/images/lap-trinh.jpg) | ![Thử nghiệm](docs/images/thu-nghiem.jpg) |
| Lập trình nhận diện cử chỉ | Thử nghiệm thao tác bằng tay |

## Cấu trúc thư mục

```
├── index.html          # Toàn bộ mã nguồn demo (HTML + CSS + JS)
├── README.md
├── LICENSE
└── docs/images/        # Sơ đồ và hình ảnh quá trình thực hiện
```

## Tùy chỉnh

Các thông số nằm trong đối tượng `CONFIG` ở đầu phần `<script>` của file `index.html`:

```js
const CONFIG = {
  PINCH_ON: 0.32,       // độ nhạy khi bắt đầu chụm tay
  PINCH_OFF: 0.45,      // ngưỡng nhả tay
  ROT_SPEED_X: 3.2,     // tốc độ xoay
  ROT_SPEED_Y: 4.5,
  RESET_HOLD_MS: 1200,  // thời gian giữ xòe tay để đặt lại
  ...
};
```

Tên, màu và chức năng của các vùng não nằm trong mảng `REGIONS`.

## Hướng phát triển

- Cải thiện độ sáng của ảnh khi phòng có nhiều ánh sáng
- Thêm phản hồi xúc giác (ví dụ quạt gió nhỏ, rung) để tạo cảm giác chạm thật
- Mở rộng thành một phòng tương tác 3D dùng nhiều máy chiếu và nhiều camera
- Cho phép nạp các mô hình 3D khác: phân tử, hình học không gian, hiện vật bảo tàng

## Tác giả

**Hứa Ngọc Bảo Khanh** – Trường Đại học Sư phạm Thành phố Hồ Chí Minh

## Giấy phép

Phát hành theo giấy phép [MIT](LICENSE).
