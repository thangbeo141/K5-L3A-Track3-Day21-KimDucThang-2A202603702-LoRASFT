# LAB 21 · Báo cáo (1 trang)

Nhóm: Kim Đức Thắng · Máy: Colab T4 (16 GB) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-KimDucThang-2A202603702-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: (chưa kịp upload Drive trước giờ chốt 23h59, sẽ bổ sung sau) · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Chỉ 37/1194 token (3.1%) ở quyết định cuối `<tool_call>…</tool_call><|im_end|>` được tính loss; toàn bộ system prompt, lịch sử hội thoại và `<tool_response>` đều bị mask (`-100`). Tool result bị loại vì đó là dữ liệu từ môi trường, không phải lời của model; train lên nó sẽ dạy model tự bịa kết quả tool.

## 2 · Train
Config: r=16, α=32, target_modules=all-linear, lr=2e-4, epochs=1.0 · rows: 1040 · thời gian: 11.7 phút.
Train loss giảm từ 0.6455 (step 5) xuống 0.0045 (step 130, trung bình 0.0579), nhưng loss giảm chỉ cho thấy model khớp dữ liệu train chứ chưa chứng minh nó giải đúng task trên dev; cần bước 3 để đo thực tế.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, limit = 20)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10898 |
| adapted | zero | 0.95 | 3010 |
| regression: contract còn lại (sql) | base → adapted | 0.15 → 0.30 | |

Kết luận: Model 0.6B sau LoRA SFT (prompt `zero`) thắng vượt trội so với prompt tốt nhất (`few`) của chính base model trên contract `tool` (`pass^k` tăng từ 0.35 lên 0.95) và giảm hơn 3.6 lần số token tiêu tốn mỗi task giải được (10898 → 3010). Trên contract không train (`sql`), điểm không bị tụt mà còn tăng nhẹ (0.15 → 0.30).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 |
| n21-f16.gguf | ~1190 | 0.95 |

Chat template đã được nhúng vào file GGUF (`yes`, 4168 ký tự) và bản `n21-f16.gguf` giữ nguyên `pass^k = 0.95` so với trước export. Các bản quantize (`Q8_0`, `Q4_K_M`) đã được tạo nhưng quá trình đánh giá qua `llama-server` bị ngắt do sát hạn 23h59 nên chưa có `results/export.json` tổng hợp.

## 5 · Điều chúng tôi chưa chắc
Phép đo bước 3 và 4 chạy với `--limit 20` (20 dev task mỗi contract, k=3, một seed) để kịp thời gian buổi lab nên chưa đại diện hết toàn bộ tập dev đầy đủ.
