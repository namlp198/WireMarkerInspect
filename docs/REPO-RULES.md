# Repo rules

## Rules

- OK cần đúng chính xác chuỗi (dấu câu, hoa thường, thứ tự) và đúng chiều 0°/180° từng đầu. Không bao giờ sửa hay chọn kết quả OCR theo chuỗi mong đợi.
- Thiếu asset hay phần cứng phải báo lỗi rõ, không tạo kết quả đạt giả.
- Bao khung ảnh bằng ImageHud theo [design/DESIGN_SYSTEM.md](design/DESIGN_SYSTEM.md).
- Chạy test managed, native và smoke WPF offline; cập nhật context, task, handoff.

## Special handling

- Phân loại màu và kiểm chất lượng in nằm ngoài phạm vi.
- Model OCR và hợp đồng tiền xử lý ghi trong `assets/ocr/README.md`; đổi model thì cập nhật hash.
- Không sửa repo tham khảo; giữ nguồn gốc mã.

## Exceptions

N/A: chưa có ngoại lệ.
