# Phương án thiết kế & phân vùng linh kiện trên mạch FC H743

> Tài liệu thứ 3 trong bộ: [README_FC_H743_DESIGN.md](README_FC_H743_DESIGN.md) (chức năng, linh kiện, pin map) → [README_COMPATIBILITY.md](README_COMPATIBILITY.md) (tương thích drone) → **file này** (bố trí trên PCB) → [README_PACKAGES.md](README_PACKAGES.md) (đóng gói & footprint KiCad, ngân sách diện tích).
> Mở bằng **Ctrl + Shift + V** để xem dạng giao diện.

---

## Mục lục
1. [Khung mạch hiện có](#1-khung-mạch-hiện-có)
2. [So sánh các phương án thiết kế](#2-so-sánh-các-phương-án-thiết-kế)
3. [Phiên bản lắp ráp (variant) theo nhóm drone](#3-phiên-bản-lắp-ráp-variant-theo-nhóm-drone)
4. [Xếp lớp PCB (layer stack)](#4-xếp-lớp-pcb-layer-stack)
5. [Bản đồ phân vùng – mặt trên (Top)](#5-bản-đồ-phân-vùng--mặt-trên-top)
6. [Bản đồ phân vùng – mặt dưới (Bottom)](#6-bản-đồ-phân-vùng--mặt-dưới-bottom)
7. [Chi tiết từng vùng](#7-chi-tiết-từng-vùng)
8. [Bố trí đầu nối theo cạnh mạch](#8-bố-trí-đầu-nối-theo-cạnh-mạch)
9. [Quy tắc GND, đi dây và nhiệt](#9-quy-tắc-gnd-đi-dây-và-nhiệt)
10. [Chiều cao linh kiện & cơ khí](#10-chiều-cao-linh-kiện--cơ-khí)
11. [Áp dụng vào KiCad](#11-áp-dụng-vào-kicad)
12. [Thứ tự đặt linh kiện](#12-thứ-tự-đặt-linh-kiện)

---

## 1. Khung mạch hiện có

Đọc từ `flight_controller_H7.kicad_pcb` (Edge.Cuts) và `sketch/pcbfc.dxf`:

| Thông số | Giá trị |
|---|---|
| Kích thước | **38 × 38 mm**, vát 4 góc 3 mm |
| Lỗ bắt vít | 4 lỗ, khoảng cách **30.5 × 30.5 mm** (chuẩn stack FPV), vòng tròn Ø4 mm (lỗ M3 + gromet giảm rung) |
| Tâm mạch | (148.5, 105) – đã có điểm đánh dấu → **đặt IMU tại đây** |
| Diện tích dùng được | ≈ 38 × 38 − 4 vùng lỗ ≈ **1300 mm² mỗi mặt** |

> Quy ước trong tài liệu: **cạnh trên = phía trước (mũi drone)**, mũi tên ↑ trên silkscreen.

---

## 2. So sánh các phương án thiết kế

| Phương án | Mô tả | Ưu | Nhược | Hợp với |
|---|---|---|---|---|
| **A. 1 mạch 38×38, 4 lớp, linh kiện 2 mặt** ⭐ | Mọi thứ trên 1 bo, dùng khung có sẵn | Gọn, lắp vào mọi stack 30.5, giá hợp lý | Rất chật, đi dây 4 lớp khó; nguồn máy tính nhúng dùng BEC ngoài (đã chốt) | FPV, multirotor, VTOL nhỏ, nghiên cứu |
| B. 2 mạch xếp chồng (FC + bo nguồn/IO) | FC 38×38 + bo dưới chứa buck, ESC/servo header, CAN | Nguồn tách xa IMU, dư chỗ cho servo header | Thêm đầu nối giữa 2 bo, cao hơn, đắt hơn | VTOL, cánh bằng lớn, drone nghiên cứu |
| C. Mạch dài kiểu "WING" ~ 36×50 mm | 1 bo, header servo 2.54 mm 3 hàng | Nhiều đầu ra, dễ cắm servo | Không vừa stack 30.5 của FPV | Cánh bằng, VTOL |

**Đề xuất: Phương án A** cho phiên bản đầu (đúng khung bạn đã vẽ). Bản thiết kế chia vùng rõ ràng để sau này tách khối nguồn và IO ra bo riêng (phương án B) mà không phải vẽ lại phần lõi.

---

## 3. Phiên bản lắp ráp (variant) theo nhóm drone

Một PCB duy nhất, chọn linh kiện hàn (DNP = không hàn) tùy nhóm drone trong [README_COMPATIBILITY.md](README_COMPATIBILITY.md):

| Khối | **LITE** – FPV racing/freestyle | **STANDARD** – Long range, cánh bằng, VTOL, mapping | **FULL** – Nghiên cứu, companion, CAN |
|---|---|---|---|
| MCU, IMU1, OSD | ✅ | ✅ | ✅ |
| Baro DPS310 trên mạch | ✅ (thường bay không GPS) | DNP nếu dùng GEP‑M10‑DI | DNP nếu dùng GEP‑M10‑DI |
| IMU2 | DNP | ✅ | ✅ |
| Flash W25Q128 | ✅ | ✅ | ✅ |
| microSD | DNP | ✅ | ✅ |
| Buck 5V 3A | ✅ | ✅ | ✅ |
| Buck 9/12V | ✅ | ✅ | ✅ |
| Analog switch 2 camera | bỏ (1 camera) | bỏ | bỏ |
| CAN transceiver | DNP (dùng UART4) | DNP | ✅ |
| JST‑SH TELEM1 (RTS/CTS) | DNP (dùng pad) | ✅ | ✅ |
| Jumper JP_TEL5V (5V ra TELEM1) | đóng | đóng (radio) | **cắt** (máy tính nhúng có BEC ngoài) |
| Pad VBAT OUT → BEC ngoài | không dùng | tùy chọn | ✅ |
| Firmware chính | Betaflight | INAV / ArduPilot | ArduPilot / PX4 / tự viết |

Trong KiCad dùng tính năng **Variants / DNP** (thuộc tính `Do not populate`) để xuất BOM riêng cho từng bản.

---

## 4. Xếp lớp PCB (layer stack)

**Đã chốt: 4 lớp**, 1.6 mm, linh kiện 2 mặt. Mạch FC FPV thương mại thường dùng 6–8 lớp, nên với 4 lớp phải tuân thủ chặt các quy tắc dưới đây.

| Lớp | Tên KiCad | Vai trò | Quy tắc |
|---|---|---|---|
| L1 | F.Cu | Linh kiện mặt trên + tín hiệu | Tín hiệu nhanh (USB, SPI, SDMMC, video, thạch anh) ưu tiên đi ở đây, vì ngay dưới là GND liền |
| L2 | In1.Cu | **GND liền** | **Không đi dây**, không cắt rãnh. Chỉ có lỗ via |
| L3 | In2.Cu | **Nguồn + tín hiệu chậm** | Đảo đồng VBAT, 5V, 9V, 3V3 (đổ theo vùng, không phủ cả mạch). Tín hiệu chậm (UART, PWM, I2C, ADC) đi trong khe giữa các đảo. **Chỗ còn trống đổ GND**, đặc biệt dưới vùng IMU, video và các đường nhanh ở L4 |
| L4 | B.Cu | Linh kiện mặt dưới + tín hiệu | Đường nhanh ở L4 (SPI IMU, SDMMC, USB) phải chạy phía trên **vùng GND của L3**, không chạy qua đảo nguồn |

**Vì sao như vậy:** với stack‑up 4 lớp 1.6 mm phổ biến (ví dụ JLCPCB JLC04161H‑7628), L1–L2 và L3–L4 cách nhau một lớp prepreg mỏng khoảng 0.2 mm, còn L2–L3 cách nhau lõi dày khoảng 1.1 mm. Do đó L4 "nhìn thấy" L3 làm mặt tham chiếu chứ không phải L2. Nếu L3 dưới đường tín hiệu là GND, đường đó vẫn sạch.

**Thông số đề xuất:**
- Đồng ngoài 1 oz, đồng trong 0.5 oz (mặc định của nhà mạch). Đường VBAT lớn thì đổ đồng ở L1 + L4 song song với L3, nối nhiều via.
- Via thường 0.3/0.6 mm. Vùng quanh MCU LQFP‑100 dùng via 0.2/0.4 mm (nhà mạch phổ thông làm được với 4 lớp).
- Đường tín hiệu 0.15 mm, khoảng cách 0.15 mm. Tính trở kháng 90 Ω cho cặp USB bằng công cụ của nhà mạch theo đúng stack‑up đã chọn.

**Hệ quả với bố trí:**
- Chỉ còn khoảng 2.5 lớp để đi dây (L1, L4 và một phần L3). Phải đặt chân MCU hướng về đúng đầu nối (xem mục 12) để tránh dây phải vòng qua cả mạch.
- Đảo nguồn ở L3 nằm dưới vùng nguồn Z5 và Z7 (phía sau mạch). Phần trước và giữa mạch (MCU, IMU, SD, video) ở L3 chủ yếu là GND.
- Nếu đi dây không xong, có thể chuyển lên 6 lớp mà **không cần đặt lại linh kiện**: thêm 2 lớp trong (một GND, một tín hiệu), giữ nguyên vị trí.

---

## 5. Bản đồ phân vùng – mặt trên (Top)

> **Vẽ đúng tỉ lệ** theo kích thước courtyard thật của footprint KiCad ([README_PACKAGES.md](README_PACKAGES.md)).
> Mỗi ký tự ngang = 0.5 mm, mỗi dòng = 1 mm, số đầu dòng = toạ độ **y (mm) tính từ cạnh trước**. `o` = vùng cấm quanh lỗ vít (Ø6 mm), `.` = mạch trống, khung = vùng linh kiện.
> Đã kiểm tra bằng script: **không vùng nào chồng nhau, chạm lỗ vít hay ra ngoài viền**.

```
                          ↑ PHÍA TRƯỚC (mũi drone)
    x: 0mm      5mm       10mm      15mm      20mm      25mm      30mm      35mm
    |         |         |         |         |         |         |         |     
  0      .........+------------------++----------++--------------+.........
  1    .ooooooo...|                  ||   BOOT   ||              |...ooooooo.
  2  .ooooooooooo.|  Z6 PAD DJI x6   ||   KMR2   ||   Z6 RX 4P   |.ooooooooooo.
  3 ..ooooooooooo.|      HDZ 6P      |+----------+|   (SH1.0)    |.ooooooooooo..
  4 ..ooooooooooo.|     (SH1.0)      |+----------+|              |.ooooooooooo..
  5 ...ooooooooo..|                  ||  LEDx3   ||              |..ooooooooo...
  6 .....ooooo....+------------------++----------++--------------+....ooooo.....
  7 .+---------------++--------------------------------------+....+------------+
  8 .|               ||                                      |....|            |
  9 .|               ||                                      |....|            |
 10 .|               ||                                      |....|     Z6     |
 11 .|               ||                                      |....|    GPS     |
 12 .|               ||                                      |....|     6P     |
 13 .|      Z3       ||                                      |....|     SH     |
 14 .|     VIDEO     ||               Z1  MCU                |....|            |
 15 .|    AT7456E    ||            STM32H743VIT6             |....|            |
 16 .|   HTSSOP28    ||               LQFP-100               |....+------------+
 17 .|    +27MHz     ||             17.5 x 17.5              |....+------------+
 18 .|               ||             +VCAP +100nF             |....|            |
 19 .|      +LC      ||                                      |....|            |
 20 .|               ||                                      |....|     Z6     |
 21 .|               ||                                      |....|   TELEM1   |
 22 .|               ||                                      |....|     6P     |
 23 .|               ||                                      |....|     SH     |
 24 .|               ||                                      |....|            |
 25 .|               ||                                      |....|            |
 26 .+---------------++--------------------------------------+....+------------+
 27 .+----------+...............................................................
 28 .| LDO OSD  |.+----------------------++----------------------++----------+..
 29 .|   +FB    |.|                      ||                      ||    JP    |..
 30 .+----------+.|                      ||      Z5 BUCK 9V      |+----------+..
 31 .....ooooo....|    Z5 BUCK 5V 3A     ||        12V 2A        |....ooooo.....
 32 ...ooooooooo..|   HSOP-8 PowerPAD    ||   HSOP-8 PowerPAD    |..ooooooooo...
 33 ..ooooooooooo.|  + L 5x5 (SRP5030)   ||  + L 4x4 (SRN4018)   |.ooooooooooo..
 34 ..ooooooooooo.|     12 x 10.4 mm     ||     12 x 10.4 mm     |.ooooooooooo..
 35  .ooooooooooo.|                      ||                      |.ooooooooooo.
 36    .ooooooo...|                      ||                      |...ooooooo.
 37      .........+----------------------++----------------------+.........
                          ↓ PHÍA SAU (dây pin, ESC)
```

## 6. Bản đồ phân vùng – mặt dưới (Bottom)

> Nhìn **xuyên từ trên xuống** (cùng hệ toạ độ với mặt trên, không lật gương). Khi mở mặt B.Cu trong KiCad, hình sẽ bị lật trái ↔ phải.

```
                          ↑ PHÍA TRƯỚC
    x: 0mm      5mm       10mm      15mm      20mm      25mm      30mm      35mm
    |         |         |         |         |         |         |         |     
  0      .........+--------------------------++-------------+..............
  1    .ooooooo...|                          ||     SWD     |........ooooooo.
  2  .ooooooooooo.|                          ||   TC2030    |......ooooooooooo.
  3 ..ooooooooooo.|                          |+-------------+......ooooooooooo..
  4 ..ooooooooooo.|            Z4            |.....................ooooooooooo..
  5 ...ooooooooo..|         microSD          |+------------+........ooooooooo...
  6 .....ooooo....|       Molex 104031       ||   FLASH    |..........ooooo.....
  7 +-----------+.|       13.7 x 13.1        || WSON-8 6x5 |.+-----------------+
  8 |           |.|      slot -> FRONT       ||            |.|                 |
  9 |           |.|                          |+------------+.|                 |
 10 |           |.|                          |...............|       Z6        |
 11 |    Z8     |.|                          |+------------+.|      USB-C      |
 12 |    PAD    |.+--------------------------+|   USBLC6   |.|       HRO       |
 13 |   CAM1    |.............................+------------+.|     31-M-12     |
 14 |  (trống)  |....+-------+...+----------------+..........|  port -> RIGHT  |
 15 |    VTX    |....|  HSE  |...|                |.+------+.|                 |
 16 |    SA     |....| 8MHz  |...|                |.| BARO |.|                 |
 17 |   5V 9V   |....+-------+...|     Z2 IMU     |.|DPS310|.+-----------------+
 18 |    GND    |................|   (tam mach)   |.+------+...........+-------+
 19 |           |.+-----------+..|   IMU1 IMU2    |.+-------+..........|       |
 20 |           |.|    CAN    |..|    LDO IMU     |.|LDO 3V3|..........|       |
 21 |           |.|  HVSON-8  |..|                |.|SOT23-5|..........|  Z8   |
 22 |           |.|           |..|                |.+-------+..........|  PAD  |
 23 +-----------+.+-----------+..+----------------+....................|M5..S10|
 24 +-----------+.....+-------------------------+.+------------------+.|  LED  |
 25 |  Z8 PAD   |.....|                         |.|                  |.|  BZ   |
 26 |   UART4   |.....|       Z7 TVS SMA        |.|    USB diode     |.|  5V   |
 27 |   UART7   |.....|        VBAT div         |.|    Buzzer FET    |.|  GND  |
 28 |    I2C    |.....|         CURR RC         |.|      ADC RC      |.|       |
 29 |           |.....|                         |.|                  |.|       |
 30 +-----------+.....+-------------------------+.+------------------+.+-------+
 31 .....ooooo....+----------++----------------------++----------+....ooooo.....
 32 ...ooooooooo..|          ||                      ||          |..ooooooooo...
 33 ..ooooooooooo.|   VBAT   ||      Z7 ESC 8P       ||   VBAT   |.ooooooooooo..
 34 ..ooooooooooo.|   GND    ||        SH1.0         ||   OUT    |.ooooooooooo..
 35  .ooooooooooo.|          ||                      ||          |.ooooooooooo.
 36    .ooooooo...|          ||                      ||          |...ooooooo.
 37      .........+----------++----------------------++----------+.........
                          ↓ PHÍA SAU
```

**Vùng trống `.` dưới MCU** (quanh Z2, x 9–29, y 7–27): dành cho **tụ decoupling 100 nF của MCU**, đặt ngay dưới chân VDD qua via. Thạch anh HSE đặt ở mặt dưới, sát cạnh MCU có chân PH0/PH1 → khi xoay MCU, **cạnh chứa PH0/PH1 (chân 12–13) phải nằm phía trái**.

---

## 7. Chi tiết từng vùng

Toạ độ (x, y) tính bằng mm, góc trước‑trái = (0, 0).

| Vùng | Mặt | Toạ độ (x0–x1, y0–y1) | Linh kiện | Quy tắc quan trọng |
|---|---|---|---|---|
| **Z1 MCU** | Top | 9.2–28.8, 7.2–26.8 | STM32H743VIT6 (LQFP‑100), VCAP, tụ 0402 phía trên | Tụ 100 nF còn lại đặt mặt dưới, ngay dưới chân VDD. Cạnh PH0/PH1 hướng sang trái |
| **HSE** | Bottom | 8.4–13.0, 13.6–17.6 | Thạch anh 8 MHz 3225 + 2 tụ tải | Ngay dưới chân PH0/PH1, bao vòng GND, không đi dây khác bên dưới |
| **Z2 IMU** | Bottom | 14.5–23.5, 14.5–23.5 (**tâm mạch**) | IMU1 tại (19, 19), IMU2, LDO IMU | Cấm via và tín hiệu nhanh trong vùng. Cách buck (mặt trên, y ≥ 27.6) khoảng 4 mm theo phương ngang và cách độ dày mạch → **GND liền ở L2**, và L3 dưới vùng IMU **đổ GND** (không đặt đảo nguồn) |
| **Baro** | Bottom | 24.0–28.2, 15.0–18.6 | DPS310 (tùy chọn) | Che xốp. Xa buck |
| **Z3 Video** | Top | 0.5–8.8, 7.2–27.2 | AT7456E dọc theo cạnh trái, 27 MHz, LC lọc (1 camera, không có switch) | Pad CAM/VTX ở **mặt dưới ngay bên dưới** (Z8 trái) → via ngắn |
| **LDO OSD** | Top | 0.6–6.6, 27.4–31.0 | LDO/ferrite cấp riêng cho AT7456E | |
| **Z4 Lưu trữ & debug** | Bottom | 7.0–28.4, 0–14.2 | microSD (khe ra **cạnh trước**), flash WSON, 5 pad SWD, USBLC6 | SDMMC đi ở L4 (cùng mặt với khe SD), L3 bên dưới là GND. USBLC6 sát USB‑C |
| **Z5 Nguồn** | Top | 7.0–31.0, 27.6–38.0 | Buck 5V (trái), buck 9/12V (phải), JP1 chọn 9V/12V, JP_VTXV chọn 5V/9V cho cổng VTX digital | Vùng chật nhất (~100 %): đưa tụ ra + điện trở FB xuống mặt dưới nếu cần. Via nhiệt dưới PowerPAD |
| **LDO 3V3** | Bottom | 24.0–28.4, 19.0–23.0 | AP2112K‑3.3 | Gần MCU, ra đảo 3V3 trên L3 |
| **Z6 IO** | Top trước | 7.0–31.0, 0–6.6 | 6 pad VTX digital (2 hàng × 3, bước 2.5 mm), nút BOOT, LED, RX 4P | Miệng đầu RX hướng ra **cạnh trước**, pad VTX sát mép để hàn dây |
| **Z6 IO** | Top phải | 31.2–38.0, 7.2–27.2 | GPS 6P (GEP‑M10‑DI), TELEM1 6P | Miệng đầu nối hướng ra **cạnh phải** |
| **Z6 USB** | Bottom phải | 28.6–38.0, 7.0–17.6 | USB‑C | Miệng hướng ra **cạnh phải** |
| **Z7 ESC & pin** | Bottom sau | 7.0–31.0, 24.2–38.0 | ESC 8P, TVS, chia áp VBAT, RC lọc CURR, pad VBAT/GND, pad VBAT OUT | Đầu ESC hướng **xuống/sau** |
| **Z8 Pad** | Bottom trái + phải | trái 0–6.6, 7.2–31.0 · phải 33.4–38.0, 18.0–31.0 | Pad CAM/VTX/SA/5V/9V, UART4/UART7/I2C, M5–S10/LED/BZ | Pad 1.5 × 1.5 mm, bước 2.5 mm, in nhãn rõ |
| **CAN** | Bottom | 7.0–13.6, 19.0–23.6 | TJA1051 HVSON‑8 | Pad CAN_H/CAN_L ở Z8 trái |

---

## 8. Bố trí đầu nối theo cạnh mạch

| Cạnh | Mặt trên | Mặt dưới | Lý do |
|---|---|---|---|
| **Trước** | Pad VTX digital (thứ tự DJI), nút BOOT, LED, RX 4P | Khe microSD | Rút thẻ SD và nhìn LED dễ khi đã lắp lên khung |
| **Trái** | (Z3 Video – không có đầu nối) | Pad CAM, VTX, SA, 5V, 9V, UART4, UART7, I2C, CAN | Video gom 1 phía, ngay dưới AT7456E |
| **Phải** | GPS 6P, TELEM1 6P | USB‑C, pad M5–S10, LED, BZ | Dây GPS/máy tính nhúng gom 1 phía; cắm USB từ cạnh phải |
| **Sau** | (Nguồn – không có đầu nối) | ESC 8P, pad VBAT/GND, pad VBAT OUT | Dây pin và ESC đi ra phía sau như các FC phổ biến |

> **Thay đổi so với bản trước:** GPS và TELEM1 chuyển sang **JST‑SH 1.0 mm 6 pin** (GH 6 pin dài 12 mm không vừa cạnh phải). USB‑C chuyển xuống mặt dưới, cạnh phải. Bỏ nút RESET. Camera và VTX analog dùng **pad hàn** thay cho đầu nối.

---

## 9. Quy tắc GND, đi dây và nhiệt

**GND**
- **Một mặt GND liền**, không cắt rãnh chia "GND analog / GND digital". Tách nhiễu bằng **vị trí đặt linh kiện** (vùng ①–⑧), không bằng cách cắt GND.
- Mỗi chân GND của linh kiện có via riêng xuống L2 (và vùng GND ở L3). Khâu via GND (stitching) dọc cạnh mạch và quanh vùng nguồn, cách nhau khoảng 3–5 mm.

**Đi dây**
| Tín hiệu | Lớp | Ghi chú |
|---|---|---|
| SPI IMU | L4 (IMU ở mặt dưới), ngắn nhất | L3 bên dưới là GND. Không chạy song song với PWM motor |
| SDMMC | Ra khỏi MCU ở L1, via một lần xuống L4 gần khe SD | Nhóm 6 dây, lệch chiều dài ≤ 5 mm, L3 bên dưới là GND |
| USB D+/D− | L4 (USB‑C ở mặt dưới), 1 cặp via lên MCU | Cặp vi sai 90 Ω, via cặp đặt cạnh via GND |
| Video | L1 | Có GND L2 bên dưới, cách xa SW node của buck ≥ 5 mm |
| PWM motor | L3 (khe giữa đảo nguồn) hoặc L4 | Đi từ MCU về cạnh sau/phải, tránh vùng IMU |
| VBAT, 5V, 9V | Đảo đồng L3 + đồng song song ở L1/L4 | Đường ≥ 1 mm cho 2–3 A, nhiều via song song |
| Thạch anh HSE/27 MHz | L1 | Ngắn, bao GND, không đi dây khác cạnh |

**Nhiệt**
- 2 buck có thể toả tổng ≈ 2–3 W lúc VTX digital chạy hết công suất → đồng rộng + via nhiệt, không đặt IMU/baro ngay phía dưới vùng ⑤.
- Baro DPS310 nhạy nhiệt và luồng gió → đặt xa buck, che xốp hở.
- MCU H743 chạy 480 MHz ~ 0.3–0.5 W: đổ GND dưới chip với via.

---

## 10. Chiều cao linh kiện & cơ khí

| Vùng | Linh kiện cao nhất | Chiều cao gợi ý |
|---|---|---|
| Top – nguồn | Cuộn cảm SRP5030T (5V) / SRN4018 (9V) | 2.8 mm / 1.8 mm |
| Top – IO | JST‑SH (RX, GPS, TELEM1) | ≈ 3 mm |
| Bottom – USB | USB‑C HRO TYPE‑C‑31‑M‑12 | ≈ 3.2 mm |
| Bottom – ESC | JST‑SH 8P | ≈ 3 mm |
| Bottom – SD | Khe microSD Molex 104031 | 1.42 mm |
| Bottom – IMU | IMU, LDO | < 1 mm |

- Stack FPV thường dùng trụ cao 5–8 mm → linh kiện mặt dưới không vượt quá ~ 4 mm để không chạm ESC.
- Dùng **gromet cao su** ở 4 lỗ, giữ vòng ≥ 1 mm không có linh kiện quanh lỗ (vòng Ø4 mm trong Edge.Cuts đã có).
- In silkscreen: **mũi tên hướng bay**, trục IMU, tên cổng (TX1/RX1…), cực VBAT, 9V/12V.

---

## 11. Áp dụng vào KiCad

1. **Schematic phân cấp** – mỗi vùng là 1 sheet, đặt tên trùng vùng:
   `01_MCU` · `02_Sensors` · `03_Video` · `04_Storage_Debug` · `05_Power` · `06_IO` · `07_ESC_Battery` · `08_Expansion`
2. **Gom footprint theo sheet:** sau khi *Update PCB from Schematic*, bôi đen một khối trong schematic (cross‑probe) thì các footprint tương ứng được chọn bên PCB. Kéo cả cụm vào đúng vùng. Tên menu khác nhau theo phiên bản KiCad.
3. Vẽ **Rule Area (keepout)**:
   - Vùng IMU: cấm via và đường tín hiệu lạ ở L4, cấm đảo nguồn ở L3 trong bán kính ~ 4 mm
   - Quanh lỗ vít Ø5 mm: cấm linh kiện
   - Dưới thạch anh: cấm đường tín hiệu
4. **Net class**: `POWER` (0.6–1.5 mm), `USB` (vi sai), `VIDEO`, `DEFAULT` (0.15 mm).
5. Thiết lập **Board Setup → Physical Stackup** 4 lớp theo mục 4, đặt In1.Cu là *plane* GND.
6. Dùng **Groups** (Ctrl+G) để khóa từng vùng sau khi đặt xong.
7. Xuất 3D (`View → 3D Viewer`) để kiểm tra chiều cao với ESC/khung.

---

## 12. Thứ tự đặt linh kiện

1. ☐ Lỗ vít, đầu nối ở cạnh (USB, ESC, GPS, TELEM, DJI, CAM) – **cố định trước**, vì chúng quyết định cơ khí.
2. ☐ IMU1 tại tâm (mặt dưới), IMU2 cạnh đó.
3. ☐ MCU tại tâm (mặt trên) – xoay sao cho nhóm chân SPI1 hướng về IMU, SDMMC hướng về khe SD, PWM hướng về cạnh sau/phải.
4. ☐ Tụ decoupling, thạch anh quanh MCU.
5. ☐ Vùng nguồn ⑤, rồi vùng video ③.
6. ☐ Lưu trữ ④, CAN và pad mở rộng ⑧.
7. ☐ Đi dây theo thứ tự: nguồn → thạch anh → USB → SPI IMU → SDMMC → video → UART/PWM → còn lại.
8. ☐ Đổ GND, khâu via, DRC, kiểm tra 3D.

> 💡 Sau bước 3 nên **cập nhật lại pin map** (README thiết kế, mục 5): đổi chân có cùng chức năng sang cạnh MCU gần với đầu nối của nó. Ví dụ UART nào ở cạnh phải chip thì gán cho GPS/TELEM. Như vậy dây ngắn và ít via hơn. Nhớ kiểm tra AF trong CubeMX mỗi khi đổi chân.
