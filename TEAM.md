# Team

## Thông tin nhóm

- Tên nhóm: 03115
- Lớp / Level: L2A
- Repo nhóm: `K5-L2-Lab-Day26-03115-Sequence-Tracking-ID`
- Số thành viên: 2

## Thành viên

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | --- | --- | --- | --- | --- |
| 1 | Vũ Thị Thu Huyền | 2A202603115 | 26ai.huyenvtt@vinuni.edu.vn | 0–12 | Trưởng nhóm, quản lý guideline, tích hợp dữ liệu |
| 2 | Trần Đức Hòa | 2A202603181 | hoa06090204@gmail.com | 12–24 | Quản lý sổ ID, QC, kiểm tra kỹ thuật |

Frame 12 là frame gối, cả hai thành viên cùng gán nhãn và đối chiếu kết quả nhằm bảo đảm tính nhất quán về lớp, kích thước, hướng và ID của vật thể.

## Phân công công việc

| Công việc | Huyền | Hòa |
| --- | --- | --- |
| Calibration frame 0 và 12 | Thực hiện | Thực hiện |
| Phase 1 – Cuboid | Frame 0–12 | Frame 12–24 |
| Phase 2 – Tracking | Frame 0–12 | Frame 12–24 |
| Thống nhất guideline | Phụ trách chính | Phối hợp |
| Quản lý Global ID | Phối hợp | Phụ trách chính |
| Ghép dữ liệu | Phụ trách chính | Hỗ trợ |
| Kiểm tra QC | Kiểm chéo | Phụ trách chính |
| Báo cáo nhóm | Tổng hợp | Thống kê kết quả |
| Báo cáo cá nhân | Tự thực hiện | Tự thực hiện |

## Cá nhân

### Vũ Thị Thu Huyền – 2A202603115

- **STT & khúc phụ trách:** STT 1, frame 0–12.
- **Vai trò & phần việc cụ thể:**
  - Điều phối tiến độ và thống nhất guideline.
  - Gán Cuboid 3D và thực hiện Sequence Tracking.
  - Phối hợp đồng bộ Global ID tại frame 12.
  - Tích hợp kết quả Phase 1 và Phase 2.
  - Kiểm chéo dữ liệu và tổng hợp báo cáo nhóm.
- **Bằng chứng cần nộp:**
  - `nop_bai/p1/goc/1.json`
  - `nop_bai/p2/goc/1.json`
  - `SO_ID.csv`
  - `KIEM_CHEO.md`
  - `report/team/2A202603115_VuThiThuHuyen.md`

### Trần Đức Hòa – 2A202603181

- **STT & khúc phụ trách:** STT 2, frame 12–24.
- **Vai trò & phần việc cụ thể:**
  - Gán Cuboid 3D và thực hiện Sequence Tracking.
  - Quản lý sổ Global ID và đồng bộ ID giữa hai khúc.
  - Kiểm tra lớp, kích thước, vị trí và hướng Cuboid.
  - Kiểm tra ID Switch, Duplicate ID, Occlusion và Outside.
  - Thực hiện kiểm tra kỹ thuật bằng script QC.
  - Hỗ trợ ghép dữ liệu và thống kê kết quả.
- **Bằng chứng cần nộp:**
  - `nop_bai/p1/goc/2.json`
  - `nop_bai/p2/goc/2.json`
  - `QUYET_DINH.md`
  - `KIEM_CHEO.md`
  - `report/team/2A202603181_TranDucHoa.md`

## Nguyên tắc phối hợp

- Sử dụng chung dữ liệu nguồn và guideline.
- Thống nhất kết quả gán nhãn tại frame 12 trước khi ghép.
- Một vật thể sử dụng duy nhất một Global ID xuyên suốt chuỗi frame.
- Giữ nguyên bản gốc cá nhân trong thư mục `goc/`.
- Kiểm chéo và xử lý lỗi trước khi chốt dữ liệu nhóm.
- Mỗi thành viên chịu trách nhiệm về chất lượng dữ liệu thuộc phạm vi được giao.