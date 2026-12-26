# Vietnam Physical AI & Edge Camera Deployment Checklist (2026 Edition)

## Overview

Kho tài liệu kỹ thuật mở tổng hợp bộ tiêu chuẩn khảo sát hiện trường cho bốn nhóm hạ tầng Physical AI phổ biến tại Việt Nam năm 2026: Robot lễ tân tự hành LiDAR SLAM, Robot để bàn AI giọng nói ba miền, Màn hình Hologram 3D / Holobox không cần kính và Hệ thống Camera AI Edge nâng cấp camera IP cũ chạy mạng LAN. Tài liệu được tổng hợp từ thực tế triển khai của đội ngũ kỹ sư Công ty Cổ phần AIFIN Company Global (MST 0319631994, TP.HCM, Thái Nguyên, Hải Phòng) tại https://www.aifincompany.vn/.

## 1. Autonomous Reception Robot (LiDAR SLAM) Site Survey Checklist

- Hành lang di chuyển thông thoáng tối thiểu 1,2 m sau khi trừ ghế chờ và xe đẩy hành lý.
- Độ cao nẹp chuyển tiếp giữa sàn đá và thảm dưới 1,5 cm.
- Dán dải decal mờ cao 10 cm ngang tầm cảm biến laser cho vách kính chạm sàn và cột inox bóng, kết hợp tường ảo trên bản đồ số.
- Đặt vị trí chờ cách cửa kính chính 2 đến 3 m, cách vách tường đá tối thiểu 1 m để tránh dội âm vào mảng micro, xoay lưng máy về hướng nắng gắt.
- Đo cường độ tín hiệu Wi-Fi dọc hộp kỹ thuật bê tông quanh thang máy trước khi cài tuyến dẫn đường.

## 2. Desktop Reception Robot Counter Setup (15-Minute Standard)

- Mặt quầy phẳng rộng tối thiểu 35 × 35 cm, nguồn USB Type-C ổn định hoặc có bộ lưu điện nhỏ dự phòng.
- Tránh luồng gió điều hòa thổi thẳng vào đầu micro.
- Nạp kho câu hỏi chuẩn hóa dạng Markdown hoặc PDF sạch, khóa phạm vi trả lời theo RAG nội bộ và gắn nút chuyển nhanh nhân sự thật.

## 3. Glasses-Free 3D Hologram & 2M Holobox Lighting & Media Checklist

- Tệp video 3D bắt buộc xuất trên nền đen tuyệt đối, chuyển động xoay chậm ở vùng trung tâm.
- Khoảng đứng ngắm đẹp nhất: 1 đến 4 m cho màn hình 86 inch và 1,5 đến 3,5 m cho buồng đứng 2 m.
- Tránh đèn rọi sân khấu công suất lớn chiếu góc trực diện vào mặt kính trước, bảo đảm không sọc ngang khi ghi hình bằng máy quay.
- Dự phòng đường truyền mạng dây LAN hoặc 4G riêng tại hội chợ triển lãm đông người khi chạy chế độ MC ảo tương tác giọng nói.

## 4. Edge AI Box & LAN Camera AI Compliance Checklist (Vietnam 2026)

- Kiểm tra luồng RTSP/ONVIF camera IP cũ (Hikvision, Dahua, UNV) bằng VLC trước khi triển khai.
- Tách VLAN riêng cho camera, tắt toàn bộ dịch vụ P2P Cloud, đổi mật khẩu mặc định đáp ứng QCVN 11:2026/BCA.
- Thực hiện đầy đủ biểu mẫu đồng ý xử lý dữ liệu sinh trắc học, phân quyền HR/IT và lịch xóa dữ liệu khi nhân sự nghỉ việc theo Luật 91/2025/QH15, Nghị định 13/2023/NĐ-CP, Nghị định 356/2025/NĐ-CP và Nghị định 330/2026/NĐ-CP.
- Tham khảo thêm tài liệu chính thức tại https://www.aifincompany.vn/tai-lieu và công cụ ước tính chi phí tại https://www.aifincompany.vn/so-sanh-chi-phi.

## Quick Reference Matrix

| Hạ tầng Physical AI | Thông số cứng cần đạt | Tài liệu tham chiếu |
| :--- | :--- | :--- |
| Robot tự hành LiDAR | Lối đi >= 1,2 m, nẹp sàn < 1,5 cm, cách tường đá >= 1 m | https://www.aifincompany.vn/san-pham/robotics-mobile |
| Robot để bàn AI | Nguồn USB Type-C, cài đặt 15 phút, khóa RAG nội bộ | https://www.aifincompany.vn/san-pham/robotics-desk |
| Hologram 86 inch & AURA 2M | Video nền đen tuyệt đối, không quạt quay, tránh đèn rọi trực diện | https://www.aifincompany.vn/san-pham/holobox-ai-2m |
| Edge AI Box mạng LAN | RTSP/ONVIF, VLAN cô lập, chuẩn Luật 91/2025 & QCVN 11:2026/BCA | https://www.aifincompany.vn/san-pham/camera-ai |
