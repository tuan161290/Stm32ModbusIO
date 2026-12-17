# Stm32ModbusIO

Firmware cho board IO **STM32F100C8T6** (mạch template `PRESS_STM32F100`, cùng mạch với các máy press): 14 đầu vào, 16 đầu ra, chạy **Modbus RTU slave**. Máy chủ (PLC, PC, ESP32...) đọc đầu vào và ghi đầu ra qua một đường UART.

Đang dùng ở: [WatchButtonInspect](https://github.com/tuan161290/WatchButtonInspect). Repo đó gắn repo này làm submodule ở `stm32/io_board`, master là ESP32-P4 (`firmware/components/panel/mb_master.c`).

## Đường truyền

| | |
|---|---|
| UART | USART1: **PA9 TX**, **PA10 RX**, mức TTL 3,3 V |
| Khung | 115200 baud, 8 bit dữ liệu, không parity, 1 stop bit |
| Địa chỉ slave | 1 (`MODBUS_SLAVE_ID` trong `Inc/modbus.h`) |
| Kết thúc khung | Khi đường truyền rảnh (USART IDLE): trả lời khoảng 0,1 ms sau byte cuối của yêu cầu |

Muốn chạy RS485 thì thêm transceiver. Chỗ cần bật/tắt chân DE đã ghi chú sẵn trong `Src/modbus.c`.

## Bảng Modbus

Đầy đủ ở đầu file `Inc/mb_slave.h`. Địa chỉ dưới đây tính từ 0.

| Loại | Địa chỉ | Ý nghĩa |
|---|---|---|
| Coil (FC 1, 5, 15) | 0–15 | OUT0–OUT15, 1 = bật |
| Discrete input (FC 2) | 0–15 | IN0–IN15, 1 = có 24 V ở chân vào. IN6 và IN8 không có (chân của USART1), luôn đọc 0 |
| Thanh ghi 0 `OUTPUTS` | R/W | bit n = OUTn |
| Thanh ghi 1 `WDT_MS` | R/W | Watchdog truyền thông: không có yêu cầu hợp lệ trong chừng ấy ms thì tắt mọi đầu ra. 0 = tắt (giá trị lúc bật nguồn) |
| Thanh ghi 2 `INPUTS` | R | bit n = INn |
| Thanh ghi 3 `WDT_TRIPS` | R | Số lần watchdog đã tắt đầu ra từ lúc bật nguồn |
| Thanh ghi 4 `VERSION` | R | Phiên bản firmware, dạng 0xMMmm |
| Thanh ghi 5 `FRAMES` | R | Số yêu cầu hợp lệ đã nhận |
| Thanh ghi 6 `ERRORS` | R | Số khung bị bỏ (sai CRC hoặc ngắn hơn 4 byte) |

- Function code hỗ trợ: 1, 2, 3, 4, 5, 6, 15, 16, 23. FC 3 và FC 4 đọc cùng một bảng.
- **FC 23** ghi trước rồi mới đọc. Mỗi chu kỳ master chỉ cần một yêu cầu: ghi `OUTPUTS` và `WDT_MS`, đọc `INPUTS`.
- Broadcast (địa chỉ 0): có thực hiện lệnh ghi, không trả lời.
- **OUT13 và OUT15 là đèn báo đường truyền** (từ bản 1.01): OUT13 nháy khi board gửi, OUT15 nháy khi board nhận (kể cả dữ liệu sai). Ghi vào hai bit này không có tác dụng.
- Có thêm IWDG phần cứng khoảng 200 ms: chương trình treo thì board tự reset.

## Build

Cần **STM32CubeIDE 1.18.0**. Tên project trong IDE là `WatchButtonIO`.

- **Trong IDE:** File › Import › Existing Projects into Workspace, chọn thư mục repo này, **không** tick "Copy projects into workspace". Build cấu hình Debug.
- **Dòng lệnh** (không cần mở IDE):
  ```powershell
  & 'C:\ST\STM32CubeIDE_1.18.0\STM32CubeIDE\stm32cubeidec.exe' --launcher.suppressErrors -nosplash -application org.eclipse.cdt.managedbuilder.core.headlessbuild -data D:\esp\build\cubews_io -import <thư mục repo> -build WatchButtonIO/Debug
  ```
  File ra: `Debug\WatchButtonIO.elf` / `.bin`, khoảng 15 KB (flash có 64 KB). Cảnh báo "LOAD segment with RWX permissions" đến từ linker script mặc định của CubeMX, không ảnh hưởng.
- Nếu mở `PRESS_STM32F100.ioc` bằng CubeMX để sinh lại code, chỉ sửa trong các khối `USER CODE`. Sửa ngoài các khối đó sẽ mất phần Modbus và IWDG trong `main.c`.

## Nạp

Dùng ST-LINK qua SWD. Có thể dùng ST-LINK trên board NUCLEO: tháo 2 jumper CN2, nối CN4 sang board IO, nối cả chân NRST.

## Phiên bản

| Bản | Ngày | Thay đổi |
|---|---|---|
| 1.00 | 2026-12-01 | Modbus RTU slave: coil, discrete input, bảng 7 thanh ghi, FC 23, watchdog truyền thông, IWDG |
| 1.01 | 2026-12-05 | OUT13/OUT15 nháy theo TX/RX |
| 1.02 | 2026-12-05 | Board không còn ngừng trả lời cho tới khi tắt nguồn: gửi qua thanh ghi thay vì `HAL_UART_Transmit()` (khi hết thời gian chờ, hàm này tắt luôn phần nhận); vòng lặp chính tự bật lại phần nhận nếu nó bị dừng |

Muốn biết board đang chạy bản nào thì đọc thanh ghi 4 (`VERSION`).

## Khi sửa giao thức

Phần giao thức (`Src/mb_slave.c`, `Inc/mb_slave.h`) là C thuần, không dùng HAL, để chạy được test trên PC. Trong WatchButtonInspect, `firmware/test/mb_test.c` cho master ESP32 nói chuyện trực tiếp với slave này, từng khung một, và kiểm tra bảng thanh ghi hai bên có khớp nhau không. Sửa bảng ở đây thì phải sửa cả phía master.

## Giấy phép

- Code của repo: MIT (`LICENSE`).
- HAL của ST (`Drivers/STM32F1xx_HAL_Driver`): BSD-3-Clause.
- CMSIS (`Drivers/CMSIS`): Apache-2.0.
- Mỗi thư mục driver có file `LICENSE.txt` riêng.
