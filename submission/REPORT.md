# LAB 21 · Báo cáo

Thành viên: Phạm Lý Ngọc Đức · MSSV: 2A202603991 · Lớp: L3B · Bài cá nhân (đã xác nhận).
Máy: Colab Tesla T4 15 GB, fp16 · Adapter: live, tự train.
Đường: LogiX · Model: Qwen/Qwen3-0.6B.
Repo: K5-L3B-Track3-Day21-PhamLyNgocDuc-2A202603991-LoRASFT.
Công cụ AI đã dùng: ChatGPT/Codex hỗ trợ đọc lỗi, giải thích và biên tập báo cáo.
Link adapter / GGUF: chưa có bản sao lưu xác nhận được; chưa có GGUF thành công.

## 1 · Mask audit

Ở A-0002, quyết định 3/4, chế độ decision chỉ tính loss trên 37/1194 token (3,1%): lệnh assign_vehicle cuối cùng và token kết thúc. Tool result chỉ là context; tính loss trên nó có thể dạy model tự sinh observation. Prefix inference của dòng quyết định đạt True; render nguyên trajectory chỉ đạt 1/4, cho thấy cần kiểm tra từng quyết định.

## 2 · Dữ liệu và train

Pool có 1058 trajectory, còn 782 sau lọc verdict và 727 sau khử trùng trên toàn pool. Train riêng contract tool tạo 1040 dòng, với 1118648 token và 34400 token supervised. Split theo task_id; pipeline có assert không đưa task dev vào train.

Config: r=16, α=32, target all-linear, lr=2e-4, 1 epoch. Có 10092544 tham số train được (1,67%); hoàn tất 130 bước trong 11,7 phút. Training loss trung bình 0,05884. Log xác nhận adapter đã lưu ở /content/lab21/lab21/adapters/n21-lora. Loss giảm chưa chứng minh chất lượng held-out; CP3 mới kiểm tra điều đó.

## 3 · Base vs adapted (k=3)

| Run | Prompt | pass³ | Tokens / solved |
|---|---|---:|---:|
| Base tốt nhất | few | 0.25 | 13025 |
| Adapted | zero | 0.98 (chính xác: 0.9833) | 3426 |
| Regression SQL: base → adapted | few → few | 0.1833 → 0.30 | 1746 → 1381 |

Theo summary đã lưu, adapter thắng baseline few-shot trên tool-call, đồng thời giảm token trên mỗi lượt PASS. SQL không được train cũng tăng điểm trong phép đo này, nên chưa ghi nhận regression trên SQL. Lần so sánh batch mặc định gặp OOM; sau đó người thực hiện đã gửi summary thành công. Các run được summary gắn nhãn live.

## 4 · Export — chưa hoàn tất

CP4 dừng tại merge với lỗi không tìm thấy adapter_config.json ở /content/lab21/lab21/adapters/n21-lora. Chưa xác định được adapter đã chuyển chỗ hay runtime đã mất dữ liệu. Chưa có file GGUF, kích thước file, điểm round-trip hoặc bằng chứng chat template được nhúng. Không thể kết luận export có giữ chất lượng hay không; không có results/export.json thành công.

## 5 · Giới hạn và bằng chứng

Số liệu trên được chép từ log và summary người thực hiện cung cấp, lưu trong results/; không phải chạy lại trên máy local. results/compare.json được khôi phục từ JSON summary và có provenance riêng. Chưa có JSON từng run với task_ids, per_task và trials, nên local chưa thể kiểm chứng độc lập cùng tập task, tính lại pass³ hoặc token. Bộ dev mặc định có 60 task mỗi contract, nhưng thiếu task_ids của lần chạy để xác nhận phạm vi thực tế. Một cấu hình, một lần train và k=3 chưa đủ để kết luận khả năng tổng quát trên dữ liệu khác. Người thực hiện cần đọc lại và chịu trách nhiệm về nhận xét, kết luận theo RULES.md.
