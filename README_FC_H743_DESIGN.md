# Thiết kế Flight Controller STM32H743VIT6 – Đa firmware

> Tài liệu tổng quan để đọc trước khi vẽ sơ đồ nguyên lý (KiCad) cho mạch FC trong `fc_stm32h743vit6/flight_controller_H7`.
> Mục tiêu: **một mạch nạp được nhiều firmware** – firmware tự viết (HAL/CubeMX trong `flight_controller_stm32h743/`) **và** các firmware mã nguồn mở **Betaflight / INAV / ArduPilot / PX4** – có cổng cho **máy tính nhúng**, cắm được **camera analog** lẫn **hệ thống digital (DJI O3/O4, Walksnail, HDZero)**.
>
> 📘 Xem mức tương thích với từng loại drone (FPV, UAV, VTOL, cánh bằng…) tại [README_COMPATIBILITY.md](README_COMPATIBILITY.md).
> 🧩 Xem phương án thiết kế & phân vùng linh kiện trên PCB tại [README_LAYOUT.md](README_LAYOUT.md).
> 📦 Đóng gói & footprint KiCad cho từng linh kiện: [README_PACKAGES.md](README_PACKAGES.md).
>
> ⚠️ Mọi chân (pin) đề xuất bên dưới đều cần **kiểm tra lại trong STM32CubeMX** (bảng Alternate Function trong datasheet STM32H743, mục "Pinouts and pin description") trước khi chốt layout.

---

