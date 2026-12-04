# Chặng 2 · Đo và dựng dashboard

## Bộ metric (Bước 1)

| # | Metric                                                         | Định nghĩa                                                                                                                     | Tính từ file và cột nào                                 | Output hay outcome | Vì sao chọn                                                                           |
| - | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------ | --------------------------------------------------------------------------------------- |
| 1 | **Activation**: xem hết video đầu tiên trong 7 ngày | Người có lượt xem ≥90% phần riêng của 1 video trong 7 ngày kể từ dấu vết video đầu tiên / người đã mở video | 04 `cac_doan_da_xem`, `thoi_diem_vn`; 03 `do_dai_giay` | outcome (proxy)    | Xem hết một bài là lần đầu người học thật sự "có bài để mang vào lớp" |
| 2 | **Tỷ lệ lượt xem hết** (người × video)           | Cặp người×video có phần video riêng đã phát ≥90% / số cặp có mở                                                    | 03, 04                                                       | outcome (proxy)    | Gần nhất với "đã học trước nội dung" mà data có                              |
| 3 | **Retention tuần 1**                                    | Xem 6 thành phần bên dưới                                                                                                    | 02, 04, 05, 06, 08                                           | outcome            | Có quay lại theo nhịp tuần học không                                              |
| 4 | **Người hoạt động**                                 | Người có ≥1 dấu vết 07/10–30/11                                                                                            | 02, 04, 05, 06, 08                                           | output             | Mẫu số chung, đo độ phủ                                                           |
| 5 | **Tự hỏi AI**                                          | Người có ≥1 tin tự viết (bỏ tin bấm nút) / người hoạt động                                                          | 05 `cau_hoc_vien_viet`, `kieu`                           | output             | Dùng trợ giảng có chủ ý, không phải bấm sẵn                                   |
| 6 | **Độ sâu hỏi AI**                                    | % tin mức `hoi_sau` + `neu_y_rieng` (bộ nhãn A, mẫu 300 tin)                                                              | 05 + nhãn Chặng 3                                          | outcome (proxy)    | Đo người học có *nghĩ* cùng AI, không chỉ nhắn nhiều                       |
| 7 | **Sổ hiểu bài: viết và viết lại**                 | Người viết ≥1 ý / người hoạt động từ 17/11; % ý được nhờ nhận xét >1 lần                                       | 07 `so_lan_nho_nhan_xet`, 08                               | outcome            | Viết lại bằng lời mình rồi sửa theo nhận xét là bằng chứng hiểu gần nhất |
| 8 | **Chỉ số canh chừng**                                 | % tin bấm nút; % tin `coc_loc`/`ngoai_bai`; độ trễ AI trung vị                                                          | 05 `do_tre_ms` + nhãn A                                   | canh chừng        | Đẩy "số tin AI" lên rất dễ bằng nút bấm và chat phiếm                        |

**Activation:** sự kiện bắt đầu = dấu vết video đầu tiên (không dùng `ngay_tao_tai_khoan` vì tài khoản tạo hàng loạt) · sự kiện activation = lượt xem ≥90% phần riêng của 1 video · khung = 7 ngày. **Kết quả: 176/584 = 30,1%** (nếu tính từ ngày tạo tài khoản chỉ còn 15,6%: mốc sai làm số tụt một nửa).

**Retention (6 thành phần):**

1. Ai: người học thật (đã lọc N1), có dấu vết đầu tiên trong 07/10–23/11 (để còn đủ 7 ngày quan sát tuần sau).
2. Mốc bắt đầu: ngày có dấu vết đầu tiên trong khoảng đo (không phải ngày tạo tài khoản).
3. Hành vi tính là quay lại: có ≥1 dấu vết bất kỳ (phiên, video, chat, sổ) trong ngày +7 đến +13.
4. Nhịp: tuần (khoá học theo buổi trong tuần, xem Chặng 1).
5. Kỳ đo: tuần 1 (và tuần 2 để đối chiếu).
6. Mẫu số: 533 người bắt đầu trong khoảng trên.
   **Kết quả:** tuần 1 = **33,6%** (179/533), tuần 2 = 31,0%.

