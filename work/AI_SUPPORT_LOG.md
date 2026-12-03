# AI Support Log

| Chặng | Dùng AI để làm gì (công cụ, model) | AI sai, hời hợt hoặc bỏ sót ở đâu | Chúng tôi tự sửa hay tự quyết lại điều gì |
|---|---|---|---|
| 1 | Claude (Opus 5.5, Claude Cowork) đọc `02_app_sessions.csv`, tóm tắt giờ/ngày/thiết bị; nháp bản đồ dấu vết | Lần đầu AI coi `video_ended` là bằng chứng xem hết | Ghi rõ trong bản đồ dấu vết là `video_ended` sinh ra được khi tua; tự dùng app để chụp câu hỏi Snoop và nhận xét |
| 2 | Claude viết code pandas: lọc TK, gộp đoạn trùng, tính 5 ngã rẽ, vẽ dashboard (matplotlib) | Tỷ lệ "ended/opened" (22,5%) và "chat/all accounts" (14,1%) là kiểu số AI dễ đưa ra khi hỏi thẳng; ban đầu dashboard bị chồng chữ ở bảng C | Chọn đơn vị cặp người×video, ngưỡng 90% phần riêng; kiểm tay 10 cặp (10/10); chọn mẫu số theo cùng khoảng 07/10–30/11 |
| 3 | Claude gắn nhãn A + B cho mẫu 300 tin (prompt v1 → v2) | v1 gắn `tu_hoi` cho câu gợi ý chép nguyên (vd. "Top-k và top-p khác temperature ở chỗ nào?") | Thêm luật v2: câu ≥3 người gửi y hệt → `bam_nut` (nghi chép), 8 tin đổi nhãn. Nhãn chốt: v1 30/30, v2 13/15 ở 15 tin sau. Luật v2 bắt nhầm T01544, T01068 (câu khái niệm phổ biến). v1 khớp 100% là dấu hiệu nhãn tay bị nhãn tham khảo của AI dẫn dắt, nên ghi rõ đây là hạn chế |
| 4 | Claude chia nhóm, đọc log 4 pro user, gắn nhãn A cho tin của họ | Xếp "pro user" theo số tin đưa HV2F457E lên đầu dù ~42% tin không về bài | Tách "chủ động" và "sâu"; chỉ so cột video giữa các nhóm để tránh vòng lặp định nghĩa |
