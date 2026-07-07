Hệ Thống Cưa Bay Liên Tục (Flying Saw / Flying Cut-off System)

> **Đồ án Tốt nghiệp - Chuyên ngành Kỹ thuật Cơ điện tử**
> 
> **Tác giả:** Phạm Hữu Phúc & Trương Thành Đạt

## 🎥 Video Demo

https://www.youtube.com/watch?v=AfNd37wKAgI

## 📖 1. Tổng Quan Dự Án

Hệ thống "Cưa bay" (Flying Saw / Flying Shear) là một giải pháp tự động hóa đồng bộ cao, được sử dụng rộng rãi trong các dây chuyền sản xuất vật liệu liên tục (như sản xuất ống thép, tôn lợp, máng cáp). Chức năng cốt lõi của hệ thống là đồng bộ vận tốc của cụm bàn cắt sao cho bằng với vận tốc của vật liệu đang di chuyển, thực hiện thao tác cắt chính xác và quay về vị trí ban đầu mà không làm gián đoạn hay dừng dây chuyền.

Dự án này tập trung nghiên cứu, thiết kế cơ khí và xây dựng giải pháp điều khiển đồng bộ (Encoder-Based PLC Motion Control) sử dụng hệ sinh thái tự động hóa của Siemens.

## 🛠️ 2. Cấu Trúc Phần Cứng & Phần Mềm

### Thiết bị phần cứng

*   **Bộ điều khiển trung tâm (PLC):** Siemens SIMATIC S7-1200 G2 CPU 1214C DC/DC/DC.
*   **Trục chuyển động cắt (Flying Carriage):** 
    *   Động cơ Servo SIMOTICS S-1FL2 (0.4 kW, 3000 rpm) kết hợp với bộ điều khiển SINAMICS S200.
    *   Dẫn động bằng hệ thống Vít me - Đai ốc bi và thanh trượt tuyến tính.
*   **Trục cấp phôi (Conveyor):** 
    *   Động cơ bước vòng kín (Closed-loop Stepper) 42BH250-48B-H kết hợp Driver HB808C.
*   **Cơ cấu cắt (Mô phỏng):** Xilanh khí nén tác động kép AIRTAC TN10 điều khiển qua van điện từ 5/2.
*   **Cảm biến:** Rotary Encoder tương đối HN3806-AB-600F (đo chiều dài phôi), cảm biến từ hành trình xilanh, công tắc hành trình LX19-001.
*   **Giao diện giám sát (HMI):** Siemens SIMATIC HMI MTP700 Basic.

### Phần mềm và Công nghệ

*   **Lập trình điều khiển:** TIA Portal V21 (Sử dụng các ngôn ngữ LAD, FBD, SCL).
*   **Truyền thông:** Mạng công nghiệp PROFINET.
*   **Thiết kế cơ khí:** SOLIDWORKS (Dựng hình 3D), AutoCAD 2027 (Bản vẽ 2D).
*   **Tập lệnh Motion Control:** Khai báo trục công nghệ (Technology Object), sử dụng MC_Power, MC_Home, MC_MoveVelocity, MC_MoveAbsolute.

## ⚙️ 3. Thuật Toán Điều Khiển Cốt Lõi

Thay vì sử dụng hàm Cam điện tử (ECAM) tích hợp sẵn trong các Drive độc lập, dự án này xử lý bài toán đồng bộ trực tiếp trên bộ điều khiển PLC:

1.  **Đo lường thời gian thực:** PLC đọc xung tốc độ cao từ Encoder gắn trên băng tải phôi để tính toán chính xác chiều dài vật liệu đã đi qua.
2.  **Pha bám đuổi (Tracking & Sync):** Khi chiều dài phôi tiến gần đến thông số cắt được cài đặt, PLC xuất lệnh qua mạng PROFINET để Servo tăng tốc cụm bàn cắt.
3.  **Pha cắt (Cutting):** Khi bàn cắt đạt vận tốc tuyến tính bằng với vận tốc phôi, cơ cấu xilanh khí nén được kích hoạt để dập xuống cắt/đánh dấu sản phẩm.
4.  **Pha hoàn gốc (Return):** Sau khoảng thời gian cắt định sẵn, xilanh rút về, động cơ Servo giảm tốc và sử dụng lệnh `MC_MoveAbsolute` để đưa cụm bàn cắt về vị trí Home, sẵn sàng cho chu kỳ tiếp theo.

## 📈 4. Kết Quả Đạt Được

*   Thiết kế, gia công và lắp ráp thành công mô hình vật lý hoạt động ổn định.
*   Giao diện HMI trực quan cho phép giám sát thông số thời gian thực: tốc độ băng tải, tọa độ Servo, độ dài đo được, số lượng sản phẩm.
*   Thực hiện kiểm thử thực tế với các mốc chiều dài 50mm, 100mm, và 150mm.
*   Hệ thống đạt tỷ lệ cắt thành công **86% - 88%** nằm trong phạm vi dung sai cho phép **±2 mm** khi phôi đang di chuyển liên tục.
*   Được hội đồng bảo vệ đánh giá xuất sắc với số điểm **9.0 (Điểm A)**, minh chứng cho kỹ năng lập trình PLC nâng cao và tích hợp hệ thống phần cứng.

<img width="1565" height="852" alt="image" src="https://github.com/user-attachments/assets/30d229a6-6b65-4c15-9792-444dcd98b224" />
<img width="1230" height="738" alt="image" src="https://github.com/user-attachments/assets/9be71f90-81b0-48d9-b619-9b2c9c33bb0e" />
<img width="622" height="665" alt="image" src="https://github.com/user-attachments/assets/c8a9304e-65b0-41b6-9b53-620d75605928" />
<img width="1135" height="873" alt="image" src="https://github.com/user-attachments/assets/6a36735e-96eb-4d1f-91f0-f1e77ef5efad" />