**North Star:** số người học xem hết ≥1 video **và** có ≥1 tương tác sâu (hỏi sâu/nêu ý riêng với AI hoặc viết ý trong sổ) mỗi tuần · **Chỉ báo sớm:** % người xem hết video đầu tiên trong 7 ngày (activation) · **Chỉ số canh chừng:** % tin bấm nút + tin cộc lốc/ngoài bài; độ trễ AI.

## Ba giả thuyết

1. Người học **tự hỏi AI** thì **xem hết video nhiều hơn**, vì hỏi giúp gỡ chỗ vướng thay vì bỏ video.
2. Người học **bỏ video ngay từ đầu** nhiều nhất ở các ngày học đầu tiên, vì lúc đó họ mới vào app để "dạo xem", chưa có lịch học trước.
3. Người học **dùng Sổ hiểu bài** thì **quay lại nhiều ngày hơn**, vì sổ cho họ việc cụ thể để làm sau video.

## Lọc tài khoản (Bước 2)

| Nhóm                                                                     | Số TK | Có dấu vết | Quyết định                                  | Dựa vào đâu                                                                                                                                                                               |
| ------------------------------------------------------------------------- | ------ | ------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dev`                                                                   | 5      | 3             | **Bỏ**                                  | Tên nhóm là nhóm kỹ thuật; tạo 10–14/09 trước khoá; 3 TK có 1.278 dấu vết video và 134 tin chat. **Người nhắn AI nhiều nhất toàn data (81 tin) là TK `dev`**    |
| `labcoach-k3`                                                           | 21     | 0             | **Bỏ**                                  | Tài khoản coach, không phải người học (không có dấu vết nào, nhưng làm phồng mẫu số)                                                                                         |
| `(không ghi)`                                                          | 53     | 9             | **Bỏ** (phương án chọn)             | Không thuộc lớp nào, tạo rải rác 12/09–29/11; tin chat kiểu thử hệ thống: "đây là slide của thằng nào", chào "hi" lặp nhiều lần, chửi (T00519–T00530, T00543–T00553) |
| `2A`, `2B`, `AI20K Level 2`                                         | 658    | 18            | Giữ                                           | Lớp thật, chỉ gần như không hoạt động: phát hiện để ghi lại, không phải lý do lọc                                                                                           |
| Người học thật cố tiêm lệnh (vd. HVEDABCD lớp 3B: T00007, T00027) | —     | —            | Giữ người, gắn nhãn tin là `ngoai_bai` | Là hành vi người học thật, không phải tài khoản test                                                                                                                                |

Sau lọc: **2.036 tài khoản**, 674 có dấu vết bất kỳ, **588 hoạt động trong 07/10–30/11**. 1.362 tài khoản (67%) không có dấu vết nào: danh sách lớp được nhập sẵn.

## Năm ngã rẽ (Bước 3)

| #  | Ngã rẽ                                  | Phương án chọn                                                                                              | Số                                                                  | Phương án bỏ                                                                                                                    | Số                                                                       | Vì sao chọn                                                                                                                                                                                                                                                                                                               |
| -- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| N1 | Lọc tài khoản                          | Bỏ `dev`, `labcoach-k3`, `(không ghi)`                                                                  | 2.036 TK; 588 hoạt động; 2.049 tin chat; TB 7,04 tin/người chat | Không lọc                                                                                                                         | 2.115 TK; 598 hoạt động; 2.213 tin; TB 7,4 tin/người                 | Tỷ lệ % chỉ đổi <0,5 điểm, nhưng **số tin AI giảm 7,4%** và **người dùng AI "tích cực nhất" là TK dev**. Bỏ thêm `(không ghi)` so với chỉ bỏ dev: hoạt động 595 → 588                                                                                                             |
| N2 | Ai là người hoạt động, khoảng nào | ≥1 dấu vết ở **bất kỳ** file 02/04/05/06/08, trong **07/10–30/11**                           | 588                                                                  | (a) Cả giai đoạn 10/09–30/11 · (b) chỉ tính người có phiên trong file 02                                                 | (a) 674 · (b) 601                                                        | Trước 07/10 chỉ có file 05 ghi → mẫu số lệch thời gian với tử số video. Chỉ dùng 02 sẽ bỏ sót người chỉ chat/xem video mà không có phiên ghi lại                                                                                                                                                   |
| N3 | Xem hết, một lượt xem là gì         | Lượt = **cặp người×video**; xem hết = **phần riêng đã phát ≥90%** (gộp đoạn trùng) | 41,2% cặp; 33,6% người có ≥1 video                              | (a) Có sự kiện `video_ended` · (b) cộng thẳng đoạn (không gộp trùng) ≥90% · (c) lượt = mỗi lần mở: ended/opened | (a) 40,1% cặp · (b) 42,4% cặp, 19,2% cặp có tổng >100% · (c) 22,5% | **`video_ended` sinh ra được khi không xem**: 97 cặp có `ended` nhưng chỉ xem trung vị 41% (32 cặp tua thẳng tới cuối, vd. HV413E00 · d08-r1-v06 tua 4→184,8 s rồi `ended`). Ngược lại 152 cặp xem đủ mà không có `ended`. Đếm theo lần mở phạt người mở lại để xem tiếp |
| N4 | Ai dùng Sổ hiểu bài, mẫu số         | Viết ≥1 ý / người hoạt động **từ 17/11**                                                         | 25/314 = **8,0%**                                              | (a) Mở tab sổ / người hoạt động từ 17/11 · (b) viết ≥1 ý / toàn bộ 2.036 TK                                           | (a) 113/314 = 36,0% · (b) 1,2%                                           | Mở tab chưa phải dùng (ngày 27/11 có 45 người mở, chỉ 9 người viết). Chia cho toàn bộ TK là bất công với tính năng chỉ có 14 ngày                                                                                                                                                                   |
| N5 | Thế nào là quay lại                   | Đếm **số ngày có hoạt động** (mọi file)                                                          | 67,7% người hoạt động có ≥2 ngày; retention tuần 1 = 33,6%  | Đếm **số phiên** `session_started` (file 02)                                                                            | 55,4% có ≥2 phiên; retention tuần 1 = 20,3%                           | Phiên bị ghi thiếu: 45 người chỉ có ≤1 phiên nhưng hoạt động ≥3 ngày (mở tab để đó, quay lại không đăng nhập lại). Ngày có hoạt động phản ánh "quay lại học" đúng hơn                                                                                                                 |

## Kiểm tay 10 cặp người × video (Bước 4)

Chọn ngẫu nhiên (`random_state=7`) 10 cặp, đọc từng dòng trong `04_video_events.csv`.

| Cặp                   | Đọc tay                            | Luật 90% riêng                     | Luật `video_ended` |
| ---------------------- | ------------------------------------ | ------------------------------------ | --------------------- |
| HV6FEC1A · d26-r1-v04 | Chỉ mở ở giây 563, không phát  | Không                               | Không                |
| HV413E00 · d08-r1-v06 | Tua 4 → 184,8 s, xem 50 s cuối     | Không (21%)                         | **Có** → sai  |
| HV761844 · d04-r3-v02 | Xem 0–41,6 s rồi chuyển tab       | Không                               | Không                |
| HV8D12D1 · d26-r1-v01 | Mở 3 lần, không phát đoạn nào | Không                               | Không                |
| HV07A46B · d01-r1-v05 | Xem trọn 2 lần                     | Có (riêng 100%, cộng thẳng 200%) | Có                   |
| HV4F0E3E · d03-r2-v01 | Xem 3 s rồi rời trang              | Không                               | Không                |
| HV4CB043 · d07-r2-v06 | Mở rồi không phát                | Không                               | Không                |
| HVD5F8CC · d06-r1-v03 | Tua lại vài lần, phủ hết        | Có (riêng 100%, thẳng 124%)       | Có                   |
| HV96C2EC · d04-r3-v01 | Mở, chuyển tab ngay                | Không                               | Không                |
| HVB44ADA · d01-r1-v01 | Mở 3 lần, không phát             | Không                               | Không                |

**Khớp 10/10** với luật chọn; luật `video_ended` khớp 9/10. Thêm một quan sát: nhiều lượt có `segments_flushed` trống lý do `hidden`: mở video rồi chuyển tab, chưa xem gì.

## Đối chiếu với AI (Bước 4)

> Công cụ: **Claude Opus 5.5 (Claude Code)**, đưa thư mục `data/` và hỏi thẳng hai câu dưới, không gợi ý luật lọc hay đơn vị đếm. AI tự viết code đọc CSV và trả lời. Các con số dưới đây đã chạy lại trên data gốc để kiểm (`04_video_events.csv`: 10.082 `video_opened`, 2.264 `video_ended`; `05_tutor_chat.csv`: 2.213 tin, 299 mã học viên; `01_learners.csv`: 2.115 tài khoản).

**Câu hỏi 1:** "Bao nhiêu % người học xem hết video?"

- Câu trả lời của AI (nguyên văn): "Có 10.082 sự kiện `video_opened` và 2.264 sự kiện `video_ended`, nên tỷ lệ xem hết là 2.264 / 10.082 ≈ **22,5%**. Nếu tính theo người: 214 / 594 người có mở video từng có `video_ended` ≈ **36,0%**." 
- Số của chúng tôi: **33,6% người** (584 người có mở video) / **41,2% cặp người×video**.
- Khác ở đâu: AI đếm theo **lần mở** (mở lại để xem tiếp bị tính thành lượt bỏ dở), dùng `video_ended` (sinh ra được khi tua tới cuối), không lọc TK test, không gộp đoạn trùng, mẫu số "người học" lẫn "lượt". Bản theo người (36,0%) gần số của chúng tôi nhưng vẫn cao hơn 2,4 điểm vì gồm TK `dev`/`labcoach` và người chỉ tua tới cuối. Bên chúng tôi đúng hơn theo tiêu chí "người học đã thật sự phát gần hết nội dung", đã kiểm tay 10/10.

**Câu hỏi 2:** "Bao nhiêu % người học dùng trợ giảng AI?"

- Câu trả lời của AI (nguyên văn): "File `05_tutor_chat.csv` có 2.213 tin từ 299 học viên khác nhau; trên tổng 2.115 tài khoản trong `01_learners.csv`, tỷ lệ dùng trợ giảng AI là 299 / 2.115 ≈ **14,1%**." 
- Số của chúng tôi: **29,8%** người hoạt động (175/588) tự viết ≥1 tin, không tính tin bấm nút; nếu tính cả tin bấm nút là 34,9%.
- Khác ở đâu: AI chia cho mọi tài khoản (67% chưa từng mở app), tính cả TK dev và tin bấm nút, lấy chat từ 16/09 nhưng mẫu số không theo cùng khoảng.

## Dashboard (Bước 5)

**Ảnh dashboard:** `dashboard/dashboard.png` · **Nguồn:** các bảng tổng hợp trong `dashboard/` (`video_theo_ngay.csv`, `so_hieu_bai_theo_ngay.csv`, `phan_nhom.csv`), không chứa data gốc.

### A. Tổng quan (6 thẻ)

| Thẻ                              | Con số | Định nghĩa                                       | Mẫu số                           | Output hay outcome |
| --------------------------------- | ------- | --------------------------------------------------- | ---------------------------------- | ------------------ |
| Người hoạt động              | 588     | Có ≥1 dấu vết 07/10–30/11                      | 2.036 TK (28,9%)                   | output             |
| Người xem hết ≥1 video        | 33,6%   | Có cặp người×video phát ≥90% phần riêng    | 584 người có mở video          | outcome (proxy)    |
| Lượt xem hết                   | 41,2%   | Cặp người×video phát ≥90% phần riêng        | 4.931 cặp                         | outcome (proxy)    |
| Quay lại tuần sau               | 33,6%   | Có dấu vết ngày +7..+13                         | 533 người bắt đầu ≤23/11     | outcome            |
| Tự hỏi AI ≥1 tin               | 29,8%   | Không tính tin bấm nút                          | 588 người hoạt động           | output             |
| Viết ≥1 ý trong Sổ hiểu bài | 8,0%    | Từ 17/11; 36% ý được viết lại sau nhận xét | 314 người hoạt động từ 17/11 | outcome            |

Chỉ số canh chừng (dưới thẻ): 25,7% tin gửi AI là tin bấm nút; 17,7% tin (mẫu 300) là cộc lốc/ngoài bài; độ trễ AI trung vị 2,4 s, p90 4,8 s.

### B. Theo tính năng

- **Video:** đường "còn xem tới mốc" tụt **47%** ngay trong 10% đầu video, sau đó gần như phẳng (53% → 41% ở mốc 90%). Người đã qua phút đầu thường xem tới cuối. Tỷ lệ xem hết theo ngày học: ngày 1 chỉ 26% (1.111 cặp, nhiều người "dạo xem"), cao nhất ngày 8 (62%), rơi mạnh ngày 26 (5%).
- **Trợ giảng AI:** tin dồn vào ngày học 1 và 4 (496 và 492 tin). Tin bấm nút dồn ở nửa sau video (giây 150–350, chỗ có slide và câu hỏi), tin tự viết rải từ giây 0 (hỏi "hôm nay học gì"). Bộ nhãn A: chỉ 14% tin là đào sâu hoặc nêu ý riêng.
- **Sổ hiểu bài:** 113 người mở, 25 người viết, 36/101 ý được nhờ nhận xét >1 lần. Ngày 27/11 tăng vọt (45 người mở, 9 viết, 7 viết lại), có thể do lớp giao bài: cần kiểm lịch lớp.

### C. Phân nhóm người dùng: xem `4-segments.md`

### Ba insight

| # | Điều thấy (có số)                                                                                                                                                                   | Vì sao có thể như vậy                                                                                   | Nên làm gì hoặc kiểm gì tiếp                                                                                    |
| - | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| 1 | **47% lượt xem bỏ trong 10% đầu video**, nhưng ai qua được 10% đầu thì ~78% (41,2/53) xem tới 90%                                                                     | Mở video rồi chuyển tab ngay (nhiều flush `hidden` trống); người học "dạo" chứ chưa định học | Đo lý do bỏ đầu: thêm sự kiện "mở rồi rời trong 30 s"; thử tự phát/nhắc mục tiêu bài ở 30 s đầu   |
| 2 | **Giả thuyết 1 đúng (tương quan):** trong 286 người hoạt động ≥3 ngày, người có tự hỏi AI xem hết trung vị **5 video**, người không hỏi: **0** | Người chủ động thì làm cả hai; chưa chứng minh được AI *gây ra* việc xem hết               | Thử A/B: bật bạn học AI hỏi ngược ở nhóm ngẫu nhiên, so tỷ lệ xem hết                                    |
| 3 | **Phần lớn session diễn ra trong giờ lớp**: đỉnh 9h (20% phiên) và 14h (10%), 90% trên máy tính, ngày thường                                                        | Người học dùng Preclass *trong* buổi lớp/lab, không phải "trước buổi lớp" như kỳ vọng       | Đo riêng "học trước": dấu vết video của bài ngày N *trước* giờ lớp ngày N. Cần lịch lớp để tính |

Giả thuyết ở Bước 1: **(1) đúng về tương quan**, chưa nói được nhân quả. **(2) đúng một phần**: ngày 1 có tỷ lệ xem hết thấp nhất trong các ngày đầu (26%), nhưng ngày 26–27 còn thấp hơn. **(3) chưa đủ data**: người viết sổ có trung vị 4 ngày hoạt động, bằng người không viết; sổ mới có 14 ngày và chỉ 25 người viết.
