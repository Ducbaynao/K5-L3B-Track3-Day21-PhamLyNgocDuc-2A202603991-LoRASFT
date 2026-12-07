# Kết quả bước 3

Chép nguyên số liệu từ summary Colab do người thực hiện gửi; chưa có JSON từng run. Xem provenance.json.

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.10 | 0.07 | 1.00 | 946 | 17351 | live |
| base-tool-few | tool | few | 0.30 | 0.25 | 1.00 | 1914 | 13025 | live |
| base-sql-few | sql | few | 0.29 | 0.18 | 0.67 | 471 | 1746 | live |
| adapted-tool-zero | tool | zero | 0.99 | 0.98 | 1.00 | 1055 | 3426 | live |
| adapted-sql-few | sql | few | 0.37 | 0.30 | 0.97 | 471 | 1381 | live |

Bảng đã được script Colab làm tròn; compare.json giữ pass_k chính xác hơn. Không dùng bảng làm tròn để tái tạo trials.
