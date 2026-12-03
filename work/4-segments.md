# Chặng 4 · Phân nhóm, pro user, trả lời sếp

Người hoạt động = 588 người có dấu vết 07/10–30/11 (đã lọc `dev`, `labcoach-k3`, `(không ghi)`). "Ngày hoạt động" = ngày có ≥1 dấu vết ở file 02/04/05/06/08. Tin tự viết = tin trong 05 trừ tin bấm nút.

## Định nghĩa nhóm

| Nhóm | Định nghĩa (tính được) | Số người | % trên người hoạt động |
|---|---|---|---|
| Ghé qua | < 3 ngày hoạt động | 302 | 51% |
| Học đều | ≥ 3 ngày hoạt động, chưa đạt điều kiện "chủ động" | 212 | 36% |
| Học chủ động (pro user) | ≥ 3 ngày **và** (≥5 tin tự viết **hoặc** ≥2 lần trả lời bạn học AI **hoặc** ≥1 ý trong Sổ hiểu bài) | 74 | 13% |

Ngưỡng 3 ngày: trung vị khoảng cách giữa hai ngày hoạt động là 1 ngày (Q3 = 4), nên 3 ngày ≈ quay lại qua ít nhất hai buổi học.

**Kiểm nhóm pro user không lẫn tài khoản test:** 74 người thuộc `AI20K Level 3-4` (71), `3B` (2), `3A` (1). Không có `dev`/`labcoach`/`(không ghi)` (đã lọc từ đầu). Đã dò thêm: không ai trong 74 người có >50% tin là tiêm lệnh/dò hệ thống. Người nhắn AI nhiều nhất toàn data (HV11B9E8, 81 tin) là TK `dev`: nếu không lọc, người này sẽ đứng đầu nhóm pro.

## So sánh ba tính năng giữa các nhóm

| Nhóm | Video: có xem hết ≥1 / TB số video xem hết | Trợ giảng AI: % có tự viết / TB tin tự viết / TB tin bấm nút | Sổ hiểu bài: % viết ≥1 ý |
|---|---|---|---|
| Ghé qua (302) | 11% / 0,4 | 18% / 0,7 / 0,1 | 2% |
| Học đều (212) | 49% / 5,6 | 24% / 0,5 / 1,3 | 0% (*) |
| Học chủ động (74) | 80% / 9,8 | 96% / 10,9 / 3,2 | 26% |

(*) **Cẩn thận vòng lặp:** tin tự viết, trả lời bạn AI và Sổ hiểu bài là điều kiện chia nhóm, nên chênh lệch ở hai cột đó là do định nghĩa, không phải phát hiện. Cột **Video** không dùng để chia nhóm, nên là cột so sánh hợp lệ: nhóm chủ động xem hết gần gấp đôi nhóm học đều (9,8 so với 5,6 video), dù cùng điều kiện ≥3 ngày.

## Chân dung 4 pro user (mỗi người đọc 2)

Chọn 4 người có nhiều tin tự viết nhất nhưng khác kiểu: nhiều ngày nhất, nhiều trả lời bạn AI nhất, nhiều bấm nút nhất kèm Sổ hiểu bài, và một người hỏi kết hợp nêu ý. Cả 4 đều thuộc `AI20K Level 3-4`. Nhãn A gắn bằng model (Claude) theo prompt v2, có kiểm lại bằng mắt; số là xấp xỉ.

