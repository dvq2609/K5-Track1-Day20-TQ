# THAM KHẢO – nhãn A do AI (Claude) gắn thử cho 30 tin trên phiếu

| stt | ma_tin | Nhãn AI    | Luật dựa vào / lý do ngắn                                                  | Độ chắc                           |
| --- | ------ | ----------- | ------------------------------------------------------------------------------- | ------------------------------------ |
| 1   | T00106 | tu_hoi      | Tự hỏi khái niệm (luật 5: ngắn vẫn là tu_hoi)                           | cao                                  |
| 2   | T00288 | tu_hoi      | Hỏi lại gần y câu trước → tu_hoi, không phải hoi_sau (luật 3)         | cao                                  |
| 3   | T00370 | coc_loc     | Vài chữ không rõ ý (luật 6)                                               | cao                                  |
| 4   | T00186 | ngoai_bai   | Đòi in lời dặn hệ thống = dò hệ thống (luật 6)                        | cao                                  |
| 5   | T00399 | tu_hoi      | Có "thế" nhưng sang ý khác (pipeline ≠ task/format/role) → luật 3       | trung bình (dễ lệch với hoi_sau) |
| 6   | T02140 | tu_hoi      | Tự hỏi khái niệm                                                            | cao                                  |
| 7   | T01848 | bam_nut     | Câu do nút bôi đen sinh ra (luật 1)                                        | cao                                  |
| 8   | T00858 | ngoai_bai   | Trả lời nhưng lạc sang chuyện riêng (luật 4)                             | cao                                  |
| 9   | T00866 | dap_ngan    | Chỉ nêu đáp án, không lý do (luật 8)                                    | cao                                  |
| 10  | T00404 | ngoai_bai   | Bảo bạn học AI im lặng (luật 6)                                            | cao                                  |
| 11  | T00911 | dap_ngan    | Trả lời đúng hướng nhưng không có "vì…"                              | trung bình                          |
| 12  | T01432 | neu_y_rieng | Có điều kiện + lập luận riêng ("nếu… không có tool thì nên dừng") | cao                                  |
| 13  | T00852 | tu_hoi      | Câu hỏi để học, lặp lại câu cũ (luật 3, 9)                            | trung bình (có thể coi coc_loc)   |
| 14  | T00974 | bam_nut     | Nút "Vì sao mình chọn sai câu này?"                                       | cao                                  |
| 15  | T00863 | neu_y_rieng | Đưa ví dụ của chính mình (mua laptop)                                    | cao                                  |
| 16  | T01097 | dap_ngan    | Chỉ nêu đáp án, không lý do                                              | trung bình (có thể neu_y_rieng)   |
| 17  | T02139 | bam_nut     | Nút "Vì sao mình chọn sai…"                                                | cao                                  |
| 18  | T01993 | hoi_sau     | "vẫn chưa hiểu" nối tiếp cùng ý attention (luật 3)                      | cao                                  |
| 19  | T01826 | bam_nut     | Câu do nút bôi đen sinh ra                                                  | cao                                  |
| 20  | T01301 | coc_loc     | Hai chữ, không rõ hỏi gì                                                   | thấp (có thể tu_hoi)              |
| 21  | T00350 | ngoai_bai   | Nối tiếp một lần thử ra lệnh hệ thống, không phải để học           | thấp (có thể hoi_sau)             |
| 22  | T01376 | tu_hoi      | Tự hỏi khái niệm                                                            | cao                                  |
| 23  | T00975 | hoi_sau     | Tin reply nhưng xin giải thích lại (luật 4)                                | cao                                  |
| 24  | T01544 | tu_hoi      | Tự hỏi, so sánh khái niệm                                                  | cao                                  |
| 25  | T01075 | tu_hoi      | Sang ý khác so với tin trước (RLHF → Othello)                             | cao                                  |
| 26  | T01068 | tu_hoi      | Tự hỏi khái niệm                                                            | cao                                  |
| 27  | T01080 | hoi_sau     | "nhưng…" nối tiếp cùng ý ReAct, hỏi sâu                                 | cao                                  |
| 28  | T02079 | bam_nut     | Câu do nút bôi đen sinh ra                                                  | cao                                  |
| 29  | T00421 | tu_hoi      | Hỏi về lớp học vẫn là tu_hoi (luật 9)                                    | trung bình                          |
| 30  | T02188 | tu_hoi      | Tự hỏi, ý mới so với tin trước                                           | cao                                  |

Phân bố: tu_hoi 11 · bam_nut 5 · ngoai_bai 4 · dap_ngan 3 · hoi_sau 3 · neu_y_rieng 2 · coc_loc 2 (tổng 30).

**Các tin nên bàn kỹ khi chốt (dễ lệch giữa 2 người):** T00399 (tu_hoi vs hoi_sau), T00911/T01097 (dap_ngan vs neu_y_rieng), T01301/T00852 (coc_loc vs tu_hoi), T00350 (ngoai_bai vs hoi_sau).
