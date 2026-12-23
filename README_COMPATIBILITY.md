# Mức tương thích của FC H743 với từng loại drone & nhiệm vụ

> Tài liệu đi kèm [README_FC_H743_DESIGN.md](README_FC_H743_DESIGN.md).
> Đánh giá dựa trên cấu hình **đầy đủ** của mạch: 2 IMU, baro, OSD AT7456E, microSD + flash, 7 UART (UART4 ⇄ CAN), 10 đầu ra motor/servo + LED, 4 ADC, I2C ngoài, BEC 5V và 9/12V, cổng TELEM cho máy tính nhúng.
>
> Mở bằng **Ctrl + Shift + V** để xem dạng giao diện.
> Phương án bố trí linh kiện và các phiên bản lắp ráp LITE / STANDARD / FULL: [README_LAYOUT.md](README_LAYOUT.md).

**Ký hiệu**
| Ký hiệu | Ý nghĩa |
|---|---|
| ✅ | Phù hợp tốt, dùng ngay |
| 🟡 | Dùng được, cần cấu hình thêm / linh kiện ngoài / có giới hạn |
| ⚠️ | Thử nghiệm, hỗ trợ firmware chưa ổn định |
| ❌ | Không phù hợp / firmware không hỗ trợ |

---

## Mục lục
1. [Tóm tắt nhanh](#1-tóm-tắt-nhanh)
2. [Tài nguyên của mạch](#2-tài-nguyên-của-mạch)
3. [Firmware nào cho loại drone nào](#3-firmware-nào-cho-loại-drone-nào)
4. [Theo loại khung (airframe)](#4-theo-loại-khung-airframe)
   - 4.1 [Multirotor](#41-multirotor)
   - 4.2 [FPV](#42-fpv)
   - 4.3 [Cánh bằng (fixed wing)](#43-cánh-bằng-fixed-wing)
   - 4.4 [VTOL](#44-vtol)
   - 4.5 [Trực thăng & loại khác](#45-trực-thăng--loại-khác)
5. [Theo nhiệm vụ / chức năng](#5-theo-nhiệm-vụ--chức-năng)
6. [Ví dụ phân bổ cổng cho từng cấu hình](#6-ví-dụ-phân-bổ-cổng-cho-từng-cấu-hình)
7. [Giới hạn của mạch](#7-giới-hạn-của-mạch)
8. [Cảm biến/thiết bị ngoài hay dùng](#8-cảm-biếnthiết-bị-ngoài-hay-dùng)

---

## 1. Tóm tắt nhanh

| Nhóm | Mức phù hợp | Firmware khuyên dùng |
|---|---|---|
| FPV freestyle / racing / cinewhoop / long range | ✅ | Betaflight (INAV cho long range có GPS) |
| Multirotor UAV tự hành (quad, hexa, octo) | ✅ | ArduPilot / PX4 |
| Cánh bằng, flying wing, V‑tail | ✅ | INAV / ArduPilot |
| VTOL QuadPlane | ✅ | ArduPilot / PX4 |
| VTOL Tailsitter, Tiltrotor | 🟡 | ArduPilot / PX4 |
| Trực thăng RC | 🟡 | ArduPilot (TradHeli) |
| Rover, tàu, tàu ngầm | 🟡 | ArduPilot (Rover / Sub) |
| Nghiên cứu, swarm, AI với máy tính nhúng | ✅ | ArduPilot / PX4 / firmware tự viết |
| Tiny whoop 1S, micro siêu nhẹ | ❌ | Dùng mạch AIO riêng |
| UAV thương mại nặng, cần dự phòng kép | ❌ | Dùng FC kiểu Pixhawk (triple IMU, nguồn kép) |

---

## 2. Tài nguyên của mạch

Đây là "ngân sách" khi lắp thiết bị cho từng loại drone:

| Tài nguyên | Số lượng | Ghi chú |
|---|---|---|
| Đầu ra motor/servo | **10** (M1–M8 DShot*, S9–S10 PWM) | *M8 chỉ PWM (TIM4_CH4 không có DMA) |
| LED strip | 1 | WS2812 |
| UART | **7** (USART1, 2, 3, 6, UART4*, 7, 8) | *UART4 hoặc CAN, chọn 1 |
| UART có flow control | 1 (USART2) | Dành cho máy tính nhúng |
| CAN | 0–1 | DroneCAN / UAVCAN (ArduPilot, PX4) |
| I2C ngoài | 1 | Compass, airspeed số, rangefinder, LED ngoài |
| ADC | 4 | VBAT, CURR, RSSI, Airspeed/analog |
| PINIO | 2 | Bật/tắt VTX, chuyển camera |
| Lưu trữ | microSD + flash 16 MB | Log, blackbox |
| Nguồn ra | 5V 3A, 9/12V 2A, pad VBAT OUT | Máy tính nhúng dùng BEC ngoài |
| Nguồn vào | **4S–6S** | Buck TPS54360B chịu 60 V; 12V chỉ dùng với 6S |

---

## 3. Firmware nào cho loại drone nào

| Loại phương tiện | Betaflight | INAV | ArduPilot | PX4 | Tự viết |
|---|---|---|---|---|---|
| Multirotor (quad/hexa/octo) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cánh bằng / flying wing | ⚠️ (bản mới có chế độ wing, còn hạn chế) | ✅ | ✅ | ✅ | 🟡 |
| VTOL QuadPlane | ❌ | ⚠️ (mixer profile) | ✅ | ✅ | ❌ (rất khó) |
| Tailsitter / Tiltrotor | ❌ | ❌ | ✅ | ✅ | ❌ |
| Trực thăng | ❌ | ❌ | ✅ | ⚠️ | ❌ |
| Rover / tàu | ❌ | 🟡 | ✅ | ✅ | 🟡 |
| Tàu ngầm (ROV) | ❌ | ❌ | ✅ (ArduSub) | ❌ | ❌ |
| Bay tự động theo waypoint | ❌ | ✅ | ✅ | ✅ | 🟡 |
| Kết nối máy tính nhúng (MAVLink/ROS) | 🟡 (MSP) | 🟡 (MSP/MAVLink cơ bản) | ✅ | ✅ (MAVLink, uXRCE‑DDS ROS 2) | ✅ |

**Gợi ý chọn nhanh:**
- **Bay tay, cảm giác tốt nhất** → Betaflight
- **FPV có GPS, cánh bằng, dễ cấu hình** → INAV
- **Tự hành, VTOL, nhiệm vụ phức tạp, đủ mọi loại khung** → ArduPilot
- **Nghiên cứu, ROS 2, công nghiệp** → PX4
- **Học thuật, thuật toán điều khiển riêng** → firmware tự viết

---

## 4. Theo loại khung (airframe)

### 4.1 Multirotor

| Khung | Đầu ra cần | Đủ? | Đánh giá | Ghi chú |
|---|---|---|---|---|
| Quad X / + / H | 4 | ✅ | ✅ | Còn 6 đầu ra cho gimbal, gripper, camera trigger |
| Hexa (6 motor) | 6 | ✅ | ✅ | M1–M6 DShot, còn 4 cho servo |
| Y6 (3 tay, 6 motor đồng trục) | 6 | ✅ | ✅ | Chỉ ArduPilot/PX4/INAV |
| Octo / X8 đồng trục | 8 | 🟡 | 🟡 | Dời M8 sang kênh có DMA (vd PE5 TIM15_CH1) nếu muốn DShot cả 8 |
| Octo + gimbal 2 trục | 10 | 🟡 | 🟡 | Dùng hết đầu ra; gimbal nên điều khiển qua UART/CAN |
| Coaxial / Single copter | 2–4 + servo | ✅ | 🟡 | Chỉ ArduPilot |
| Heavy lift > 15 kg | – | 🟡 | ⚠️ | Dùng ESC CAN; không có IMU dự phòng 3 bản và nguồn kép |

### 4.2 FPV

| Loại | Kích thước mạch | Đánh giá | Cấu hình gợi ý |
|---|---|---|---|
| Freestyle 5" | 30.5 | ✅ | Betaflight, ESC 4‑in‑1, ELRS, DJI O4/Walksnail hoặc analog |
| Racing 5" | 30.5 | ✅ | Betaflight, analog/HDZero, có thể không hàn SD/CAN/IMU2 cho nhẹ |
| Cinewhoop 2.5–3.5" | 20×20 | 🟡 | Phải làm bản 20×20 rút gọn |
| Long range 7–10" | 30.5 | ✅ | INAV/Betaflight + GPS Rescue, pin 6S Li‑ion/LiPo, VTX 9V |
| Cinelifter (6–8 motor, máy quay lớn) | 30.5 | ✅ | Betaflight/ArduPilot, hexa/octo |
| FPV cánh bằng | wing | ✅ | INAV, OSD analog/digital, RTH |
| Tiny whoop 1S | – | ❌ | Cần mạch AIO FC+ESC ~3 g |
| Toothpick 2–3" siêu nhẹ | – | ⚠️ | Quá nặng/lớn so với nhu cầu |

### 4.3 Cánh bằng (fixed wing)

| Khung | Đầu ra cần | Đánh giá | Ghi chú |
|---|---|---|---|
| Cánh thường (aileron, elevator, rudder, throttle) | 4–5 | ✅ | Còn dư cho flap, đèn, thả hàng |
| Flying wing (2 elevon + motor) | 3 | ✅ | Cấu hình đơn giản nhất |
| V‑tail | 4–5 | ✅ | Mixer có sẵn trong INAV/ArduPilot |
| Cánh 2 động cơ (twin) | 5–6 | ✅ | Có differential thrust |
| Glider có motor | 3–5 | ✅ | Thêm cảm biến airspeed để bay lượn tốt |
| Máy bay mô hình lớn có flap, càng thu | 7–9 | ✅ | Dùng đến S9–S10 |

**Nên có thêm:** cảm biến airspeed (MS4525 I2C / analog qua ADC PC4), GPS + compass, servo BEC riêng (servo **không** lấy 5V từ FC).

### 4.4 VTOL

| Loại | Đầu ra cần | Đánh giá | Firmware | Ghi chú |
|---|---|---|---|---|
| **QuadPlane** (4 motor nâng + 1 motor đẩy + 3–4 servo) | 8–9 | ✅ | ArduPilot, PX4 | Loại VTOL dễ làm nhất, hợp với 10 đầu ra |
| QuadPlane octo (8 motor nâng) | 12+ | ❌ | – | Không đủ đầu ra |
| **Tailsitter** (2 motor + 2 elevon) | 4 | 🟡 | ArduPilot, PX4 | Đầu ra đủ, khó tune |
| **Tiltrotor** (3–4 motor + 2–3 servo nghiêng + mặt lái) | 7–10 | 🟡 | ArduPilot, PX4 | Vừa đủ đầu ra, cần servo nghiêng khỏe và nhanh |
| Tilt‑wing | 6–9 | ⚠️ | ArduPilot | Rất khó, ít tài liệu |

**Lưu ý VTOL:** bắt buộc có airspeed + GPS + compass. Nên dùng 2 IMU (ArduPilot dùng EKF đa lane). Log trên SD rất quan trọng để tune giai đoạn chuyển chế độ (transition).

### 4.5 Trực thăng & loại khác

| Phương tiện | Đánh giá | Firmware | Ghi chú |
|---|---|---|---|
| Trực thăng RC (swashplate 3–4 servo + ESC + đuôi) | 🟡 | ArduPilot TradHeli | Cần servo nhanh, cảm biến RPM |
| Rover / xe tự hành | 🟡 | ArduPilot Rover, PX4 | Mạch ăn dư; dùng tốt với máy tính nhúng (ROS) |
| Tàu / thuyền | 🟡 | ArduPilot Rover (frame boat) | Chống nước cho mạch |
| ROV tàu ngầm | 🟡 | ArduSub | Cần cảm biến áp suất nước (I2C), 6–8 motor |
| Khinh khí cầu (blimp) | ⚠️ | ArduPilot Blimp | Thử nghiệm |
| Antenna tracker | ✅ | ArduPilot AntennaTracker | 2 servo pan/tilt |

---

## 5. Theo nhiệm vụ / chức năng

| Nhiệm vụ | Đánh giá | Cần thêm gì | Dùng tài nguyên nào |
|---|---|---|---|
| **Bay FPV giải trí / quay phim** | ✅ | Camera, VTX, receiver | USART1, USART6, OSD |
| **Bay theo waypoint, khảo sát** | ✅ | GPS+compass, telemetry radio | USART3, I2C1, UART7 |
| **Lập bản đồ / chụp ảnh khảo sát (mapping)** | ✅ | Camera chụp + dây trigger, RTK GPS (tùy chọn) | 1 đầu ra PWM/GPIO trigger, UART cho RTK |
| **Giao hàng / thả hàng** | ✅ | Servo/gripper, (rangefinder) | S9/S10, I2C hoặc UART |
| **Phun thuốc nông nghiệp** | 🟡 | Bơm (ESC/PWM), cảm biến lưu lượng, rangefinder/radar | Đầu ra PWM, UART; khung lớn nên dùng ESC CAN |
| **Kiểm tra công trình / né vật cản** | 🟡 | Máy tính nhúng + camera độ sâu / LiDAR | TELEM1 (USART2), BEC 5V riêng |
| **Bay trong nhà không GPS** | 🟡 | Optical flow + rangefinder (MTF‑01, MicoAir MTF), hoặc VIO trên máy tính nhúng | UART, I2C |
| **Hạ cánh chính xác** | 🟡 | IR‑Lock / ArUco qua máy tính nhúng, rangefinder | I2C / TELEM1 |
| **Tìm kiếm cứu nạn** | ✅ | Camera nhiệt + máy tính nhúng, telemetry tầm xa | TELEM1, TELEM2, USART6 |
| **Swarm / bay bầy đàn** | ✅ | Máy tính nhúng + mạng (WiFi/mesh) hoặc radio | TELEM1, ArduPilot/PX4 |
| **Nghiên cứu điều khiển, AI, ROS 2** | ✅ | Raspberry Pi / Jetson | TELEM1 + USB, firmware tự viết hoặc PX4 uXRCE‑DDS |
| **Gimbal cầm máy quay** | ✅ | Gimbal (SToRM32, SIYI, Gremsy) | UART (MAVLink/SBGC) hoặc 2–3 đầu ra PWM |
| **Mang máy đo khí / cảm biến môi trường** | ✅ | Cảm biến qua I2C/UART, log SD | I2C1, UART dự phòng, microSD |
| **ADS‑B tránh máy bay có người lái** | 🟡 | Module ADS‑B (uAvionix ping) | 1 UART |
| **Bay đua có cảm biến thời gian (lap timer)** | ✅ | Không cần thêm | – |
| **Ứng dụng quân sự / thương mại có chứng nhận** | ❌ | – | Mạch chưa có dự phòng và chứng nhận |

---

## 6. Ví dụ phân bổ cổng cho từng cấu hình

Dùng để kiểm tra "có đủ UART/đầu ra không" trước khi lắp.

### 6.1 FPV long range (INAV/Betaflight)
| Tài nguyên | Thiết bị |
|---|---|
| USART1 | ELRS receiver |
| USART3 + I2C1 | GPS + compass |
| USART6 | DJI O4 / Walksnail (MSP DisplayPort) |
| UART8 RX | ESC telemetry |
| M1–M4 | ESC 4‑in‑1 (bi‑DShot) |
| Còn trống | USART2, UART4, UART7, M5–S10 |

### 6.2 Mapping quad (ArduPilot)
| Tài nguyên | Thiết bị |
|---|---|
| USART1 | Receiver |
| USART3 + I2C1 | GPS RTK + compass |
| UART7 | Telemetry radio 433/915 MHz |
| USART2 (TELEM1) | Raspberry Pi (quản lý ảnh, gửi trực tiếp) |
| M1–M4 | Motor |
| S9 | Camera trigger |
| microSD | Log bay + vị trí chụp ảnh |

### 6.3 VTOL QuadPlane (ArduPilot)
| Tài nguyên | Thiết bị |
|---|---|
| M1–M4 | 4 motor nâng (DShot) |
| M5 | Motor đẩy |
| M6, M7 | Aileron trái/phải |
| M8 | Elevator |
| S9 | Rudder |
| S10 | Thả hàng / camera trigger |
| I2C1 | Compass + airspeed MS4525 |
| USART3 | GPS |
| UART7 | Telemetry |
| USART6 | VTX digital |
| USART1 | Receiver |

> M5–M8 cùng nằm trên TIM4 nên phải chạy **cùng một giao thức**. Servo dùng PWM, vì vậy motor đẩy M5 cũng chạy PWM. Cách này vẫn bình thường: motor đẩy của QuadPlane thường chạy PWM.

### 6.4 Drone nghiên cứu ROS 2 (PX4)
| Tài nguyên | Thiết bị |
|---|---|
| USART2 + RTS/CTS | Jetson Orin / Raspberry Pi 5 (uXRCE‑DDS, 921600 baud) |
| UART4 → CAN | GPS CAN, cảm biến dòng CAN |
| UART7 | Optical flow / rangefinder |
| USART1 | Receiver |
| Nguồn | BEC ngoài 5V/5A lấy từ pad VBAT OUT (Jetson: BEC 12V ngoài); cắt jumper JP_TEL5V |

### 6.5 Cánh bằng FPV (INAV)
| Tài nguyên | Thiết bị |
|---|---|
| M1 | ESC motor |
| M2, M3 | Aileron / elevon |
| M4, M5 | Elevator, rudder (nếu có) |
| ADC PC4 / I2C1 | Airspeed |
| USART3 + I2C1 | GPS + compass |
| AT7456E | Camera analog + OSD |
| UART8 TX | SmartAudio VTX |

---

## 7. Giới hạn của mạch

| Giới hạn | Ảnh hưởng | Cách khắc phục |
|---|---|---|
| Chỉ 10 đầu ra | Không làm được octo‑QuadPlane, octo + nhiều servo | Thêm ESC/servo qua CAN hoặc board mở rộng PWM I2C (PCA9685, chỉ ArduPilot) |
| 1 CAN và trùng chân UART4 | Mất 1 UART khi dùng CAN | Chọn theo từng dự án bằng jumper hàn |
| 2 IMU, không sưởi IMU | Kém dự phòng so với Pixhawk (3 IMU, có sưởi) | Đủ cho đa số dự án, không dùng cho môi trường rất lạnh hoặc cần chứng nhận |
| Không có cảm biến nguồn kép / nguồn dự phòng | Mất nguồn thì rơi | Dùng 2 BEC hoặc power module ngoài |
| Không có Ethernet | Không làm được companion qua Ethernet kiểu Pixhawk 6X | Dùng UART tốc độ cao hoặc USB |
| Không có FRAM | Thông số lưu trên flash nội | Đủ dùng với ArduPilot/Betaflight |
| Kích thước 30.5 | Không gắn được whoop/micro | Làm bản 20×20 rút gọn riêng |
| Servo không lấy nguồn từ FC | Servo lớn gây sụt áp, reset mạch | Dùng BEC servo ngoài, nối chung GND |

---

## 8. Cảm biến/thiết bị ngoài hay dùng

| Thiết bị | Giao tiếp | BF | INAV | ArduPilot | PX4 |
|---|---|---|---|---|---|
| ELRS / CRSF receiver | UART | ✅ | ✅ | ✅ | ✅ |
| SBUS (FrSky, DJI RC) | UART RX (đảo tín hiệu) | ✅ | ✅ | ✅ | ✅ |
| GPS u‑blox M8/M9/M10 | UART | ✅ | ✅ | ✅ | ✅ |
| Compass QMC5883L / IST8310 / BMM150 | I2C | ✅ | ✅ | ✅ | ✅ |
| **GEPRC GEP‑M10‑DI** (M10 + IST8310 + baro DPS368) – module đang dùng | UART + I2C | ✅ | ✅ | ✅ | ✅ |
| RTK GPS (u‑blox F9P) | UART | ❌ | ❌ | ✅ | ✅ |
| Airspeed MS4525DO / MS5525 | I2C | ❌ | ✅ | ✅ | ✅ |
| Rangefinder (TF‑Luna, Benewake, VL53L1X) | UART / I2C | ❌ | ✅ | ✅ | ✅ |
| Optical flow (MTF‑01, PMW3901 module) | UART / MSP | ❌ | ✅ | ✅ | ✅ |
| Telemetry radio SiK 433/915 | UART | ❌ | 🟡 | ✅ | ✅ |
| DJI O3/O4, Walksnail, HDZero | UART (MSP DisplayPort) | ✅ | ✅ | ✅ | ⚠️ |
| VTX analog SmartAudio / Tramp | UART TX | ✅ | ✅ | ✅ | ❌ |
| Gimbal SIYI / SToRM32 | UART / PWM | 🟡 | 🟡 | ✅ | ✅ |
| ESC telemetry (BLHeli32/AM32/Bluejay) | UART RX / bi‑DShot | ✅ | ✅ | ✅ | ✅ |
| DroneCAN GPS / ESC / power module | CAN | ❌ | ❌ | ✅ | ✅ |
| Raspberry Pi / Jetson | UART RTS/CTS, USB | 🟡 | 🟡 | ✅ | ✅ |

> Mức hỗ trợ firmware thay đổi theo từng phiên bản. Hãy kiểm tra wiki của firmware (ArduPilot docs, PX4 user guide, INAV wiki, Betaflight docs) cho đúng phiên bản bạn nạp.
