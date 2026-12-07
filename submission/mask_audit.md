# Mask audit · A-0002 · decision 3/4

Nguồn: output Colab người thực hiện cung cấp, được chép lại; không phải audit mới trên máy local. Xem results/mask_audit.json và results/evidence/mask-output.txt.

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt inference là prefix của text training | True |
| Token supervised theo mode | decision: 37; all-assistant: 106; everything: 1194 |
| Render nguyên trajectory: lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong chế độ decision, chỉ 37/1194 token (khoảng 3,1%) thuộc lệnh gọi assign_vehicle cuối cùng và token kết thúc được tính loss. Các phần còn lại, gồm hướng dẫn, yêu cầu người dùng, những lượt gọi tool trước và kết quả tool, chỉ đóng vai trò context. Kết quả tool không được tính loss vì đó là dữ liệu do môi trường trả về; tính loss trên phần này có thể khiến model học cách tự sinh observation. Chế độ everything tính loss trên toàn bộ 1194 token, bao gồm cả kết quả tool, nên không phù hợp với mục tiêu huấn luyện quyết định của assistant. Kiểm tra prefix đạt True cho dòng hiện tại, còn kết quả 1/4 khi render nguyên trajectory cho thấy cần tách và kiểm tra từng quyết định để giữ sự nhất quán giữa training và inference.

Nhận xét được khôi phục từ phần trao đổi với ChatGPT; người thực hiện cần đọc lại và xác nhận cách hiểu trước khi nộp.