## Mục lục
1. [Nguyên tắc để "nạp được đa firmware"](#1-nguyên-tắc-để-nạp-được-đa-firmware)
2. [Các FC H743 trên thị trường dùng để tham khảo](#2-các-fc-h743-trên-thị-trường-dùng-để-tham-khảo)
3. [Sơ đồ khối tổng thể](#3-sơ-đồ-khối-tổng-thể)
4. [Chọn linh kiện + mức hỗ trợ driver](#4-chọn-linh-kiện--mức-hỗ-trợ-driver)
5. [Bảng phân chân (pin map) đề xuất](#5-bảng-phân-chân-pin-map-đề-xuất)
6. [Khối nguồn](#6-khối-nguồn)
7. [Video: camera analog & digital](#7-video-camera-analog--digital)
8. [Kết nối máy tính nhúng (companion computer)](#8-kết-nối-máy-tính-nhúng-companion-computer)
9. [Đầu nối (connector) & pinout chuẩn](#9-đầu-nối-connector--pinout-chuẩn)
10. [Nạp firmware & debug](#10-nạp-firmware--debug)
11. [Ghi chú layout PCB](#11-ghi-chú-layout-pcb)
12. [Những điểm cần sửa so với file .ioc / sơ đồ hiện tại](#12-những-điểm-cần-sửa-so-với-file-ioc--sơ-đồ-hiện-tại)
13. [BOM sơ bộ](#13-bom-sơ-bộ)
14. [Checklist & thứ tự thiết kế](#14-checklist--thứ-tự-thiết-kế)
15. [Tài liệu tham khảo](#15-tài-liệu-tham-khảo)

---

## 1. Nguyên tắc để "nạp được đa firmware"

Firmware mã nguồn mở **không tự nhận ra phần cứng** – mỗi bo mạch được mô tả bằng một file cấu hình:

| Firmware | File mô tả phần cứng | Bạn sẽ phải làm gì |
|---|---|---|
| **Betaflight** (≥4.4) | *Unified target / config* `.config` (repo `betaflight/config`) – chọn MCU `STM32H743`, khai báo chân bằng lệnh `resource`, `timer`, `dma`, `set gyro_1_bustype…` | Viết 1 file config cho mạch của bạn, build target `STM32H743` |
| **INAV** | `target.h` + `target.c` (thư mục `src/main/target/<TEN_MACH>`) | Tạo target mới, build lại firmware |
| **ArduPilot** | `hwdef.dat` + `hwdef-bl.dat` (thư mục `libraries/AP_HAL_ChibiOS/hwdef/<TEN_MACH>`) | Viết hwdef, build bootloader + firmware bằng `waf` |
| **PX4** | Board folder `boards/<vendor>/<board>` (NuttX config, `board_config.h`, `timer_config.cpp`, `rc.board_sensors`) | Khó nhất – nên làm sau cùng |
| **Firmware tự viết** | CubeMX `.ioc` + HAL | Đã có sẵn khung |

Từ đó rút ra **5 quy tắc thiết kế**:

1. **Chỉ dùng cảm biến mà cả 4 firmware đều có driver** (xem mục 4). Ưu tiên: ICM‑42688‑P, BMI270, DPS310, BMP280, AT7456E, W25Q128 / microSD.
2. **IMU trên SPI riêng, có chân INT (DRDY)** nối vào một EXTI riêng – Betaflight/ArduPilot dùng ngắt này để đồng bộ vòng lặp.
3. **Đầu ra động cơ gom theo timer** (4 motor chung 1 timer) và kênh timer phải **có DMA request** → DShot / Bidirectional DShot chạy được. ArduPilot bắt buộc các kênh cùng timer phải cùng giao thức.
4. **Thạch anh HSE 8 MHz** – giá trị phổ biến nhất trên các FC H743 (Betaflight, ArduPilot đều cấu hình sẵn). Tránh 25 MHz/16 MHz nếu không cần.
5. **Có nút BOOT0 + USB‑C nối PA11/PA12** → nạp được bất kỳ firmware nào bằng ROM bootloader DFU của ST, không bao giờ "brick" mạch. Thêm header **SWD** để debug firmware tự viết.

---

## 2. Các FC H743 trên thị trường dùng để tham khảo

> Thông số phiên bản có thể thay đổi theo revision (V1/V2/V3…) – kiểm tra lại trên trang nhà sản xuất hoặc file `hwdef.dat` / Betaflight config tương ứng (đó là nguồn chính xác nhất về pinout).

| Mạch | Loại | Điểm đáng học hỏi |
|---|---|---|
| **Matek H743‑WING / H743‑SLIM / H743‑MINI** | Cánh bằng / multirotor | Hai IMU trên 2 SPI riêng, OSD AT7456E, **microSD qua SDMMC1**, 8 UART, FDCAN, ~12 đầu ra PWM, nhiều BEC (5V, 9/12V có PINIO tắt/bật, Vx servo). Rất "chuẩn ArduPilot/INAV". Nên dùng làm mẫu chính. |
| **Holybro Kakute H7 / H7 Mini / H7 V2** | Multirotor 30.5/20 mm | Kiểu "Betaflight thuần": cắm ESC 4‑in‑1 8 pin, plug DJI 6 pin, blackbox flash, BEC 5V + 9V. |
| **SpeedyBee F7/H7 series, iFlight Blitz H7, Foxeer H743, MicoAir743, TBS Lucid H7, Mamba H743** | Multirotor | Đầu cắm DJI/HDZero sẵn, chuyển đổi 2 camera analog bằng PINIO, đầu ra 9–12 V cho VTX digital, Bluetooth (SpeedyBee). |
| **Holybro Pixhawk 6C / 6C Mini (STM32H743)** | Chuẩn Pixhawk | Đầu nối **JST‑GH theo chuẩn Pixhawk** (TELEM có RTS/CTS cho máy tính nhúng, GPS, CAN), IMU có sưởi & cách ly rung, FRAM. Học cách làm cổng companion. |
| **CUAV / ARK / Pixhawk 6X (H753)** | Chuẩn Pixhawk FMUv6X | Ethernet cho companion, IMU 3 bản. Quá phức tạp cho LQFP100 – chỉ tham khảo. |

**Kết luận chức năng nên có** (kết hợp "Matek + Kakute + Pixhawk 6C"):

- 2 IMU (1 bắt buộc, 1 tùy chọn) – 1 baro – OSD analog – microSD **và/hoặc** flash blackbox
- 7 UART (+ 1 CAN tùy chọn) – 1 cổng TELEM có flow control cho máy tính nhúng
- 10 đầu ra motor/servo + 1 LED strip WS2812 – buzzer – 2 LED trạng thái
- ADC: VBAT, dòng (CURR), RSSI, airspeed/analog dự phòng
- Nguồn vào **4S–6S** (đã chốt) – BEC 5V cho FC/thiết bị ngoài – BEC 9/12V cho VTX/camera digital có công tắc PINIO – máy tính nhúng dùng **BEC ngoài** (trên FC chỉ có pad VBAT OUT)
- USB‑C + nút BOOT + SWD

---

## 3. Sơ đồ khối tổng thể

```
                        VBAT 4S–6S (13.2–25.2 V)
                               │
          ┌────────────────────┼──────────────────────────┬───────────────────┐
          ▼                    ▼                          ▼                   ▼
   Buck 5V / 2–3A       Buck 9V/12V / 2A           Pad VBAT OUT ──►     Phân áp VBAT
   (FC, RX, GPS,        (VTX analog, DJI/          BEC NGOÀI 5V/5A       → ADC PC0
    cam analog)          Walksnail/HDZero)          → máy tính nhúng
          │              EN ← PINIO1 (GPIO)
          ├──► LDO 3.3V (MCU, flash, SD, OSD)
          └──► LDO 3.3V low‑noise (riêng cho IMU + baro)

                ┌───────────────────────── STM32H743VIT6 (LQFP100, 480 MHz) ─────────────────────────┐
   USB‑C ──────►│ OTG_FS PA11/PA12                     SPI1 ──► IMU1 ICM‑42688‑P (CS, INT)           │
   SWD  ───────►│ PA13/PA14, NRST, BOOT0               SPI4 ──► IMU2 BMI270/ICM‑42688‑P (tùy chọn)   │
   HSE 8 MHz ──►│ PH0/PH1                              SPI2 ──► OSD AT7456E ◄── CAM analog → VTX     │
                │                                      SPI3 ──► Flash W25Q128 (blackbox, tùy chọn)    │
                │                                      SDMMC1 ► microSD (log ArduPilot/PX4)           │
                │                                      I2C2 ──► Baro DPS310 (trên mạch)               │
                │                                      I2C1 ──► Cổng ngoài: GPS‑compass, cảm biến     │
                │ USART1 ◄─ Receiver ELRS/CRSF/SBUS    FDCAN1 ► Transceiver CAN (tùy chọn, = UART4)  │
                │ USART2 ◄► TELEM1 (RTS/CTS) máy tính nhúng                                           │
                │ USART3 ◄► GPS                        TIM5 ──► M1–M4  (DShot/bi‑DShot)               │
                │ USART6 ◄► VTX digital (MSP DisplayPort)  TIM4 ► M5–M8                                │
                │ UART7  ◄► TELEM2 / máy tính nhúng 2  TIM15 ─► S9–S10 (servo PWM)                    │
                │ UART8  ◄─ ESC telemetry / SmartAudio TIM1_CH1 ► LED strip WS2812                   │
                │ ADC: VBAT, CURR, RSSI, AIRSPEED      GPIO: Buzzer, LED, PINIO1 (VTX), PINIO2 (spare)│
                └────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Chọn linh kiện + mức hỗ trợ driver

Ký hiệu: ✅ hỗ trợ tốt · ⚠️ có nhưng hạn chế / cần kiểm tra · ❌ không

### 4.1 Cảm biến chính

| Chức năng | Linh kiện đề xuất | Bus | Betaflight | INAV | ArduPilot | PX4 | Ghi chú |
|---|---|---|---|---|---|---|---|
| IMU 1 (bắt buộc) | **ICM‑42688‑P** (đã có datasheet) | SPI1 | ✅ | ✅ | ✅ | ✅ | Gyro 32 kHz, ít nhiễu. Nối **INT1** vào EXTI. SPI tối đa 24 MHz. |
| IMU 2 (tùy chọn) | **BMI270** hoặc ICM‑42688‑P thứ hai | SPI4 | ✅ | ✅ | ✅ | ✅ | ArduPilot/PX4 dùng 2 IMU để dự phòng (EKF lane). Betaflight chỉ dùng 1 tại một thời điểm (`gyro_to_use`). |
| Baro trên mạch (**tùy chọn lắp**) | **DPS310** (đã có datasheet) – thay thế: BMP280, BMP388, SPL06‑001 | I2C2 (nội bộ) | ✅ | ✅ | ✅ | ✅ (DPS310) | Giữ footprint. Hàn khi bay **không có GPS**. Che xốp chống gió/ánh sáng. SPL06 không có trên PX4. |
| GPS + compass + baro ngoài | **GEPRC GEP‑M10‑DI**: u‑blox M10 + compass **IST8310** + baro **DPS368** (theo thông tin cửa hàng) | USART3 + I2C1 | ✅ | ✅ | ✅ | ✅ | DPS368 dùng chung driver với DPS310. Nằm trên bus khác với baro trên mạch nên **không xung đột địa chỉ**. BF/INAV chỉ dùng 1 baro → chọn bus I2C1 trong config. |
| OSD analog | **AT7456E** (tương thích MAX7456) | SPI2 | ✅ | ✅ | ✅ | ⚠️ | Chỉ cần cho camera analog. |
| Blackbox / log | **microSD** (SDMMC1, 4‑bit) | SDMMC1 | ✅ | ✅ | ✅ (**ưu tiên**) | ✅ (**bắt buộc** để log/params) | ArduPilot & PX4 gần như cần SD. |
| Blackbox (tùy chọn) | **W25Q128JV** (đã có) | **SPI3** (không dùng QSPI) | ✅ | ✅ | ✅ (dataflash) | ⚠️ | Xem mục 12: QSPI kém tương thích hơn SPI. |
| La bàn | Không đặt trên mạch – dùng module GPS+compass (QMC5883L / IST8310 / BMM150) | I2C1 ngoài | ✅ | ✅ | ✅ | ✅ | Đặt compass trên FC gần dây dòng lớn → nhiễu nặng. |
| CAN (tùy chọn) | TCAN1051 / TJA1051T/3 / SN65HVD230 | FDCAN1 | ❌ | ❌ | ✅ DroneCAN | ✅ UAVCAN | Cho GPS CAN, ESC CAN, cảm biến dòng CAN. |

### 4.2 Linh kiện nền

| Chức năng | Đề xuất | Ghi chú |
|---|---|---|
| MCU | STM32H743VIT6 (LQFP100) | Cấp VCAP 2× 2.2 µF (chân VCAP1/VCAP2), mỗi VDD 100 nF, VDDA lọc bằng ferrite + 1 µF + 100 nF. |
| Thạch anh HSE | **8 MHz**, 3225, CL ≈ 10–12 pF | Tụ tải 2× (≈ 2·(CL − Cstray)). |
| LSE 32.768 kHz | Không bắt buộc | Có thể bỏ để giải phóng PC14/PC15 (file .ioc hiện đang bật LSE). |
| LDO 3.3V chính | AP2112K‑3.3 (600 mA, đã có) hoặc RT9013 / ME6211 | Đủ cho MCU + SD + flash + OSD. |
| LDO 3.3V cho IMU | TLV75533 / LP5907‑3.3 / RT9193 (low‑noise) | Nguồn sạch riêng giúp giảm nhiễu gyro. |
| ESD USB | USBLC6‑2SC6 | Đặt sát đầu USB‑C, CC1/CC2 kéo xuống 5.1 kΩ. |
| Buzzer driver | NPN (MMBT3904) hoặc N‑MOSFET (2N7002) | Buzzer ngoài 5V. |
| LED trạng thái | 2 LED (xanh dương, xanh lá) + 1 LED nguồn đỏ | |
| CAN transceiver | TCAN1051HV / TJA1051T/3 | 3.3V I/O, 5V bus. |

### 4.3 Có nên dùng 2 IMU?

Mạch thực tế chia làm hai nhóm (thông tin theo trang sản phẩm, kiểm tra lại đúng phiên bản):

| Nhóm mạch | Ví dụ | Số IMU | Lý do |
|---|---|---|---|
| FC FPV (Betaflight) | SpeedyBee F405/F7, Holybro Kakute H7, đa số FC FPV | **1** | Betaflight bay bằng 1 gyro. IMU thứ 2 tốn chỗ, tốn tiền mà gần như không cải thiện bay |
| FC hướng ArduPilot / INAV | Matek H743‑WING / SLIM (nhiều phiên bản) | **2** | ArduPilot chạy EKF trên từng IMU (lane). Một IMU lỗi hoặc bị rung thì EKF chuyển sang IMU còn lại |
| Pixhawk | Pixhawk 6C (ICM‑42688‑P + BMI055), Pixhawk 6X / Cube Orange | **2–3** | Dự phòng cho UAV tự hành. Dùng IMU của **hai hãng khác nhau** để không hỏng cùng lúc vì một nguyên nhân (rung cộng hưởng, lỗi silicon) |

**Đề xuất cho mạch này: vẽ sẵn IMU2, lắp tuỳ bản.**
- Mạch đa firmware có dùng ArduPilot/PX4 cho UAV tự hành, nên IMU2 có giá trị thật. Mục 3 của [README_LAYOUT.md](README_LAYOUT.md) đã để IMU2 là DNP ở bản LITE và lắp ở bản STANDARD/FULL.
- Chi phí nhỏ: 1 IC khoảng 2–4 USD, footprint khoảng 10 mm² trong vùng IMU (vùng này mới lấp 63 %). SPI4 và chân INT riêng đã có trong pin map.
- **Chọn IMU2 khác hãng với IMU1**: BMI270 (Bosch) cạnh ICM‑42688‑P (TDK), giống cách làm của Pixhawk. Betaflight vẫn bay bằng IMU1 (ICM‑42688‑P), BMI270 chỉ dùng cho ArduPilot/PX4.
- Đặt hai IMU **cùng hướng trục** và sát nhau ở tâm mạch để khai báo `ROTATION` giống nhau. Ghi trục của cả hai trên silkscreen.

---

## 5. Bảng phân chân (pin map) đề xuất

Thiết kế dựa trên các mạch H743 phổ biến (kiểu Matek H743) để **dễ chép cấu hình Betaflight/ArduPilot sẵn có** rồi chỉnh lại. Kiểm tra AF trong CubeMX trước khi chốt.

### 5.1 Bus cảm biến & lưu trữ

| Khối | Chân | Ghi chú |
|---|---|---|
| **SPI1 – IMU1** | SCK **PA5**, MISO **PA6**, MOSI **PD7** (hoặc PA7), CS **PA4**, INT **PB2** (EXTI2) | Đi dây ngắn, IMU đặt gần tâm mạch. |
| **SPI4 – IMU2** | SCK **PE12**, MISO **PE13**, MOSI **PE14**, CS **PE11**, INT **PE15** (EXTI15) | Tùy chọn. Không trùng EXTI với IMU1. |
| **SPI2 – OSD** | SCK **PB13**, MISO **PB14**, MOSI **PB15**, CS **PB12** | Giống file .ioc hiện tại. |
| **SPI3 – Flash** | SCK **PB3**, MISO **PB4**, MOSI **PB5**, CS **PA15** | PB3/PB4/PA15 là chân JTAG → chỉ dùng SWD là được. |
| **SDMMC1 – microSD** | D0 **PC8**, D1 **PC9**, D2 **PC10**, D3 **PC11**, CK **PC12**, CMD **PD2** | Kéo lên 47 kΩ ở D0–D3 & CMD. Card detect tùy chọn. |
| **I2C2 – Baro (nội bộ)** | SCL **PB10**, SDA **PB11** | Pull‑up 2.2–4.7 kΩ lên 3.3V. |
| **I2C1 – Cổng ngoài** | SCL **PB6**, SDA **PB7** | Ra đầu GPS (GEP‑M10‑DI: compass IST8310 + baro DPS368). Pull‑up 2.2–4.7 kΩ dạng **tùy chọn lắp**, vì module có thể đã có pull‑up riêng. |

### 5.2 UART

| UART | TX | RX | Mục đích đề xuất |
|---|---|---|---|
| USART1 | PA9 | PA10 | Receiver ELRS/CRSF/SBUS (H7 đảo tín hiệu SBUS bằng phần mềm – không cần inverter) |
| USART2 | PD5 | PD6 | **TELEM1 – máy tính nhúng**, có **CTS PD3 / RTS PD4** |
| USART3 | PD8 | PD9 | GPS |
| UART4 | PD1 | PD0 | UART dự phòng **hoặc** FDCAN1 (chọn 1 – dùng jumper hàn / không hàn transceiver) |
| USART6 | PC6 | PC7 | VTX digital (DJI/Walksnail/HDZero – MSP DisplayPort) |
| UART7 | PE8 | PE7 | TELEM2 / máy tính nhúng thứ 2 / Bluetooth / ESC telemetry |
| UART8 | PE1 | PE0 | ESC telemetry (chỉ RX) hoặc SmartAudio/Tramp (TX) cho VTX analog |

### 5.3 Đầu ra motor / servo / LED

| Đầu ra | Chân | Timer | DMA | Ghi chú |
|---|---|---|---|---|
| M1 | PA0 | TIM5_CH1 | ✅ | 4 motor chung 1 timer → DShot/bi‑DShot ổn định |
| M2 | PA1 | TIM5_CH2 | ✅ | |
| M3 | PA2 | TIM5_CH3 | ✅ | |
| M4 | PA3 | TIM5_CH4 | ✅ | |
| M5 | PD12 | TIM4_CH1 | ✅ | Octocopter / máy bay cánh bằng |
| M6 | PD13 | TIM4_CH2 | ✅ | |
| M7 | PD14 | TIM4_CH3 | ✅ | |
| M8 | PD15 | TIM4_CH4 | ⚠️ | TIM4_CH4 không có DMA request riêng trên H7 → dùng servo PWM |
| S9 | PE5 | TIM15_CH1 | ✅ | Servo |
| S10 | PE6 | TIM15_CH2 | ⚠️ | Chỉ PWM |
| LED strip | PA8 | TIM1_CH1 | ✅ | WS2812, dùng riêng TIM1 |

> Quy tắc: motor quad (M1–M4) **không dùng chung timer** với LED strip hoặc servo.

### 5.4 ADC & GPIO

| Chức năng | Chân | Ghi chú |
|---|---|---|
| VBAT | PC0 (ADC123_INP10) | Phân áp 10 kΩ / 1 kΩ (hệ số 11) → 8S (33.6 V) ≈ 3.05 V. Thêm 100 nF lọc, TVS ở đầu vào. |
| CURR | PC1 (ADC123_INP11) | Từ chân CUR của ESC 4‑in‑1 (hoặc shunt + INA). |
| RSSI analog | PC5 | Tùy chọn |
| Airspeed / ADC dự phòng | PC4 | Tùy chọn (máy bay cánh bằng) |
| Buzzer | PD10 | Qua transistor |
| LED0 / LED1 | PE3 / PE4 | Active‑low hoặc active‑high, ghi vào config |
| PINIO1 – bật/tắt nguồn 9V/12V VTX | PC13 | Nối chân EN của buck 9V, mặc định ON (pull‑up) |
| PINIO2 – dự phòng | PE2 | Không dùng (đã chốt **1 camera analog**, bỏ switch video). Đưa ra pad nếu muốn bật/tắt thiết bị khác |
| BOOT0 | Chân 94 | Pull‑down 10 kΩ + nút nhấn lên 3.3V |
| NRST | Chân 14 | 100 nF xuống GND + nút reset |
| SWD | PA13 (SWDIO), PA14 (SWCLK), (PB3 SWO tùy chọn) | **5 pad hàn** (đã chốt): 3V3, SWDIO, SWCLK, NRST, GND |
| USB | PA11 (DM), PA12 (DP) | |

---

## 6. Khối nguồn

| Ray nguồn | IC gợi ý | Dòng | Cấp cho |
|---|---|---|---|
| VBAT vào | TVS **SMAJ28A** (kẹp ≈ 45 V, dưới mức 60 V của buck) + tụ điện phân low‑ESR 470–1000 µF/35V hàn ở dây pin của ESC | – | Bảo vệ xung áp khi motor phanh |
| **5V BEC** | **TPS54360BDDAR** (TI, 60 V, 3.5 A, HSOP‑8 PowerPAD) – đã chốt. Thay thế cùng chân: TPS54560BDDAR (5 A) | 3 A | MCU (qua LDO), receiver, GPS, camera analog, LED strip, buzzer |
| **9V/12V BEC** (chọn bằng jumper hàn = đổi điện trở feedback, **mặc định 9V**) | **TPS54360BDDAR** (cùng IC với 5V) | 2 A | VTX analog, DJI O3/O4 (~9–12 W), Walksnail, HDZero |
| **Nguồn máy tính nhúng** | **BEC NGOÀI** (không đặt trên FC). Trên FC chỉ có cặp pad **VBAT OUT + GND** để hàn dây cấp cho BEC | 3–5 A | Raspberry Pi 4 (~3 A) / Pi 5 (~5 A): BEC 5V 5A (vd Matek UBEC Duo, Holybro PM). Jetson: BEC 12V hoặc cấp VBAT trực tiếp nếu board carrier chịu được |
| 3.3V chính | AP2112K‑3.3 | 600 mA | MCU, SD, flash, OSD |
| 3.3V IMU | LP5907 / TLV755 | 150–500 mA | IMU, baro |
| USB 5V | Diode Schottky / ideal diode (OR‑ing với 5V BEC) | – | Cho phép cấu hình mạch chỉ bằng USB mà không cấp ngược vào BEC |

**Lưu ý nguồn:**
- **Đặt điện áp ra bằng 2 điện trở chia áp ở chân FB:** Vout = 0.8 V × (1 + R_trên / R_dưới) (0.8 V là điện áp tham chiếu của TPS54360B, kiểm tra trong datasheet).
  - 5V: R_dưới 10 kΩ, R_trên 52.3 kΩ → 4.98 V.
  - 9V/12V: R_dưới 10 kΩ, R_trên = 102 kΩ nối tiếp 38.3 kΩ. **JP1 (mặc định đóng) nối tắt điện trở 38.3 kΩ** → 8.96 V. Cắt JP1 → 140.3 kΩ → 12.0 V.
  - Ngoài 2 điện trở này, mỗi buck còn **cuộn cảm, tụ ra và mạch bù (COMP)** khác nhau theo điện áp ra. Hai buck dùng chung IC nhưng không chung bộ linh kiện đi kèm.
- **Vì sao chọn TPS54360B:** chịu 60 V nên dư nhiều so với 6S đầy (25.2 V) và xung khi phanh. Dùng 1 mã IC cho cả hai buck nên chỉ phải mua 1 loại. Có sẵn ở LCSC/JLCPCB, Mouser, DigiKey. Đây là IC phổ biến của TI.
- **Nguồn 12V chỉ dùng với 6S.** Pin 4S khi sụt áp lúc bay (dưới 13 V) không đủ để ra 12V ổn định. DJI O3/O4, Walksnail và HDZero đều nhận dải 7–26 V, nên **9V là mặc định** cho mọi bản.
- Cấp OSD và camera analog từ 5V nhưng **cách ly** ray camera bằng LC filter (ferrite + 22–47 µF) để giảm sọc nhiễu trên hình.
- Khi chỉ cắm USB, VTX 9V **không** hoạt động (bình thường) – ghi chú cho người dùng.
- Mỗi buck có tụ vào ≥ 10 µF gốm X7R đặt sát chân, vòng dòng (SW–L–Cout) ngắn nhất có thể.

---

## 7. Video: camera analog & digital

### 7.1 Analog (CAM → OSD → VTX)

```
                    ┌── 75 Ω tới GND (tùy datasheet)
CAM ─► 1 µF/0.1 µF ─┴─► AT7456E VIN ─► VOUT ─► VTX VIDEO
                              ▲
                              └── SPI2 + CS (PB12)
```

- AT7456E chạy 3.15–5.25 V (theo datasheet trong `datasheet/AT7456E.pdf`). **Cấp 3.3V riêng (LDO/ferrite)** để mức logic SPI tương thích trực tiếp với MCU – cách phổ biến trên FC hiện nay.
- Thạch anh 27 MHz cho AT7456E (hoặc theo datasheet), tụ lọc AVDD/DVDD/PVDD riêng từng chân.
- Đường video đi dây ngắn, có mặt GND bên dưới, tránh chạy song song với đường PWM motor và cuộn cảm buck.
- Đầu VTX analog: VTX_V (5V hoặc 9V), GND, VIDEO, TX (SmartAudio/Tramp – UART8 TX).

### 7.2 Digital (BETAFPV P1, DJI O3/O4, Walksnail Avatar, HDZero)

- Hệ thống digital **không đi qua AT7456E**. OSD được gửi qua UART bằng giao thức **MSP DisplayPort** – Betaflight, INAV, ArduPilot đều hỗ trợ.
- **6 pad hàn** (không dùng đầu cắm), xếp theo thứ tự chân của cáp DJI: **VIN, GND, TX, RX, GND, SBUS/DJI‑RC**. Cắt đầu cáp đi kèm VTX rồi hàn dây vào pad. Kiểm tra lại màu dây và thứ tự theo cáp thực tế của bộ VTX bạn dùng.
- **VTX dự kiến: BETAFPV P1 Air Unit.** Theo trang BETAFPV, P1 dùng **nguồn 5V**, cổng FC là JST‑SH 6 pin, giao tiếp MSP. Theo một trang bán lẻ (chưa đối chiếu với sơ đồ chính hãng): 1 VIN, 2 GND, 3 RX (nối TX của FC), 4 TX (nối RX của FC), 5 GND, 6 không dùng. Thứ tự này khớp với đầu cắm "kiểu DJI" ở trên.
- **Jumper hàn 3 pad `JP_VTXV` chọn nguồn VIN:** 5V (cho P1) hoặc ray 9V/12V (cho DJI, Walksnail, HDZero). **Mặc định để hở** (không cấp nguồn) để không làm cháy VTX 5V khi lỡ cắm vào 9V. Hàn cầu nối đúng phía trước khi cắm VTX.
- Nối TX/RX vào **USART6**; chân SBUS (nếu dùng tay điều khiển DJI) nối vào RX của một UART dự phòng (UART4 RX).
- Khi VIN lấy từ ray 9V/12V, PINIO1 tắt được VTX lúc bench test (tránh quá nhiệt). Khi dùng 5V (P1), VTX luôn được cấp nguồn.

> Có thể đặt **cả hai** đầu cắm (analog 3 + 4 pin, digital 6 pin) trên mạch; người dùng cắm loại nào thì cấu hình loại đó trong firmware.

---

## 8. Kết nối máy tính nhúng (companion computer)

| Hạng mục | Đề xuất |
|---|---|
| Giao tiếp chính | **UART có flow control** (USART2 + CTS/RTS), mức logic 3.3V, tốc độ 921600–1.5 Mbaud |
| Giao thức | **MAVLink** (ArduPilot/PX4 → MAVROS, MAVSDK, ROS 2/micro‑XRCE‑DDS của PX4), **MSP** (Betaflight/INAV), hoặc giao thức tự định nghĩa cho firmware tự viết |
| Đầu nối | **JST‑SH 6 pin**, thứ tự chân theo chuẩn Pixhawk TELEM: 5V, TX, RX, CTS, RTS, GND. Dùng cáp chuyển SH ↔ GH nếu thiết bị có cáp Pixhawk |
| Cổng thứ 2 | UART7 (TELEM2) – dùng cho radio telemetry hoặc máy tính nhúng thứ 2 |
| Nguồn | **BEC ngoài** 5V/5A (Pi) hoặc 12V (Jetson), lấy điện từ pad **VBAT OUT** trên FC hoặc trực tiếp từ dây pin. **Không** lấy từ BEC 5V/LDO của FC |
| Chân 5V của TELEM1 | Nối qua **jumper hàn `JP_TEL5V`** (mặc định đóng, dùng cho radio telemetry). **Cắt jumper khi cắm máy tính nhúng** để hai nguồn 5V không cấp ngược vào nhau |
| GND | Nối GND chung, đi dây xoắn TX/RX với GND để giảm nhiễu |
| Tùy chọn | USB của FC cũng dùng được làm cổng MAVLink cho máy tính nhúng (cáp USB‑C) |

> ⚠️ Raspberry Pi/Jetson dùng mức 3.3V – tương thích trực tiếp với STM32. **Không** nối UART 5V (Arduino cũ) vào FC.

---

## 9. Đầu nối (connector) & pinout chuẩn

| Đầu nối | Loại | Pinout gợi ý |
|---|---|---|
| ESC 4‑in‑1 | JST‑SH 8 pin | Đề xuất **SpeedyBee BLS 50A 30×30** (3–6S, có cảm biến dòng, Betaflight `scale = 386`, `offset = 0`). Thứ tự 8 chân **lấy theo sơ đồ trong manual SpeedyBee** (mục "FC & ESC connection") để cắm thẳng cáp đi kèm |
| VTX digital | **6 pad hàn** theo thứ tự cáp DJI (mặt trên, cạnh trước) | VIN (**chọn 5V hoặc 9V bằng JP_VTXV**), GND, TX6, RX6, GND, SBUS (RX4) |
| Camera analog | Pad hàn ×1 bộ (mặt dưới, cạnh trái) | 5V, GND, CAM |
| VTX analog | Pad hàn (mặt dưới, cạnh trái) | VTX_V (5V/9V), GND, VIDEO_OUT, SA (TX8) |
| Receiver | JST‑SH 4 pin | 5V, GND, TX1, RX1 |
| GPS + compass (GEP‑M10‑DI) | **JST‑SH 6 pin** | 5V, TX3, RX3, SCL1, SDA1, GND – đối chiếu thứ tự với cáp của module |
| TELEM1 (companion) | **JST‑SH 6 pin** (thứ tự chân Pixhawk; GH không đủ chỗ trên 38×38) | 5V (qua JP_TEL5V), TX2, RX2, CTS2, RTS2, GND |
| VBAT OUT (cho BEC ngoài) | 2 pad hàn lớn | VBAT, GND (dây ≥ 22 AWG, nên có cầu chì 3–5 A trên dây) |
| TELEM2 | Pad hàn | TX7, RX7 (5V, GND lấy ở pad chung) |
| CAN | Pad hàn (mặt dưới, cạnh trái) | 5V, CAN_H, CAN_L, GND + điện trở 120 Ω qua jumper hàn |
| Servo/motor M5–S10 | Pad hàn hoặc header 2.54 mm 3 hàng | Signal, Vx (5V/servo BEC), GND |
| LED strip, buzzer | Pad hàn | 5V, GND, LED / BZ+, BZ− |
| SWD | **5 pad hàn** 1.0 mm (mặt dưới, cạnh trước) | 3V3, SWDIO, SWCLK, NRST, GND – hàn dây sang ST‑Link |
| USB | USB‑C 16 pin | CC1/CC2 5.1 kΩ xuống GND |

Kích thước: chuẩn **30.5 × 30.5 mm (lỗ M3)** hoặc **20 × 20 mm (M2)** cho multirotor; ~ 36 × 50 mm nếu làm kiểu Matek WING có nhiều đầu ra servo. Bản vẽ khung đã có ở `sketch/pcbfc.dxf`.

---

## 10. Nạp firmware & debug

| Firmware | Cách nạp | Ghi chú |
|---|---|---|
| Betaflight | Betaflight Configurator → giữ nút **BOOT** khi cắm USB → DFU | Lần đầu cần build target + file config của bạn |
| INAV | INAV Configurator (DFU) | Cần target riêng |
| ArduPilot | Lần đầu nạp `*_bl.hex` (bootloader) bằng DFU/STM32CubeProgrammer, sau đó dùng Mission Planner/QGC nạp `.apj` | Bootloader ArduPilot nằm ở sector đầu flash |
| PX4 | Tương tự ArduPilot (bootloader PX4 + `.px4`) qua QGroundControl | |
| Tự viết | SWD (ST‑Link) trong IAR (`EWARM/`) / STM32CubeIDE, hoặc DFU | Debug breakpoint qua SWD |

**Phần cứng bắt buộc**: nút BOOT0, USB‑C (PA11/PA12), header SWD, LED trạng thái. Có 3 thứ này thì chuyển đổi qua lại giữa các firmware không bao giờ bị khóa mạch.

---

## 11. Ghi chú layout PCB

- **Đã chốt 4 lớp** (Signal – GND – PWR/Signal – Signal), chi tiết ở [README_LAYOUT.md](README_LAYOUT.md) mục 4. Kích thước 20×20 thì cần 6 lớp.
- IMU đặt **gần tâm mạch**, xa cuộn cảm buck và đường dòng ESC; đường SPI IMU ngắn, có GND liền bên dưới. Ghi rõ **hướng trục IMU** trên silkscreen (cần khai báo `ROTATION` trong config).
- Buck đặt ở một góc, xa IMU và AT7456E; GND của buck nối mặt GND qua nhiều via.
- Đường VBAT rộng (≥ 1–2 mm hoặc đổ đồng), pad ESC lớn.
- Thạch anh HSE sát MCU, có vòng GND bao quanh, không đi dây bên dưới.
- Đường USB D+/D− đi cặp vi sai 90 Ω.
- Đường SDMMC đi bằng chiều dài tương đối (không cần quá chặt ở 25–50 MHz).
- Baro: tránh để dưới nơi có luồng gió từ cánh quạt, che bằng xốp hở.
- Lỗ bắt vít có vòng đệm đồng nối GND (hoặc cách ly – thống nhất một kiểu), dùng gromet giảm rung.

---

## 12. Những điểm cần sửa so với file .ioc / sơ đồ hiện tại

Đã xem `flight_controller_stm32h743/flight_controller_stm32h743.ioc` và sơ đồ KiCad (mới có MCU, ICM‑42688‑P, MAX7456, W25Q128JVS, AP2112K, vài connector):

| Hiện tại | Vấn đề | Đề xuất |
|---|---|---|
| W25Q128 trên **QUADSPI** (PB2, PB6, PD11–PD13, PE2) | INAV & ArduPilot chủ yếu hỗ trợ flash qua **SPI**; QSPI chiếm 6 chân, PB6 đụng I2C1 | Chuyển flash sang **SPI3** (PB3/PB4/PB5, CS PA15) + thêm **microSD SDMMC1** |
| Motor trên **PC8/PC9 (TIM8)** | Đụng chân SDMMC1 D0/D1 | Chuyển motor sang **TIM5 PA0–PA3** + TIM4 PD12–PD15 |
| Motor M trên **TIM1 PE9/PE11/PE13/PE14** | PE13/PE14 cần cho SPI4 (IMU2); TIM1 nên để LED strip | Dùng TIM1 chỉ cho LED (PA8) |
| **PA0** = ADC VBAT | PA0 tốt hơn làm M1 (TIM5) | VBAT → **PC0**, CURR → **PC1** |
| **PE0** = GPIO output, PE1 = UART8_TX | Mất UART8_RX (PE0) | PE0 = UART8_RX |
| Ngắt IMU **PB0** (GPXTI0) | Hợp lệ, nhưng PB0 thường dành cho output | INT IMU1 → **PB2** (sau khi bỏ QSPI) |
| **SYSCLK = 64 MHz** (HSI mặc định) | Chưa cấu hình PLL | Cấu hình HSE 8 MHz → PLL → **480 MHz** (VOS0) hoặc 400 MHz (VOS1) |
| LSE bật (PC14/PC15) | Không cần cho firmware bay | Tùy chọn, có thể bỏ |
| Chưa có: USB ESD, BOOT0, SWD, I2C baro, nguồn buck | | Bổ sung theo mục 4–6 |
| Thiếu IMU INT, VCAP, tụ VDD trong schematic | | Thêm theo datasheet (mục 4.2) |

---

## 13. BOM sơ bộ

| # | Linh kiện | SL | Gói | Bắt buộc? |
|---|---|---|---|---|
| 1 | STM32H743VIT6 | 1 | LQFP100 | ✅ |
| 2 | Thạch anh 8 MHz | 1 | 3225 | ✅ |
| 3 | ICM‑42688‑P | 1 (+1) | LGA‑14 2.5×3 | ✅ (IMU2 tùy chọn) |
| 4 | BMI270 (IMU2 thay thế) | 0–1 | LGA‑14 | ⬜ |
| 5 | DPS310 | 0–1 | LGA‑8 2×2.5 | ⬜ (không cần nếu dùng GEP‑M10‑DI) |
| 6 | AT7456E + thạch anh 27 MHz | 1 | TSSOP‑28 | ✅ (analog) |
| 7 | Khe microSD (push‑push) | 1 | – | ✅ (ArduPilot/PX4) |
| 8 | W25Q128JVSIQ | 0–1 | SOIC‑8 / WSON‑8 | ⬜ |
| 9 | Buck 5V 3A – TPS54360BDDAR | 1 | HSOP‑8 PowerPAD | ✅ |
| 10 | Buck 9/12V 2A – TPS54360BDDAR | 1 | HSOP‑8 PowerPAD | ✅ (digital VTX) |
| 11 | BEC ngoài 5V/5A cho companion (không nằm trên PCB) | 0–1 | – | ⬜ |
| 12 | LDO 3.3V AP2112K + LDO low‑noise IMU | 2 | SOT‑23‑5 | ✅ |
| 13 | USB‑C 16P + USBLC6‑2SC6 | 1+1 | – | ✅ |
| 14 | ~~Analog switch video~~ – bỏ, dùng 1 camera | 0 | – | – |
| 15 | CAN transceiver TCAN1051 | 0–1 | SOIC‑8 | ⬜ |
| 16 | TVS SMAJ28A, tụ hóa 470–1000 µF/35V | 1+1 | SMA | ✅ |
| 17 | JST‑SH connector (8P ×1, 6P ×2, 4P ×1) | 4 | – | ✅ |
| 18 | Nút BOOT, nút RESET, LED ×3, transistor buzzer | – | 0603 | ✅ |

---

## 14. Checklist & thứ tự thiết kế

1. ☐ Chốt kích thước (30.5 / 20 / wing) và danh sách tính năng (mục 2 – kết luận).
2. ☐ Chốt pin map trong **CubeMX** (cập nhật file `.ioc`), xuất bảng chân → dùng làm "nguồn sự thật" cho cả schematic và config firmware.
3. ☐ Vẽ schematic theo **từng sheet phân cấp** trong KiCad: `MCU`, `Power`, `Sensors`, `OSD_Video`, `Storage`, `Connectors`, `USB_Debug`.
4. ☐ Chạy ERC, rà lại từng chân với bảng mục 5.
5. ☐ Viết trước **hwdef.dat (ArduPilot)** và **Betaflight config** từ pin map – nếu viết được không vướng (timer/DMA) là pin map ổn.
6. ☐ Layout (mục 11), DRC, xuất Gerber.
7. ☐ Bring‑up: nguồn → MCU (SWD) → USB DFU → IMU (WHO_AM_I) → baro → OSD → SD → UART → motor (không lắp cánh).
8. ☐ Nạp lần lượt: firmware tự viết → Betaflight → ArduPilot → INAV → PX4.

---

## 15. Tài liệu tham khảo

- Datasheet trong thư mục `datasheet/`: STM32H743VIT6, ICM‑42688‑P, DPS310, AT7456E, W25Q128JV
- ST **RM0433** (Reference manual STM32H742/743/750/753) – bảng DMAMUX, clock tree
- ST **AN4938** – Getting started with STM32H74x/75x hardware development (nguồn, VCAP, thạch anh, BOOT0)
- ArduPilot: `libraries/AP_HAL_ChibiOS/hwdef/MatekH743/hwdef.dat`, `KakuteH7/hwdef.dat`, `Pixhawk6C/hwdef.dat` – xem cách khai báo chân
- Betaflight: repo `betaflight/config` → `configs/MATEKH743`, `KAKUTEH7` …
- INAV: `src/main/target/MATEKH743/target.h`
- PX4: `boards/holybro/pixhawk6c`
- Pixhawk Connector Standard (DS‑009) – pinout JST‑GH
