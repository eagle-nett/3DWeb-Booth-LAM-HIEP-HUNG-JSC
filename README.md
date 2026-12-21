# LHH Virtual Expo – HawaExpo 2027

**Trải nghiệm gian hàng triển lãm 3D tương tác | Lâm Hiệp Hưng**

LHH Virtual Expo là dự án mô phỏng gian hàng triển lãm 3D tương tác dành cho **Công ty Lâm Hiệp Hưng** tại **HawaExpo 2027**.

<img width="1911" height="943" alt="image" src="https://github.com/user-attachments/assets/a419fc49-ab49-4507-a2ad-323cdea65da1" />

Dự án mang đến trải nghiệm tham quan triển lãm trực tuyến, cho phép khách hàng khám phá không gian trưng bày, tìm hiểu các bộ sưu tập nội thất, tương tác trực tiếp với mô hình sản phẩm 3D và tạo danh sách yêu cầu báo giá (RFQ) ngay trên trình duyệt.

Website được phát triển theo hướng tương thích với cả máy tính và thiết bị di động, không yêu cầu người dùng cài đặt thêm phần mềm.

---

## 1. Tổng quan dự án

LHH Virtual Expo chuyển đổi hình thức trưng bày sản phẩm truyền thống thành một không gian triển lãm kỹ thuật số có khả năng tương tác.

Thay vì chỉ xem hình ảnh hoặc danh mục sản phẩm thông thường, khách tham quan có thể chủ động di chuyển trong không gian 3D, khám phá từng khu vực, quan sát sản phẩm từ nhiều góc độ và tìm hiểu thông tin chi tiết.

<img width="1920" height="958" alt="image" src="https://github.com/user-attachments/assets/bb02a747-cabb-4def-bd43-bf036239bbea" />

Dự án hướng đến việc nâng cao trải nghiệm giới thiệu sản phẩm, hỗ trợ hoạt động triển lãm và tạo thêm một kênh tiếp cận khách hàng trực tuyến cho doanh nghiệp.

## 2. Các tính năng chính

### 2.1. Không gian triển lãm 3D tương tác
- Mô phỏng không gian gian hàng triển lãm trong môi trường 3D.
- Điều khiển góc nhìn camera: xoay, phóng to và thu nhỏ.
- Di chuyển và khám phá các khu vực trưng bày.
- Bản đồ thu nhỏ (Mini-map) hỗ trợ định hướng.
- Chế độ tham quan có hướng dẫn (Guided Tour).
- Các nút điều hướng và điều khiển di chuyển trực tiếp trên giao diện.

### 2.2. Danh mục và khám phá sản phẩm 3D
- Danh mục sản phẩm có khả năng lọc theo từng nhóm.
- Tìm kiếm và xem thông tin chi tiết sản phẩm.
- Hiển thị mô hình sản phẩm 3D định dạng GLB/GLTF.
- Tải mô hình 3D theo nhu cầu để hạn chế tải tài nguyên không cần thiết ngay khi khởi động.
- Hiển thị kích thước và thông số sản phẩm.
- Công cụ đo lường trực quan trong không gian 3D.

### 2.3. Tùy chỉnh vật liệu và màu sắc
- Lựa chọn các tùy chọn vật liệu và bề mặt hoàn thiện.
- Hiển thị thay đổi vật liệu trực tiếp trên mô hình 3D đối với sản phẩm được hỗ trợ.
- Sử dụng ShaderMaterial để tạo hiệu ứng hiển thị vật liệu.
- Khôi phục vật liệu ban đầu.

### 2.4. Trải nghiệm quan sát sản phẩm
- Xoay sản phẩm 360°.
- Quan sát mặt dưới sản phẩm.
- Phóng to để xem chi tiết.
- Đặt lại góc nhìn ban đầu.
- Trải nghiệm mô phỏng thử độ phù hợp của một số mẫu ghế với mô hình người có chiều cao 1,80 m.

### 2.5. RFQ – Yêu cầu báo giá
- Thêm sản phẩm vào danh sách yêu cầu báo giá.
- Điều chỉnh số lượng sản phẩm.
- Quản lý các sản phẩm đã lựa chọn.
- Sao chép nội dung báo giá vào clipboard.
- Xuất danh sách sản phẩm ra file CSV.
- In hoặc lưu thông tin yêu cầu báo giá dưới dạng PDF.
- Hiển thị thông tin liên hệ doanh nghiệp trong tài liệu báo giá.

### 2.6. Giao diện tương thích đa thiết bị
- Hỗ trợ giao diện máy tính và thiết bị di động.
- Tối ưu thao tác cảm ứng trên điện thoại.
- Bố cục linh hoạt theo kích thước màn hình.
- Tối ưu khu vực điều hướng, danh mục sản phẩm và bảng yêu cầu báo giá trên thiết bị di động.

<img width="1839" height="426" alt="image" src="https://github.com/user-attachments/assets/c605c038-ec9c-4fad-a352-bc2901e98ae7" />

<img width="1921" height="952" alt="image" src="https://github.com/user-attachments/assets/48affaa7-4521-4db8-9cbe-59e45eaec81e" />

<img width="1930" height="949" alt="image" src="https://github.com/user-attachments/assets/5373c0cc-8fe8-478a-a6b9-7bc0d81ff54b" />


---

## 3. Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| HTML5 | Xây dựng cấu trúc website |
| CSS3 | Thiết kế giao diện và responsive |
| JavaScript ES Modules | Xử lý logic và tương tác |
| Three.js | Xây dựng và hiển thị không gian 3D |
| WebGL | Tăng tốc xử lý đồ họa 3D |
| GLB / GLTF | Định dạng mô hình sản phẩm 3D |
| GLTFLoader | Tải và xử lý mô hình 3D |
| ShaderMaterial | Tùy chỉnh hiệu ứng vật liệu và hiển thị |

**Kiến trúc:** Ứng dụng Frontend chạy trực tiếp trên trình duyệt. Phiên bản hiện tại chưa yêu cầu backend hoặc cơ sở dữ liệu để vận hành các chức năng tham quan và tương tác chính.

---

## 4. Cấu trúc thư mục

```text
LHH-Virtual-Expo/
│
├── index.html
│
├── hero/
│   ├── IND-06-hq3.glb
│   ├── IND-07-hq3.glb
│   ├── IND-09-hq3.glb
│   ├── IND-10-hq3.glb
│   ├── IND-14-hq3.glb
│   ├── IND-26-hq3.glb
│   ├── IND-27-hq3.glb
│   ├── IND-28-hq3.glb
│   ├── IND-29-hq3.glb
│   ├── OUT-03-hq3.glb
│   └── OUT-04-hq3.glb
│
├── loaders/
│   └── GLTFLoader.js
│
├── utils/
│   └── BufferGeometryUtils.js
│
├── LICENSE
│
└── README.md
```

*Lưu ý: Cấu trúc trên thể hiện các thành phần chính của dự án. Giữ nguyên thư mục và đường dẫn tài nguyên để ứng dụng có thể tải mô hình 3D chính xác.*


---

## Thông tin liên hệ

**Đơn vị:** Lâm Hiệp Hưng JSC  |  **Developer:** Dat Lee

**Tên dự án:** LHH Virtual Expo – HawaExpo 2027

**Lĩnh vực:** Triển lãm trực tuyến – Trải nghiệm sản phẩm 3D – Nội ngoại thất

**Hình thức:** Website tương tác 3D trên trình duyệt

---
