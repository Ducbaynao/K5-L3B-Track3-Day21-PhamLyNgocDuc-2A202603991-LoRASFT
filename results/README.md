# Trạng thái bằng chứng

Log trong evidence/ được sao chép nguyên văn từ file đính kèm người thực hiện gửi. compare.json và summary.md chép số liệu từ summary trong hội thoại; mask_audit.json chỉ khôi phục các trường có trong output, không phải bản JSON gốc.

Chưa có JSON từng run với task_ids và trials. Không tạo file base-*.json/adapted-*.json giả từ số tổng hợp. Vì vậy verify.py vẫn báo thiếu bằng chứng CP3.

CP4 thất bại khi merge vì không tìm thấy adapter_config.json. Chưa tạo được GGUF, chưa đánh giá round-trip; không có export.json thành công. REPORT ghi rõ giới hạn này theo RUBRIC.md.

Nếu còn phiên Colab, cần tải về results/ gốc và adapters/n21-lora/. Nếu adapter đã mất, cần khôi phục bản sao lưu hoặc train lại trước khi export. Chỉ dùng nhãn recorded khi thực sự dùng adapter giảng viên.
