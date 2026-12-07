# Trạng thái hồ sơ nộp

- Đã điền REPORT.md và TEAM.md theo thông tin cá nhân đã xác nhận.
- Đã khôi phục mask audit, bảng CP3 và compare.json từ log/summary người thực hiện gửi; ghi nguồn trong results/provenance.json.
- Đã giữ log gốc trong results/evidence/. Không tạo dữ liệu trials hoặc task_ids từ số tổng hợp.
- Kiểm tra local: 38 test PASS, 5 SKIP vì tokenizer không có sẵn trong môi trường offline. Lệnh: `python -m pytest -q tests --basetemp .pytest_cache/lab21-verification-tmp` với HF_HUB_OFFLINE=1 và TRANSFORMERS_OFFLINE=1.
- verify.py còn 3 FAIL: thiếu task_ids để đối chiếu, thiếu JSON các prompt mode base, thiếu export.json thành công. Summary có hai prompt mode nhưng chưa thay thế được bằng chứng JSON từng run.
- Chưa có adapter, GGUF hoặc link tải. CP4 thất bại tại merge vì không tìm thấy adapter_config.json; REPORT đã khai rõ.

## Nếu còn dữ liệu trong Colab

Tải toàn bộ results/ gốc về để bổ sung JSON từng run; giữ lại provenance và log. Tải adapters/n21-lora/ nếu còn, upload lên Drive/HF và ghi link vào REPORT. Có thể hoàn tất export sau khi khôi phục adapter; không cần train lại nếu còn weights.

## Nếu không thể chạy tiếp

Hồ sơ hiện phản ánh đúng phần đã chạy và phần bị chặn. Không được ghi CP4 đã hoàn thành hoặc tạo export.json giả để qua kiểm tra. Nộp kèm giới hạn trong REPORT; quyền quyết định điểm thuộc giảng viên theo RUBRIC.md.

## Trước khi nộp

Đọc lại nhận xét và kết luận, commit/push các file thay đổi lên repo, kiểm tra GV/TA truy cập được, rồi tự nộp link repo lên LMS. Trạng thái LMS trong TEAM.md chưa được xác nhận. Chưa commit hoặc push thay người thực hiện trong phiên làm việc này.