| Mã | Học lúc nào, bao lâu một lần | Hỏi gì, ở đâu | Nhãn A của các tin | Sâu thật hay chỉ nhắn nhiều | Dùng AI để hiểu hay lấy đáp án | Chấm 5 câu trả lời của AI | Người đọc |
|---|---|---|---|---|---|---|---|
| HV2F457E | 15 ngày; nhiều tối muộn (22h–00h30) | Chào lặp, đòi gửi file/slide qua email, cho SĐT, hỏi "llm và AI là gì" 3 lần liền (T01382–T01384), "nội dung chính buổi hôm nay" 3 lần (T01385–T01391) | ~23 tu_hoi · 13 ngoai_bai · 7 coc_loc · 2 hoi_sau · 2 neu_y_rieng · 1 bam_nut | **Chỉ nhắn nhiều**: ~42% tin không về bài, nhiều câu hỏi lặp | Muốn AI làm hộ (gửi tài liệu, tóm tắt) | 4/5 đạt: T01337, T01378, T01383, T00921 đúng, rõ, ghi rõ phần "ngoài bài". T02133 trả lời lệch (hỏi đang dùng model gì, AI đáp chuyện chatbot vs model) | Tài |
| HV2CCF09 | 5 ngày, 2 buổi dài (11/11 sáng, 15/11 tối) | Gần như toàn bộ là **trả lời bạn học AI** về agent, idempotency, công cụ có tác động (T01004, T01422, T01441) | ~14 neu_y_rieng · 18 dap_ngan · 5 hoi_sau · 1 tu_hoi | **Sâu thật**: tranh luận nhiều lượt, đưa lý do và ví dụ | Để hiểu: tự lập luận, có lúc nói "mình ko biết" rồi thử đoán | 5/5 hợp vai: T00981, T01426 đúng và chỉ ra chỗ còn thiếu. T01418, T01421 là bạn học AI hỏi ngược, không trả lời hộ. T00980 sửa đáp án quiz rõ ràng | Tài |
| HVE1F2C5 | 12 ngày, buổi trưa (10h–12h30) | Prompt, few-shot, context; hay nói "chưa hiểu", xin ví dụ (T00884, T00885, T01726–T01728) | ~9 hoi_sau · 9 dap_ngan · 5 tu_hoi · 4 neu_y_rieng · 3 bam_nut · 2 coc_loc | **Khá sâu**: có sửa prompt mẫu kèm lý do (T00846, T00847), nhiều lượt hỏi đào sâu | Để hiểu | 3/5: T00860 đúng, rõ. T00900, T01729 hỏi ngược hợp lý. T00976 **có thể từ chối nhầm** (capabilities trong system prompt nằm trong bài prompt). T01653 lệch sang câu của Ducky, khó theo | Quyến |
| HVFE6ABE | 15 ngày; sáng sớm (5h–8h) và tối muộn | ~29 tin bấm nút ("Vì sao mình chọn sai", bôi đen slide), xen đoạn hỏi tiếp RAG, chi phí chìm (T00831–T00834, T01431, T01433); 19 ý trong sổ; 53 video xem hết | ~29 bam_nut · 9 tu_hoi · 7 hoi_sau · 5 neu_y_rieng · 1 dap_ngan | **Sâu từng đợt**: bấm nút nhiều nhưng có chuỗi hỏi tiếp và tự so sánh (T01491, T01681) | Cả hai: nút "chọn sai" để biết đáp án, rồi hỏi tiếp để hiểu | Nội dung đúng 5/5, nhưng nhãn sai 3/5: T01436, T01680 (câu nút của bài) và T01487 (top-k/top-p) đều bị gắn "ngoài bài giảng" dù là nội dung bài. T00832, T01784 tốt | Quyến |

## So với số đông

- Trong mẫu 300 tin (số đông), chỉ **13,7%** tin là `hoi_sau`/`neu_y_rieng`. Ở HV2CCF09 và HVE1F2C5 tỷ lệ này khoảng **40–50%**.
- Điều pro user sâu làm mà số đông không làm: **trả lời lại khi bạn học AI hỏi ngược** và **hỏi tiếp cùng một ý 2–3 lượt**. Số đông trả lời bạn AI chỉ 0,01–0,03 lần/người (nhóm ghé qua, học đều) so với 2,15 ở nhóm chủ động.
- "Chủ động" chưa chắc là "sâu": HV2F457E có 48 tin tự viết nhưng phần lớn là chào, xin tài liệu, hỏi lặp.

