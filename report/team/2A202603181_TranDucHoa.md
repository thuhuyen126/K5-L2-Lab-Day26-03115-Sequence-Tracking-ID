# Báo cáo cá nhân — Trần Đức Hòa – 2A202603181

## 1. Thông tin thành viên

- Họ tên: Trần Đức Hòa
- MSSV: 2A202603181
- Email: hoa06090204@gmail.com
- STT trong nhóm: 2
- Nhóm: 03115
- Lớp: L2A
- Khúc phụ trách: Frame 12–24
- Vai trò trong nhóm: Quản lý sổ ID, gán nhãn và kiểm tra chất lượng (QC).

## 2. Phần việc phụ trách

- Gán nhãn Cuboid 3D trên dữ liệu LiDAR kết hợp ảnh camera.
- Thực hiện Sequence Tracking cho các vật thể trong khúc phụ trách.
- Quản lý Global ID và đồng bộ ID giữa hai thành viên.
- Kiểm chéo, sửa lỗi và hỗ trợ tích hợp dữ liệu nhóm.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đối chiếu các tiêu chí gán nhãn về lớp, vị trí, kích thước và hướng Cuboid để thống nhất guideline giữa hai thành viên.
- **Phase 1 (cuboid):** Gán nhãn các vật thể thuộc phạm vi frame 12–24, kiểm tra vị trí, kích thước, hướng và thuộc tính của Cuboid.
- **Kiểm chéo & sửa lỗi:** Phối hợp kiểm tra và xử lý Cuboid Cyclist bị lệch tại frame 10; hiệu chỉnh ID của Car (gid 14) và Pedestrian (gid 15, 16).
- **Phase 2 (tracking & `gid`):** Liên kết các Cuboid thành Track, đồng bộ Global ID tại frame gối 12, kiểm tra tính nhất quán của ID xuyên suốt sequence và tổng hợp sổ `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân:
  - `nop_bai/p1/goc/2.json`
  - `nop_bai/p2/goc/2.json`
- Bản sau sửa:
  - `nop_bai/p1/2.json`
  - `nop_bai/p2/2.json`
- Kết quả tích hợp nhóm:
  - `nop_bai/p1/nhom.json`
  - `nop_bai/p2/nhom.json`
- Tài liệu phối hợp và QC:
  - `QUYET_DINH.md`
  - `SO_ID.csv`
  - `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Hoàn thành các công việc được phân công, phối hợp kiểm chéo và xử lý lỗi trong quá trình gán nhãn và tracking.

Qua bài lab, tôi hiểu rõ hơn tầm quan trọng của tính nhất quán về vị trí, kích thước, hướng Cuboid và Global ID giữa các frame. Việc thống nhất ID tại frame gối giúp hạn chế ID Switch và bảo đảm tính liên tục của Track khi tích hợp dữ liệu từ nhiều annotator.

Cần cải thiện khả năng nhận dạng vật thể bị che khuất, kiểm tra hướng Cuboid và phát hiện lỗi tracking để nâng cao chất lượng dữ liệu đầu ra.