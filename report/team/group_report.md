# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: 03115
- Lớp: L2A
- Số thành viên: 2
- Thành viên:
  - Vũ Thị Thu Huyền – 2A202603115 – Frame 0–12.
  - Trần Đức Hòa – 2A202603181 – Frame 12–24.
- Chi tiết phân công: xem [TEAM.md](../../TEAM.md).

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm phân chia 25 frame thành hai khúc, sử dụng frame 12 làm frame gối để thống nhất kết quả gán nhãn và Global ID.

Các quy ước đã thống nhất trong `QUYET_DINH.md`:

- Không gán xe Bus vì không thuộc danh sách lớp của bài lab.
- Không gán vật thể chỉ xuất hiện trên LiDAR mà không nhìn thấy trên ảnh camera.
- Bảo đảm tính nhất quán về lớp, vị trí, kích thước và hướng Cuboid.
- Đồng bộ `gid` giữa hai khúc frame.

Quy trình thực hiện:

Gán Cuboid → Kiểm chéo → Sửa lỗi → Ghép Phase 1 → Tracking → Đồng bộ gid → Kiểm tra và ghép Phase 2.

Số điểm bất đồng riêng trong buổi hiệu chỉnh frame 0 và 12 chưa được thống kê.

## 3. Số liệu bất đồng trước và sau xử lý

Theo biên bản `KIEM_CHEO.md`, nhóm ghi nhận 4 lỗi và đã xử lý cả 4 lỗi.

| Phase | Số lỗi ghi nhận khi kiểm chéo | Số lỗi chưa xử lý trong biên bản | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 | 1 | 0 | Cuboid lệch vị trí |
| Phase 2 | 3 | 0 | Sai và thiếu nhất quán gid |
| **Tổng** | **4** | **0** | **Global ID** |

Số liệu trên được tổng hợp từ biên bản kiểm chéo, chưa đối chiếu với `khac_biet_p1.csv` và `khac_biet_p2.csv`.

## 4. Ba ca khó nhất

### Ca 1 – Cyclist tại frame 10

- Vấn đề: Cuboid bị lệch so với vị trí vật thể.
- Cách xử lý: Kiểm tra lại point cloud kết hợp ảnh camera và điều chỉnh vị trí Cuboid.
- Kết quả: Đã sửa.

### Ca 2 – Car, gid 14

- Phạm vi: Frame 0–24.
- Vấn đề: ID chưa nhất quán giữa các đoạn xuất hiện của vật thể.
- Cách xử lý: Đối chiếu vật thể giữa các frame và hiệu chỉnh gid.
- Kết quả: Đã sửa.

### Ca 3 – Pedestrian, gid 15 và 16

- Phạm vi: Frame 15–24.
- Vấn đề: Sai gid của hai vật thể người đi bộ.
- Cách xử lý: Kiểm tra lại quá trình tracking và điều chỉnh ID tương ứng với từng vật thể.
- Kết quả: Đã sửa.

## 5. Tổng hợp đóng góp

| Thành viên | Đóng góp |
|---|---|
| Vũ Thị Thu Huyền | Quản lý guideline, gán Cuboid và Tracking frame 0–12, phối hợp tích hợp dữ liệu và kiểm chéo. |
| Trần Đức Hòa | Gán Cuboid và Tracking frame 12–24, quản lý Global ID, kiểm tra QC, sửa lỗi và hỗ trợ tích hợp dữ liệu. |

Chi tiết đóng góp và bằng chứng được lưu trong `TEAM.md`, `nop_bai/` và các báo cáo cá nhân tại `report/team/`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Thống nhất cách cấp Global ID ngay từ đầu Phase 2.
- Bổ sung quy tắc nhận dạng vật thể khi bị che khuất hoặc xuất hiện trở lại.
- Kiểm tra kỹ vị trí, kích thước và hướng Cuboid trước khi thực hiện Tracking.
- Kiểm chéo các frame liền kề, đặc biệt tại frame gối.
- Sử dụng script QC để phát hiện ID trùng, thiếu ID và thay đổi kích thước bất thường.
- Lưu kết quả kiểm tra trước và sau sửa để đánh giá chất lượng dữ liệu khách quan.

## 7. Kết luận

Nhóm đã thực hiện hai giai đoạn gán Cuboid 3D và Sequence Tracking, tích hợp kết quả thành dữ liệu chung, đồng thời ghi nhận và xử lý các lỗi phát hiện trong quá trình kiểm chéo.

Qua bài lab, nhóm hiểu rõ hơn vai trò của guideline, Global ID và quy trình QC trong việc bảo đảm chất lượng dữ liệu 3D khi nhiều annotator cùng thực hiện.