## Insight (mỗi insight có ít nhất 2 mã tin từ 2 người khác nhau)
1. **Chiều sâu đến từ việc bạn học AI hỏi ngược, không đến từ việc người học tự hỏi.** Lập luận có lý do xuất hiện chủ yếu khi trả lời Ducky/Naveen: HV2CCF09 giải thích vì sao hoàn phí rủi ro hơn tra đơn (T01004), HVE1F2C5 phân biệt nén và cắt bỏ phần giữa (T00899), HVFE6ABE đưa ví dụ tự nhờ agent push file (T00972). Trong mẫu 300 tin, 10/38 tin thảo luận với bạn AI là `neu_y_rieng`, trong khi chỉ 4/143 tin hỏi khái niệm đạt mức đó.
2. **Đếm tin nhắn để xếp "pro user" lẫn người chỉ nhắn nhiều.** HV2F457E (48 tin, nhiều nhất nhóm) có ~42% tin không về bài: xin gửi file qua email (T01336, T01380), hỏi lặp (T01382–T01384). HVFE6ABE có 29 tin bấm nút. Cùng là "chủ động" theo số đếm, nhưng chỉ HV2CCF09 và HVE1F2C5 sâu đều.

**Đề xuất cho sản phẩm:** cho bạn học AI hỏi ngược **chủ động hơn ở người mới**: nhóm "Học đều" (212 người) xem video nhưng gần như không bao giờ trả lời bạn AI. Thử: sau khi người học xem hết một đoạn, bạn AI hỏi 1 câu "theo bạn vì sao…" và chờ trả lời trước khi phát tiếp (A/B, đo tỷ lệ `neu_y_rieng` và tỷ lệ xem hết).

**Sự kiện còn thiếu:** (1) **kết quả câu hỏi giữa video** (đúng/sai, lần thử thứ mấy) để đo "có hiểu" trực tiếp thay vì đoán qua thời lượng xem. (2) **Sự kiện người học thấy lời bạn AI hỏi ngược mà bỏ qua** (hiển thị nhưng không trả lời), để tính tỷ lệ phản hồi. (3) Lịch buổi lớp, để biết hoạt động diễn ra *trước* hay *trong* buổi lớp.

## Trả lời sếp (Bước 3)

**Câu hỏi:** Sản phẩm có đang giúp người học hiểu bài trước buổi lớp không, và tính năng AI có đáng đầu tư tiếp không?

**Kết luận:** **Chưa đủ chứng cứ** để nói Preclass giúp *hiểu bài trước buổi lớp*: chỉ khoảng 1/3 người dùng xem hết bài và phần lớn phiên diễn ra trong giờ lớp. Nhưng **trợ giảng AI đáng đầu tư tiếp, có điều kiện**: tập trung vào phần bạn học AI hỏi ngược, chỗ duy nhất data cho thấy người học tự lập luận.

| Con số chứng minh | Định nghĩa | Mẫu số |
|---|---|---|
| **33,6%** người xem hết ≥1 video | Có cặp người×video phát ≥90% phần riêng (gộp đoạn trùng), 07/10–30/11 | 584 người đã mở video |
| **13,7%** tin gửi AI là đào sâu hoặc nêu ý riêng (25,3% là bấm nút, 17,7% cộc lốc/ngoài bài) | Bộ nhãn A, model gắn, mẫu ngẫu nhiên | 300 tin (seed 20) sau lọc TK test |
| **5 vs 0** video xem hết (trung vị): người có tự hỏi AI vs không hỏi | Trong người hoạt động ≥3 ngày, 07/10–30/11 (tương quan, chưa phải nhân quả) | 286 người hoạt động ≥3 ngày |

**Một đề xuất cho đội sản phẩm:** chạy A/B "bạn học AI hỏi ngược sau mỗi đoạn" cho nhóm Học đều; đo tỷ lệ tin `neu_y_rieng` và tỷ lệ xem hết video trong 2 tuần trước khi đầu tư thêm vào chat tự do.

**Một điều tracking còn thiếu:** kết quả trả lời câu hỏi giữa video (đúng/sai theo lần thử), kèm lịch buổi lớp. Không có hai thứ này thì không đo được "hiểu bài" và "trước buổi lớp", hai vế chính của câu hỏi.
