# Báo cáo cá nhân — Vũ Thị Thu Huyền – 2A202603115

## 1. Thông tin thành viên

- Họ tên: Vũ Thị Thu Huyền
- MSSV: 2A202603115
- Email: 26ai.huyenvtt@vinuni.edu.vn
- STT trong nhóm: 1
- Nhóm: 03115
- Lớp: L2A
- Khúc phụ trách: Frame 0–12
- Vai trò trong nhóm: Trưởng nhóm, quản lý guideline và tích hợp dữ liệu.

## 2. Phần việc phụ trách

- Phân chia công việc và điều phối tiến độ nhóm.
- Thống nhất guideline và quy tắc gán nhãn.
- Gán Cuboid 3D trên dữ liệu LiDAR kết hợp ảnh camera.
- Thực hiện Sequence Tracking và phối hợp đồng bộ Global ID.
- Kiểm chéo, sửa lỗi và tích hợp kết quả của hai thành viên.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Phối hợp thống nhất quy tắc gán nhãn, phạm vi vật thể, kích thước và hướng Cuboid giữa hai thành viên.
- **Phase 1 (cuboid):** Gán nhãn các vật thể thuộc phạm vi frame 0–12, kiểm tra vị trí, kích thước và thuộc tính Cuboid.
- **Kiểm chéo & sửa lỗi:** Phối hợp xử lý Cuboid Cyclist bị lệch tại frame 10 và kiểm tra tính nhất quán của Car (gid 14), Pedestrian (gid 15, 16).
- **Phase 2 (tracking & `gid`):** Liên kết các Cuboid thành Track, cấp Global ID cho vật thể thuộc khúc phụ trách và phối hợp đồng bộ ID tại frame gối 12.
- **Tích hợp dữ liệu:** Phối hợp ghép kết quả Phase 1, Phase 2 và hoàn thiện tài liệu nhóm.

## 4. Bằng chứng

- Bản gốc cá nhân:
  - `nop_bai/p1/goc/1.json`
  - `nop_bai/p2/goc/1.json`
- Bản sau sửa:
  - `nop_bai/p1/1.json`
  - `nop_bai/p2/1.json`
- Kết quả tích hợp nhóm:
  - `nop_bai/p1/nhom.json`
  - `nop_bai/p2/nhom.json`
- Tài liệu phối hợp:
  - `TEAM.md`
  - `QUYET_DINH.md`
  - `SO_ID.csv`
  - `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Qua bài lab, tôi hiểu rõ hơn quy trình gán nhãn Cuboid 3D, Sequence Tracking và quản lý Global ID khi nhiều annotator cùng thực hiện.

Việc thống nhất guideline và kiểm chéo tại frame gối giúp giảm sai lệch giữa các thành viên, hạn chế ID Switch và nâng cao tính nhất quán của dữ liệu nhóm.

Cần cải thiện khả năng xử lý vật thể bị che khuất, kiểm tra tính liên tục của Track và phát hiện sớm các lỗi gán nhãn trước khi tích hợp dữ liệu.