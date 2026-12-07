# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong mẫu `A-0002` (decision 3/4), chỉ có 37/1194 token (3.1%) thuộc quyết định cuối `<tool_call>…</tool_call><|im_end|>` của model là được tính loss, còn toàn bộ system prompt, quy tắc, câu hỏi của user, lịch sử các lượt trước và đặc biệt là `<tool_response>` đều bị loại khỏi loss (`tool results supervised?: False`). Tool result không được tính loss vì đó là phản hồi từ môi trường/CSDL bên ngoài chứ không phải hành vi do model sinh ra; nếu tính loss lên nó, model sẽ học cách tự bịa observation thay vì gọi tool thật. Nếu dùng mode `everything` (1194/1194 token), model phải học thuộc cả system prompt và tool result dài, vừa lãng phí gradient vừa dễ gây hallucinate kết quả tool. Ngoài ra, prompt lúc inference khớp hoàn toàn làm prefix của text training (`True`), đảm bảo không bị lệch phân phối giữa lúc train và lúc đánh giá.
