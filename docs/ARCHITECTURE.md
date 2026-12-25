# Architecture

## Context

App WPF trên một trạm kiểm tra; lõi xử lý ảnh viết bằng C++ gọi qua C ABI. Người dùng: Operator (chọn model, chạy) và Admin (cài đặt). Chi tiết: [architecture/SYSTEM.md](architecture/SYSTEM.md).

## Modules

| Module | Trách nhiệm | Phụ thuộc |
| --- | --- | --- |
| Domain | recipe, phán định; thuần | không |
| Application | `InspectionSession`, `TriggerRouter`, interface | Domain |
| Infrastructure | lưu trữ, thu ảnh | Application |
| Vision | `IOcrEngine`, `ITemplateMatcher` qua C ABI | Application |
| Controls | điều khiển ảnh | Domain |
| Desktop | WPF, nối các phần trong constructor | các module trên |
| native | OCR và so khớp mẫu (OpenCV, ONNX Runtime CPU) | |

## Folder structure

`src/`, `tests/`, `native/`, `scripts/`, `installer/`, `assets/ocr/` (model OCR và hash), `vendor/camera/`, `docs/`, `decisions/`, `tasks/`, `handoff/`.

## Internal communication

Một chu kỳ: WaitingEnd1 → ProcessingEnd1 → WaitingEnd2 → ProcessingEnd2 → Completed, rồi tự mở chu kỳ mới. Phiên giữ bản chụp recipe và bản sao khung hình. Stop tăng generation nên kết quả đến muộn bị bỏ.
