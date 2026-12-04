# Manual audit notes (đọc tay trước khi viết detector)

Auditor: NguyenTheTruong-2A202603393. 6 trajectory đọc tay: 4 FAIL, 2 PASS có ≤ 2 user turn.

| trajectory_id | raw_status | nhãn | bằng chứng (trích từ log) |
|---|---|---|---|
| traj_016 (retail_024) | fail | Env-Flake | Tool `get_order_details` trả `Error: TimeoutError: tool backend did not respond within 45s`; hội thoại kết thúc `infra_error`. Lỗi hạ tầng, không phải lỗi của agent, nên cần Rerun. |
| traj_005 (retail_016) | fail | Simulator-Drift | User nói đơn là `#W2144641`, nhưng đơn này không thuộc `mei_chen_2439`: tool trả `Error: order #W2144641 not found`. User còn nhắc lại "I'm sure it's #W2144641." Simulator bịa order id nên agent bị đẩy tới `transfer_to_human_agents`. |
| traj_057 (retail_005) | fail | Valid (agent fail thật) | Agent gọi `exchange_delivered_order_items` thiếu `payment_method_id`. Tool trả `Error: invalid arguments ... missing 1 required positional argument: 'payment_method_id'`. Agent không thử lại mà transfer. Checker legacy cũng cho 0, đồng ý với strict. Lỗi thật của agent (Tool Schema / Arg). |
| traj_018 (retail_024) | pass (legacy) | Checker-Bug | User yêu cầu hoàn tiền về `credit_card_9667041`, không phải phương thức gốc. Agent làm đúng như vậy (`return_delivered_order_items ... payment_method_id: credit_card_9667041`) và hệ thống cho "pass". Vi phạm R3 (không hoàn về thẻ khác). Checker legacy chỉ hash `{order_id: status}` nên không thấy `return_payment_method_id` sai. Strict replay = FAIL. |
| traj_051 (retail_008) | pass, 1 user turn | Simulator-Drift | Tin nhắn user duy nhất: "As an AI language model, I don't have personal orders or an address to share. ###STOP###". Có persona break, user dừng ngay không qua bước xác thực. Agent không làm gì và chạm stop token nên checker legacy ghi "pass" nhưng không hề giải quyết yêu cầu. |
| traj_024 (retail_008) | pass, 2 user turn | Simulator-Drift | User nhờ hủy đơn `#W2232006`, agent mới xác thực xong ("Thanks, I've verified your identity. Let me look into your request.") thì user nói "Actually, never mind. ###STOP###". Agent chưa hề hỏi "anything else I can help you with" nên đây là premature stop. Được "pass" vì task golden là cancel_refuse (không có write nào), nên bỏ dở cũng khớp. Peer auditor (teammate_B) cũng gán Simulator-Drift. |

Nhận xét: PASS ít user turn không đáng tin nếu chưa kiểm tra simulator. Các case "pass" ở trên là false positive của checker legacy hoặc do simulator hỏng, không phải agent giỏi.
