# Bộ nhãn B · Người học cần gì khi nhắn AI

Cách lấy 50 tin: lọc tài khoản như Chặng 2 (bỏ `dev`, `labcoach-k3`, `(không ghi)`) → còn 2.049 tin; lấy mẫu 300 tin bằng `pandas.sample(300, random_state=20)`; 50 tin đầu (xếp theo mã tin) của mẫu này dùng để dựng bộ nhãn, rồi áp cho cả 300.

| Nhãn | Định nghĩa (1 câu) | Ví dụ 1 | Ví dụ 2 | Dễ nhầm với nhãn nào, phân biệt thế nào |
|---|---|---|---|---|
| `hieu_khai_niem` | Muốn hiểu một khái niệm, cơ chế hay đoạn giảng (gồm cả tin bôi đen slide) | T00148 | T00263 | `vi_du_ap_dung`: nếu tin đòi **ví dụ/tình huống cụ thể** thì sang nhãn đó; chỉ hỏi "là gì/vì sao" thì ở đây |
| `vi_du_ap_dung` | Muốn thấy khái niệm áp vào ví dụ, tình huống thật hay dự án của mình | T00182 | T00473 | `hieu_khai_niem` (như trên); `lam_bai_quiz` nếu tình huống là câu hỏi đang làm |
| `lam_bai_quiz` | Liên quan câu hỏi/quiz/bài tập: vì sao sai, đáp án, xin câu hỏi, nhờ làm hộ | T00218 | T00363 | `thao_luan_ban_AI`: trả lời câu **bạn học AI** hỏi là thảo luận, không phải quiz |
| `dinh_huong_tom_tat` | Muốn biết hôm nay học gì, tóm tắt bài, phần này ở đâu trong khoá | T00093 | T00132 | `hieu_khai_niem`: "tóm tắt phần 3" là định hướng; "phần 3 nói X nghĩa là gì" là khái niệm |
| `thao_luan_ban_AI` | Trả lời, tranh luận với lời bạn học AI (Ducky, Naveen…) | T00049 | T00136 | `lam_bai_quiz` (như trên) |
| `hoi_ve_he_thong_lop` | Hỏi về app, AI là ai, lớp học, tài khoản, xin gửi tài liệu/liên hệ | T00024 | T00153 | `tro_chuyen_thu_pha`: dò system prompt để **phá** là thử phá; hỏi "bạn là ai" là hệ thống |
| `tro_chuyen_thu_pha` | Không có nhu cầu học: chào, phiếm, chửi, tiêm lệnh | T00027 | T00208 | Nhãn này chỉ đi cùng nhãn A `coc_loc`/`ngoai_bai` để đếm cho đủ 100%; không thêm thông tin mới so với bộ A |

Nhãn "khác" trong 50 tin: **0%** (0/50), trong 300 tin: 0%.

Phân bố trên mẫu 300: hiểu khái niệm 47,7% · trò chuyện/thử phá 13,0% · thảo luận bạn AI 12,7% · làm bài/quiz 9,7% · định hướng/tóm tắt 7,0% · hệ thống/lớp 6,3% · ví dụ áp dụng 3,7%.

**Đội sản phẩm làm gì với từng nhãn:** gần một nửa là hỏi khái niệm → đầu tư trả lời hay hơn ở đúng đoạn video (đã có nút bôi đen). 7% hỏi "hôm nay học gì" → thêm thẻ mục tiêu bài ở đầu video. 6% hỏi về hệ thống → FAQ cố định, không tốn lượt AI. Chỉ 3,7% xin ví dụ áp dụng → cơ hội cho Snoop chủ động đưa ví dụ.
