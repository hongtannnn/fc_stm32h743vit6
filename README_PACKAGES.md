# Đóng gói (package) & footprint KiCad cho từng linh kiện

> Tài liệu thứ 4 trong bộ: [Thiết kế](README_FC_H743_DESIGN.md) · [Tương thích](README_COMPATIBILITY.md) · [Phân vùng PCB](README_LAYOUT.md) · **Footprint**.
> Mở bằng **Ctrl + Shift + V**.
>
> - Tên footprint là tên trong **thư viện chuẩn KiCad 10** đã cài trên máy (`C:\Program Files\KiCad\10.0\share\kicad\footprints`). Mình đã kiểm tra từng footprint có trong thư viện.
> - Cột **Courtyard** là kích thước vùng chiếm chỗ (dài × rộng, mm), đo trực tiếp từ lớp `F.CrtYd` của footprint. Đây là con số dùng để chia vùng trong [README_LAYOUT.md](README_LAYOUT.md).
> - Trước khi đặt hàng, **luôn đối chiếu footprint với bản vẽ "Recommended land pattern" trong datasheet** của đúng mã linh kiện bạn mua.

---

## Mục lục
1. [Nguyên tắc chọn đóng gói](#1-nguyên-tắc-chọn-đóng-gói)
2. [IC chính & cảm biến](#2-ic-chính--cảm-biến)
3. [Nguồn](#3-nguồn)
4. [Đầu nối](#4-đầu-nối)
5. [Thạch anh, nút bấm, LED, jumper, pad](#5-thạch-anh-nút-bấm-led-jumper-pad)
6. [Linh kiện thụ động](#6-linh-kiện-thụ-động)
7. [Footprint tự thêm (không có trong thư viện chuẩn)](#7-footprint-tự-thêm-không-có-trong-thư-viện-chuẩn)
8. [Ngân sách diện tích](#8-ngân-sách-diện-tích)
9. [Cách thêm footprint vào KiCad](#9-cách-thêm-footprint-vào-kicad)

---

## 1. Nguyên tắc chọn đóng gói

| Nguyên tắc | Lý do |
|---|---|
| Ưu tiên gói **có sẵn trong thư viện KiCad** | Ít sai sót land pattern, đỡ tự vẽ |
| Ưu tiên mã **phổ biến, có trên LCSC/JLCPCB** | Dễ mua, dễ cho nhà mạch hàn hộ (PCBA) |
| Thụ động **0402** cho tín hiệu & decoupling, **0603/0805/1206** cho tụ lớn và điện áp cao | Mạch 38×38 rất chật; 0402 vẫn hàn tay được bằng kính lúp |
| Gói **có chân nhìn thấy** (SOT, TSSOP, LQFP) cho IC chính khi có thể | Dễ kiểm tra mối hàn |
| Gói không chân (LGA, WSON, HVSON) chỉ khi bắt buộc | Cần stencil + bếp hàn/khò nhiệt |
| Đầu nối **JST‑SH 1.0 mm** cho FPV, **JST‑GH 1.25 mm** khi cần chuẩn Pixhawk | SH nhỏ hơn GH khoảng 20 %, cáp FPV (DJI, GPS GEPRC, ELRS) đều dùng SH |

---

## 2. IC chính & cảm biến

| Ref | Linh kiện | Mã đề xuất | Package | Footprint KiCad | Courtyard (mm) | Ghi chú |
|---|---|---|---|---|---|---|
| U1 | MCU | **STM32H743VIT6** | LQFP‑100, 14×14, pitch 0.5 | `Package_QFP:LQFP-100_14x14mm_P0.5mm` | 17.5 × 17.5 | Symbol `MCU_ST_STM32H7:STM32H743VITx` đã có trong sơ đồ |
| U2 | IMU1 | **ICM‑42688‑P** | LGA‑14, 2.5×3.0, pitch 0.5 | Footprint riêng: `symbol_footprint/ICM-42688-P/PQFN50P300X250X97-14N` | 3.5 × 3.0 | Thư viện chuẩn **không có** footprint cho ICM‑42688‑P → dùng bản bạn đã tải |
| U3 | IMU2 (tùy chọn) | **BMI270** | LGA‑14, 2.5×3.0, pitch 0.5 | `Package_LGA:Bosch_LGA-14_3x2.5mm_P0.5mm` | 3.8 × 3.3 | Hoặc ICM‑42688‑P thứ hai (cùng footprint U2). Hai IMU khác thứ tự chân → **không** dùng chung 1 footprint |
| U4 | Baro (tùy chọn) | **DPS310XTSA1** | VLGA‑8, 2.0×2.5, pitch 0.65 | `Package_LGA:Bosch_LGA-8_2x2.5mm_P0.65mm_ClockwisePinNumbering` | 3.3 × 2.8 | Cùng kích thước/pitch với DPS310. ⚠️ **Phải đối chiếu thứ tự chân** với datasheet DPS310 (trang Package Dimensions), nếu lệch thì tự vẽ |
| U5 | OSD | **AT7456E** | **HTSSOP‑28** (có pad tản nhiệt), 4.4×9.7, pitch 0.65 | Footprint riêng `SOP65P637X110-28N` (có pad 29 = 2.85×6.7) **hoặc** `Package_SO:TSSOP-28-1EP_4.4x9.7mm_P0.65mm_EP2.85x6.7mm` | 8.2 × 10.3 | Datasheet AT7456E ghi gói **HTSSOP28** → bắt buộc có pad giữa, nối **GND**. Footprint MAX7456 bạn đã có dùng được (cùng pad EP) |
| U6 | Flash (tùy chọn) | **W25Q128JVPIQ** (WSON 6×5) | WSON‑8 6×5 | `Package_SON:WSON-8-1EP_6x5mm_P1.27mm_EP3.4x4mm` | 6.9 × 5.5 | Bản dễ hàn tay hơn: **W25Q128JVSIQ** SOIC‑8 208 mil → `Package_SO:SOIC-8_5.3x5.3mm_P1.27mm` (9.3 × 5.9, chiếm gấp rưỡi chỗ) |
| U7 | ESD USB | **USBLC6‑2SC6** | SOT‑23‑6 | `Package_TO_SOT_SMD:SOT-23-6` | 4.1 × 3.5 | Sát đầu USB‑C |
| U8 | CAN transceiver (tùy chọn) | **TJA1051TK/3** (hoặc TCAN1051HVDRB) | HVSON‑8 3×3 | `Package_SON:HVSON-8-1EP_3x3mm_P0.65mm_EP1.6x2.4mm` | 4.6 × 3.5 | Footprint này lấy đúng theo datasheet TJA1051. Bản SOIC‑8 to hơn nhiều |
| U9 | ~~Switch video 2 camera~~ – **bỏ** (đã chốt 1 camera) | ~~TS5A3159DCKR~~ | SC‑70‑6 (SOT‑363) | `Package_TO_SOT_SMD:SOT-363_SC-70-6` | 2.9 × 2.4 | Điều khiển bằng PINIO2 |
| Q1 | Buzzer driver | **2N7002** (hoặc MMBT3904) | SOT‑23 | `Package_TO_SOT_SMD:SOT-23` | 3.9 × 3.4 | + diode chặn ngược SOD‑323 |

---

## 3. Nguồn

| Ref | Linh kiện | Mã đề xuất | Package | Footprint KiCad | Courtyard (mm) | Ghi chú |
|---|---|---|---|---|---|---|
| U10 | Buck 5V 3A | **TPS54360BDDAR** (60 V, 3.5 A) – đã chốt | HSOP‑8 PowerPAD (TI "DDA") | `Package_SO:TI_SO-PowerPAD-8_ThermalVias` | 7.5 × 5.6 | Cần mạch bù ngoài (RC ở chân COMP, khoảng 3 linh kiện 0402) và điện trở RT đặt tần số. Đề xuất 600 kHz. TPS54560BDDAR (5 A) cùng chân, thay thẳng được |
| U11 | Buck 9V/12V 2A | **TPS54360BDDAR** (cùng IC với U10) | HSOP‑8 PowerPAD | `Package_SO:TI_SO-PowerPAD-8_ThermalVias` | 7.5 × 5.6 | Dùng chung IC với U10 để đỡ phải mua 2 loại. Jumper hàn đổi điện trở FB để chọn 9V/12V |
| L1 | Cuộn cảm buck 5V | Họ **SRP5030T**, khoảng **6.8 µH** (tính cho 25.2 V → 5 V, 600 kHz, gợn 30 %) | SMD 5×5 | `Inductor_SMD:L_Bourns_SRP5030T` | 7.0 × 5.7 | Isat ≥ 4.5 A. Chốt giá trị bằng TI WEBENCH hoặc công thức trong datasheet TPS54360B |
| L2 | Cuộn cảm buck 9/12V | Khoảng **10–15 µH** (25.2 V → 9 V, 600–800 kHz) | SMD 4×4 nếu tìm được loại Isat ≥ 2.5 A, không thì 5×5 | `Inductor_SMD:L_Bourns-SRN4018` (4×4) hoặc `L_Bourns_SRP5030T` (5×5) | 5.1 × 4.5 / 7.0 × 5.7 | Cuộn 4×4 thường có Isat thấp, cần kiểm tra. Dùng 5×5 thì vùng buck 9V đầy khoảng 100 %, phải đưa tụ ra xuống mặt dưới như buck 5V |
| U12 | LDO 3.3V chính | **AP2112K‑3.3** (600 mA) | SOT‑23‑5 | `Package_TO_SOT_SMD:SOT-23-5` | 4.1 × 3.5 | Đã có trong sơ đồ |
| U13 | LDO 3.3V IMU (low‑noise) | **LP5907MFX‑3.3** hoặc **TLV75533PDBVR** | SOT‑23‑5 | `Package_TO_SOT_SMD:SOT-23-5` | 4.1 × 3.5 | Cùng footprint với U12 nên có thể thay thế cho nhau |
| U14 | LDO 3.3V cho OSD (tùy chọn) | AP2112K‑3.3 | SOT‑23‑5 | `Package_TO_SOT_SMD:SOT-23-5` | 4.1 × 3.5 | Hoặc chỉ dùng ferrite + tụ từ 3V3 chính |
| D1 | TVS VBAT | **SMAJ28A** (chặn 28 V, kẹp ≈ 45 V) | SMA (DO‑214AC) | `Diode_SMD:D_SMA` | 7.0 × 3.5 | Gói SMB khỏe hơn (400 W → 600 W) nhưng to hơn |
| D2 | Diode OR USB 5V | **B5819WS** / PMEG2010 | SOD‑323 | `Diode_SMD:D_SOD-323` | 3.2 × 1.9 | Chặn 5V BEC cấp ngược ra cổng USB |
| F1 | Cầu chì VBAT OUT (tùy chọn) | PTC/fuse 3–5 A | 1206 | `Fuse:Fuse_1206_3216Metric` | 4.6 × 2.3 | Hoặc đặt cầu chì trên dây ra BEC ngoài |

---

## 4. Đầu nối

| Ref | Chức năng | Mã | Footprint KiCad | Courtyard (mm) | Ghi chú |
|---|---|---|---|---|---|
| J1 | USB‑C | **HRO TYPE‑C‑31‑M‑12** (16 pin, USB 2.0) | `Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12` | 10.6 × 9.4 | Rất phổ biến trên LCSC. Thay thế: GCT USB4105 (`USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`, 10.6 × 8.9) |
| J2 | microSD | **Molex 104031‑0811** (push‑pull, cao 1.42 mm, có chân phát hiện thẻ) | `Connector_Card:microSD_HC_Molex_104031-0811` | 13.7 × 13.1 | Nhỏ nhất trong các khe có sẵn trong thư viện. Hirose DM3D‑SF tương đương (13.8 × 13.0). Tránh DM3AT (15.7 × 17.7) |
| J3 | ESC 4‑in‑1 | JST **SM08B‑SRSS‑TB** (SH 8P) | `Connector_JST:JST_SH_SM08B-SRSS-TB_1x08-1MP_P1.00mm_Horizontal` | 11.8 × 6.6 | Mặt dưới, cạnh sau |
| J4 | VTX digital (BETAFPV P1 / DJI / Walksnail / HDZero) | **6 pad hàn** theo thứ tự cáp DJI: VIN, GND, TX, RX, GND, SBUS | `TestPoint:TestPoint_Pad_1.5x1.5mm` ×6, xếp 2 hàng × 3, bước 2.5 mm | ≈ 8 × 5.5 | Mặt trên, cạnh trước. VIN qua JP_VTXV (5V cho P1). Không cần đầu cắm |
| J5 | GPS (GEP‑M10‑DI) | JST **SM06B‑SRSS‑TB** (SH 6P) | `Connector_JST:JST_SH_SM06B-SRSS-TB_1x06-1MP_P1.00mm_Horizontal` | 9.8 × 6.6 | **Đổi từ GH sang SH** để cắm được cáp FPV. Thứ tự chân theo cáp của module |
| J6 | TELEM1 (máy tính nhúng) | JST **SM06B‑SRSS‑TB** (SH 6P) | như J5 | 9.8 × 6.6 | Giữ thứ tự chân Pixhawk (5V, TX, RX, CTS, RTS, GND). Bản GH (`JST_GH_SM06B-GHS-TB…`, 12.0 × 6.4) không đủ chỗ trên 38×38 |
| J7 | Receiver | JST **SM04B‑SRSS‑TB** (SH 4P) | `Connector_JST:JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal` | 7.8 × 6.6 | |
| J8 | SWD (đã chốt) | **5 pad hàn** 3V3, SWDIO, SWCLK, NRST, GND | `TestPoint:TestPoint_Pad_1.0x1.0mm` ×5, bước 2 mm | ≈ 10 × 2 | Hàn dây sang ST‑Link V2 (bản clone rẻ dùng được). Không cần cáp Tag‑Connect |
| — | Pad camera, VTX analog, servo M5–S10, UART phụ, CAN, LED, buzzer | Pad hàn | `TestPoint:TestPoint_Pad_1.5x1.5mm` (2.5 × 2.5) hoặc `Connector_Wire:SolderWirePad_1x01_SMD_1.5x3mm` (2.0 × 3.5) | — | Pad thay cho đầu nối để tiết kiệm chỗ |
| — | VBAT/GND, VBAT OUT | Pad hàn dây lớn | `Connector_Wire:SolderWirePad_1x01_SMD_2x4mm` | ~2.5 × 4.5 | Dây pin chính nối ở ESC, FC chỉ cần pad nhỏ |

---

## 5. Thạch anh, nút bấm, LED, jumper, pad

| Ref | Linh kiện | Mã đề xuất | Footprint KiCad | Courtyard (mm) | Ghi chú |
|---|---|---|---|---|---|
| Y1 | HSE 8 MHz | Thạch anh 3225, CL 10–12 pF (vd Yangxing X322508MOB4SI) | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | 4.2 × 3.5 | 4 chân: 2 chân tín hiệu + 2 chân GND |
| Y2 | 27 MHz cho AT7456E | Thạch anh 3225 27 MHz | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | 4.2 × 3.5 | Theo sơ đồ mẫu trong datasheet AT7456E |
| SW1 | Nút BOOT | **C&K KMR221G** | `Button_Switch_SMD:SW_Push_1P1T_NO_CK_KMR2` | 5.6 × 3.6 | Bỏ nút RESET để tiết kiệm chỗ (rút/cắm USB thay cho reset); vẫn có NRST ở pad SWD |
| D3–D5 | LED trạng thái + LED nguồn | LED 0603 | `LED_SMD:LED_0603_1608Metric` | 3.0 × 1.5 | |
| JP1 | Chọn 9V/12V | Jumper hàn 2 pad **mặc định đóng = 9V** | `Jumper:SolderJumper-2_P1.3mm_Bridged_RoundedPad1.0x1.5mm` | 3.3 × 2.5 | Nối tắt điện trở 38.3 kΩ ở FB. Cắt → 12V (chỉ với 6S) |
| JP5 | `JP_VTXV`: nguồn VIN cổng VTX digital | Jumper hàn 3 pad **mặc định hở** | `Jumper:SolderJumper-3_P1.3mm_Open_RoundedPad1.0x1.5mm_NumberLabels` | 4.6 × 2.5 | Nối 1‑2 = 5V (BETAFPV P1), nối 2‑3 = 9V/12V (DJI, Walksnail, HDZero). In nhãn rõ trên silkscreen |
| JP2 | `JP_TEL5V` (5V ra TELEM1) | Jumper hàn 2 pad **mặc định đóng** | `Jumper:SolderJumper-2_P1.3mm_Bridged_RoundedPad1.0x1.5mm` | 3.3 × 2.5 | Cắt khi dùng máy tính nhúng có BEC ngoài |
| JP3 | UART4 ⇄ CAN | Jumper hàn 3 pad (×2) | `Jumper:SolderJumper-3_P1.3mm_Open_RoundedPad1.0x1.5mm_NumberLabels` | 4.6 × 2.5 | Hoặc chỉ cần không hàn U8 |
| JP4 | 120 Ω CAN | Jumper hàn 2 pad | như JP1 | 3.3 × 2.5 | |

---

## 6. Linh kiện thụ động

| Loại | Giá trị | Kích thước | Footprint KiCad | Courtyard (mm) |
|---|---|---|---|---|
| Tụ decoupling 100 nF (VDD MCU, IMU, baro, OSD, flash) | 100 nF 16V X7R | **0402** | `Capacitor_SMD:C_0402_1005Metric` | 1.8 × 0.9 |
| Tụ 1 µF (VDDA, LDO) | 1 µF 16V | 0402 | `Capacitor_SMD:C_0402_1005Metric` | 1.8 × 0.9 |
| VCAP1/VCAP2 MCU | 2.2 µF 10V X7R | 0402 hoặc 0603 | `Capacitor_SMD:C_0603_1608Metric` | 3.0 × 1.5 |
| Tụ 4.7–10 µF trên ray 3V3 | 10 µF 10V | 0603 | `Capacitor_SMD:C_0603_1608Metric` | 3.0 × 1.5 |
| Tụ ra buck 5V | 22 µF 10V | 0805 | `Capacitor_SMD:C_0805_2012Metric` | 3.4 × 2.0 |
| Tụ ra buck 9/12V | 10 µF 25V | 0805 | `Capacitor_SMD:C_0805_2012Metric` | 3.4 × 2.0 |
| Tụ vào buck (VBAT) | 4.7–10 µF **50V** X7R | **1206** | `Capacitor_SMD:C_1206_3216Metric` | 4.6 × 2.3 |
| Điện trở (pull‑up, chia áp, FB, CC USB) | — | 0402 | `Resistor_SMD:R_0402_1005Metric` | 1.9 × 0.9 |
| Ferrite bead (VDDA, nguồn camera, OSD) | 600 Ω @ 100 MHz | 0603 | `Inductor_SMD:L_0603_1608Metric` | 3.0 × 1.5 |

> Tụ gốm bị **giảm điện dung khi có điện áp DC** (DC bias): tụ 10 µF 0805 6.3V chạy ở 5V có thể chỉ còn 3–4 µF. Chọn điện áp định mức ≥ 2 lần điện áp làm việc. Với 6S (25.2V), tụ vào **50V** là đủ.

### Lắp ráp: JLCPCB hàn gì, tự hàn gì

Đã chốt: đặt mạch 4 lớp ở JLCPCB, **linh kiện khó nhờ JLCPCB hàn**, phần còn lại tự hàn.

| Nhờ JLCPCB hàn (khó hàn tay) | Lý do | Tự hàn được |
|---|---|---|
| IMU ICM‑42688‑P, BMI270, baro DPS310 (LGA) | Chân nằm dưới chip, chỉ hàn được bằng reflow | Đầu JST‑SH, pad dây, nút BOOT |
| STM32H743 LQFP‑100 bước 0.5 mm | Hàn tay được (kéo mỏ) nhưng dễ chạm chân | Điện trở, tụ 0402 nếu bạn quen tay (khó), tốt hơn để JLCPCB hàn hết thụ động |
| AT7456E, buck TPS54360B, flash WSON (có pad nhiệt dưới chip) | Cần hàn pad nhiệt dưới chip | LED, tụ hóa, dây pin |
| USB‑C 16 pin, khe microSD | Chân nhỏ, sát nhau | |

**Cần lưu ý khi đặt hàng:**
- Mạch có **linh kiện ở cả hai mặt** (IMU, flash, USB‑C, SD ở mặt dưới; MCU, buck, AT7456E ở mặt trên), nên cần chọn gói lắp ráp **hai mặt** của JLCPCB. Gói rẻ nhất thường chỉ lắp một mặt. Kiểm tra điều kiện và báo giá hiện tại trên trang JLCPCB.
- Ưu tiên linh kiện **"Basic" trong thư viện JLCPCB/LCSC** (không tốn phí nạp linh kiện). Linh kiện "Extended" (như TPS54360B, ICM‑42688‑P) mỗi mã tốn thêm một khoản phí nhỏ.
- Thêm trường `LCSC` (mã linh kiện LCSC, dạng `Cxxxxx`) vào từng linh kiện trong KiCad để xuất BOM và file vị trí (CPL) đúng định dạng JLCPCB.
- Linh kiện tự hàn thì đánh dấu **DNP** hoặc bỏ khỏi BOM gửi JLCPCB.

---

## 7. Footprint tự thêm (không có trong thư viện chuẩn)

| Linh kiện | Có sẵn trong dự án? | Việc cần làm |
|---|---|---|
| ICM‑42688‑P | ✅ `symbol_footprint/ICM-42688-P/` (symbol + footprint + 3D) | Thêm vào thư viện dự án (mục 9). Kiểm tra pad với hình *Land pattern* trong datasheet |
| AT7456E | ✅ dùng footprint MAX7456 `symbol_footprint/MAX7456EUI_/` | Symbol MAX7456 tương thích chân với AT7456E. Kiểm tra pad EP |
| DPS310 | ⚠️ dùng tạm Bosch LGA‑8 | Đối chiếu số chân. Nếu lệch, tải footprint DPS310 từ SnapEDA/Ultra Librarian giống cách bạn làm với ICM‑42688‑P |
| Logo, mũi tên hướng bay, trục IMU | — | Vẽ trên Silkscreen hoặc dùng `Image Converter` của KiCad |

---

## 8. Ngân sách diện tích

Tổng courtyard của linh kiện trong từng vùng, so với diện tích vùng trong bản đồ mới ([README_LAYOUT.md](README_LAYOUT.md), mục 5–6). **Tỉ lệ lấp đầy ≤ 70 %** thì đi dây thoải mái. 70–90 % là chật, với 4 lớp phải đặt chân MCU hướng đúng đầu nối mới đi dây được. Trên 90 % thì phải dời bớt linh kiện.

| Mặt | Vùng | Linh kiện chính (courtyard) | Tổng ≈ (mm²) | Diện tích vùng (mm²) | Lấp đầy |
|---|---|---|---|---|---|
| Top | Z1 MCU | LQFP‑100 (306) + ~6 tụ 0402/0603 trên mặt trên | ~325 | 19.6 × 19.6 = 384 | 85 % |
| Top | Z3 Video | AT7456E (84) + 27 MHz (15) + ~12 thụ động 0402 (22) + 2 ferrite (9) | ~130 | 8.3 × 20 = 166 | 78 % (đã bỏ switch) |
| Top | Z5 Buck 5V | HSOP‑8 (42) + L 5×5 (40) + 2× tụ 1206 (21) + 2× 0805 (14) + ~5 thụ động 0402 (9) | ~126 | 12 × 10.4 = 125 | **~100 %** ⚠️ |
| Top | Z5 Buck 9/12V | HSOP‑8 (42) + L 4×4 (23) + 2× 1206 (21) + 2× 0805 (14) + ~6 0402 (10) | ~110 | 125 | 88 % |
| Top | Z6 trước | 6 pad VTX (44) + RX 4P (51) + nút (20) + 3 LED + R (15) | ~130 | 24 × 6.6 = 158 | 82 % |
| Top | Z6 phải | GPS 6P (65) + TELEM 6P (65) | ~130 | 6.8 × 20 = 136 | 95 % (như trên) |
| Bottom | Z2 IMU | 2 IMU (23) + LDO (14) + ~8 thụ động (14) | ~51 | 9 × 9 = 81 | 63 % ✅ |
| Bottom | Z4 | microSD (179) + flash (38) + 5 pad SWD (20) + USBLC6 (14) | ~251 | ~310 | 81 % |
| Bottom | Z7 | ESC 8P (78) + TVS (25) + 2 cặp pad VBAT (45) + chia áp/RC (10) | ~158 | ~250 | 63 % ✅ |

**Kết luận:** mạch 38×38 **chứa được hết** nếu:
1. Dùng **thụ động 0402**. Mạch **4 lớp** (đã chốt) đủ chỗ đặt linh kiện. Phần khó là đi dây, xem quy tắc ở [README_LAYOUT.md](README_LAYOUT.md) mục 4.
2. Đặt **tụ decoupling MCU ở mặt dưới**, ngay dưới chân VDD (vùng vành quanh Z2 dưới MCU còn trống).
3. Vùng **Buck 5V** chật nhất: đặt 1–2 tụ ra và điện trở FB **ở mặt dưới** ngay dưới cuộn cảm (vùng Z7 còn dư), hoặc dùng cuộn cảm 4×4 nếu dòng 5V thực tế ≤ 2.5 A.
4. **Pad hàn thay cho đầu nối** ở camera, VTX analog, servo, UART phụ, CAN.

---

## 9. Cách thêm footprint vào KiCad

1. **Thư viện chuẩn:** không cần làm gì. Trong schematic, bấm **E** vào linh kiện → mục *Footprint* → dán tên ở bảng trên (vd `Package_QFP:LQFP-100_14x14mm_P0.5mm`).
2. **Footprint riêng** (ICM‑42688‑P, MAX7456/AT7456E):
   - *Preferences → Manage Footprint Libraries → Project Specific Libraries* → **+** → trỏ tới thư mục `.pretty` chứa file `.kicad_mod` (nên chép các file `.kicad_mod` vào một thư mục `fc_h7_lib.pretty` trong dự án).
   - Tương tự cho symbol: *Manage Symbol Libraries* → thêm file `.kicad_sym`.
   - Mô hình 3D `.step`: mở footprint → *Footprint Properties → 3D Models* → chọn file `.step` tương ứng.
3. **Gán hàng loạt:** *Tools → Assign Footprints* (CvPcb) để gán footprint cho tất cả linh kiện một lần.
4. **Trường thông tin cho BOM/PCBA:** thêm trường `MPN` (mã nhà sản xuất) và `LCSC` cho mỗi symbol để xuất BOM đặt hàng.
5. Sau khi gán xong: *Update PCB from Schematic* (**F8**) → footprint xuất hiện bên PCB → kéo vào vùng theo bản đồ [README_LAYOUT.md](README_LAYOUT.md).
