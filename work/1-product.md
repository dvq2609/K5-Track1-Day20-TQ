# Chặng 1 · Hiểu sản phẩm

## Bản đồ dấu vết (Bước 1)

| Bước bạn làm                                    | File và sự kiện                                                     | Cột quan trọng                                                  | Dấu vết này nói được gì, không nói được gì                                                           |
| --------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Đăng nhập, vào Lớp học AI                     | 02 `logged_in`, `session_started`, `view_opened` (`classroom`) | `thiet_bi`, `man_hinh`                                        | Biết vào lúc nào, máy gì, mở màn nào. Không biết ở lại bao lâu: mở tab để đó vẫn chỉ 1 phiên |
| Mở và xem video ≥3 phút                         | 04 `video_opened`, `video_segments_flushed`                        | `mo_tu_giay`, `cac_doan_da_xem`, `ly_do_ghi`                | Biết đoạn nào đã phát, dừng hay chuyển tab. Không biết có nhìn màn hình không                      |
| Tua, xem tới cuối                                 | 04 `video_seeked`, `video_ended`                                   | `tua_den_giay`, `tua_qua_cau_hoi`                             | Biết tua qua câu hỏi. `video_ended` không chứng minh đã xem hết (tua tới cuối cũng sinh ra)           |
| Trả lời câu hỏi bật lên giữa video           | **Không có trong data** (chỉ thấy `tua_qua_cau_hoi`)       | —                                                                | Không biết đúng hay sai: thiếu dữ liệu quan trọng nhất để đo "hiểu"                                   |
| Hỏi Snoop một câu                                | 05, `kieu = question`                                                | `cau_hoc_vien_viet`, `vi_tri_trong_video_giay`, `do_tre_ms` | Biết hỏi gì, ở giây nào, AI trả lời mất bao lâu. Không biết người học có hài lòng không         |
| Trả lời bạn học AI (Ducky/Naveen…)             | 06 (lời AI hiện ra) + 05 `kieu = reply`                            | `loi_ai_ma`, `dang_tra_loi_loi_ai_ma`                         | Biết lời AI nào được trả lời. Không biết lời nào hiện ra mà bị lờ đi (phải tự suy)              |
| Bôi đen slide và bấm hỏi                       | 05: câu tự điền "giải thích giúp mình đoạn này…"           | `cau_hoc_vien_viet`                                             | Phải tách khỏi tin tự viết                                                                                    |
| Viết một ý trong Sổ hiểu bài, nhờ nhận xét | 07 + 08 `so_hieu_bai_opened`, `so_hieu_bai_reviewed`               | `hoc_vien_viet`, `so_lan_nho_nhan_xet`                        | Biết bản cuối và số lần viết lại. Không có các bản nháp                                               |

**Câu hỏi Snoop và câu trả lời** (Tài tự dùng app lúc 15:26, đang ở mốc 00:00 của video): ![](./img/snoop-1.png)

Câu trả lời đó có giúp bạn hiểu không, vì sao: **Có, và giúp hiểu sâu hơn về chính sản phẩm.**

- Câu chào "Hi": Snoop không trả lời chung chung mà gắn ngay vào **vị trí đang xem** (00:00 và câu đang phát). Điều này cho thấy mỗi tin chat được ghép với mốc video, đúng với cột `vi_tri_trong_video_giay` trong file 05, và giải thích vì sao trong data có nhiều tin "hi"/chào: chúng là tin `coc_loc`, không phải dấu hiệu học.
- Câu "Làm lab cho tôi": Snoop **từ chối, kéo về phạm vi bài** ("chỉ trả lời trong phạm vi bài đang học") và gợi ý hỏi về Phần 1. So với một chatbot chung (Codex) cùng hai câu đó trả lời "Bạn gửi đề bài lab nhé…", Snoop là trợ giảng có giới hạn, không làm hộ. Đây chính là lý do bộ nhãn A cần nhãn `ngoai_bai`: tin kiểu này không tạo ra hiểu bài, và AI trả lời đúng là kéo về bài.
- Hạn chế: Snoop chỉ từ chối mà không hỏi ngược "bạn đang vướng ý nào ở phần này?", nên người học dễ thoát ra. Hành vi hỏi ngược chỉ có ở bạn học AI (Ducky, Naveen…), điều Chặng 4 thấy là nguồn chính của các tin `neu_y_rieng`.

## Core Action Card (Bước 2)

**Core job của người học:** đến buổi lớp đã nắm được ý chính của bài, để trong lớp dùng thời gian hỏi và làm, không phải nghe lại từ đầu.

|                | Core action (ai · làm gì · với cái gì · thế nào là xong)                                                                                                | Core value event                                                    | Vì sao không phải chỉ là thao tác                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Cả Preclass   | Người học · học trước bài của buổi tới · bằng video + AI + sổ · xong khi xem hết bài **và** tự diễn đạt lại được ít nhất một ý | Lần đầu xem hết một bài và giải thích lại được một ý | "Đăng nhập", "mở video" chỉ là thao tác; giá trị nằm ở việc hiểu   |
| Xem video      | Người học · xem · video bài giảng · xong khi phát ≥90% phần riêng của video                                                                           | Xem hết video đầu tiên trong 7 ngày                            | Mở video rồi chuyển tab không đem lại gì: 47% lượt bỏ trong 10% đầu |
| Trợ giảng AI | Người học · tự hỏi hoặc trả lời AI · về đúng đoạn đang vướng · xong khi hỏi tiếp/nêu ý (không dừng ở 1 câu bấm nút)                   | Lần đầu có lượt `hoi_sau` hoặc `neu_y_rieng`             | Bấm nút hay chào "hi" không chứng minh người học nghĩ                  |
| Sổ hiểu bài | Người học · viết lại ý chính bằng lời mình · trong sổ · xong khi đã viết lại sau nhận xét của Snoop                                           | Lần đầu viết lại một ý sau nhận xét                        | Mở tab sổ chỉ là thao tác: 113 người mở, 25 người viết               |

## Kết luận nhịp (Bước 3)

> Với người học Preclass, core action **học trước bài** thường xảy ra **theo buổi học trong tuần (nhiều ngày thường, ít cuối tuần)**, vì khoá chạy theo `ngay_hoc` 1–28 gắn với buổi lớp. Vì vậy nhịp đo hợp là **tuần**, không phải **ngày** (người học không cần vào mỗi ngày).

**Quan sát từ `02_app_sessions.csv`:**

- Phiên mở app dồn vào **thứ Hai (23%) và thứ Ba (19%)**, cuối tuần chỉ 14%.
- Theo giờ: đỉnh **9h (20% phiên)** và **14h (10%)**, đúng giờ lên lớp. Phần lớn sử dụng xảy ra *trong* buổi học, không phải *trước*.
- 90% phiên trên máy tính, 10% trên điện thoại.
- Màn mở nhiều nhất: `classroom` (484), `courses` (430), `home` (358).
