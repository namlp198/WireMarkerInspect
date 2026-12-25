# Interfaces

## External interfaces

| Đối tác | Chiều | Mục đích |
| --- | --- | --- |
| Camera Hikrobot | vào | ảnh, trigger đường line |
| PLC | vào/ra | trigger từng đầu và báo kết quả |

## Protocols

Modbus (NModbus) cho PLC; trigger từ camera hoặc PLC đi qua `TriggerRouter`. Lõi native qua C ABI phiên bản 1 (`wmi_create`, `wmi_inspect`, `wmi_crop`, `wmi_destroy`, `wmi_free`), kèm ABI so khớp mẫu phiên bản 1.

## Ports and addresses

Cổng serial mặc định COM11, 9600 baud; chỉnh trong cài đặt PLC.

## Data formats

Ảnh vào BGR24; kết quả native là JSON UTF-8. Dữ liệu ở `%LOCALAPPDATA%\WireMarkerInspection`: `recipes/<model-id>/recipe.json` (schema v3, vẫn đọc v1, v2) và ảnh tham chiếu; kết quả gồm recipe, bằng chứng OCR, phán định và ảnh PPM.
