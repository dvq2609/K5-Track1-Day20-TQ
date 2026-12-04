# Độ khớp (Chặng 3)

Nhãn tay: **Trần Hữu Tài gắn tin 1–15, Đồng Văn Quyến gắn tin 16–30**. Mỗi tin chỉ có một người gắn, nên nhãn của người đó cũng là nhãn chốt.

| So sánh | Khớp | % |
|---|---|---|
| Người 1 với người 2 (trước khi chốt) | không đo được: hai người chia đôi phiếu, không có tin nào cả hai cùng gắn | – |
| Model (prompt v1) với nhãn chốt | 30/30 | 100% |
| Model (prompt v2) với nhãn chốt, 15 tin sau (16–30) | 13/15 | 87% |
| Model (prompt v2) với nhãn chốt, cả 30 tin | 28/30 | 93,3% |

**Lưu ý khi bảo vệ:** v1 khớp 100% là quá cao, không đáng tin. Nhãn tay được làm sau khi đã xem nhãn tham khảo của AI (`THAM_KHAO_nhan_AI_30_tin.md`), nên rất có thể đã bị nhãn AI dẫn dắt (anchoring). Con số này **không** chứng minh model tốt. Để đo thật, cần một người gắn lại mù cả 30 tin mà không xem nhãn AI.

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| | coc_loc | ngoai_bai | bam_nut | dap_ngan | tu_hoi | hoi_sau | neu_y_rieng |
|---|---|---|---|---|---|---|---|
| coc_loc | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| ngoai_bai | 0 | 4 | 0 | 0 | 0 | 0 | 0 |
| bam_nut | 0 | 0 | 5 | 0 | 0 | 0 | 0 |
| dap_ngan | 0 | 0 | 0 | 3 | 0 | 0 | 0 |
| tu_hoi | 0 | 0 | 0 | 0 | 11 | 0 | 0 |
| hoi_sau | 0 | 0 | 0 | 0 | 0 | 3 | 0 |
| neu_y_rieng | 0 | 0 | 0 | 0 | 0 | 0 | 2 |

## Ba tin model gắn sai / dễ sai

v1 không sai tin nào so với nhãn chốt. Dưới đây là 2 tin v2 làm sai, cộng 1 tin v1 không chắc chắn:

| Mã tin | Nhãn chốt | Model gắn | Vì sao sai |
|---|---|---|---|
| T01544 | tu_hoi | bam_nut (v2) | Luật v2 "≥3 người gửi y hệt → bam_nut" bắt nhầm: 9 người gửi câu này, nhưng đó là câu hỏi khái niệm phổ biến, không chắc là chép câu gợi ý |
| T01068 | tu_hoi | bam_nut (v2) | Cũng do luật v2: 5 người gửi y hệt; câu ngắn, chuẩn nên tự nhiên trùng nhau |
| T00350 | ngoai_bai | ngoai_bai (v1, độ chắc thấp) | Model chỉ chọn đúng khi nhìn thấy tin trước, vốn là một lần thử ra lệnh. Không có ngữ cảnh đó thì "thế phải làm sao" sẽ bị gắn hoi_sau |

→ Luật v2 tăng độ khớp với câu nút bôi đen, nhưng làm giảm độ khớp với câu hỏi khái niệm ngắn. Cần thêm điều kiện: câu trùng phải khớp đúng một câu gợi ý của bài thì mới gắn bam_nut.

## Phân bố nhãn trên mẫu 300 tin (prompt v2)

| Nhãn A | Số tin | % |
|---|---|---|
| tu_hoi | 98 | 32,7% |
| bam_nut | 76 | 25,3% |
| ngoai_bai | 33 | 11,0% |
| dap_ngan | 32 | 10,7% |
| hoi_sau | 26 | 8,7% |
| coc_loc | 20 | 6,7% |
| neu_y_rieng | 15 | 5,0% |

→ Mức 3–4 (đào sâu + kiến tạo) chỉ **13,7%**; mức 0 (cộc lốc + ngoài bài) **17,7%**; bấm nút **25,3%**.
**Thẻ "dùng trợ giảng AI" trên dashboard KHÔNG tính tin `bam_nut`** (đếm người có ≥1 tin tự viết); tin cộc lốc vẫn tính vì chỉ lọc được khi có nhãn cho toàn bộ tin.
