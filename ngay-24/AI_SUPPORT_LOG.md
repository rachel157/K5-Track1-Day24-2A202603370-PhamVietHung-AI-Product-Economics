# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| NV0 & Phần A (3 báo cáo tài chính) | Gợi ý phân loại 11 giao dịch, đối chiếu công thức cộng trừ cho KQKD, CĐKT, LCTT và phác thảo ý trả lời 3 câu hỏi ngắn. | Rà soát từng giao dịch phát sinh theo kỳ, kiểm tra logic khớp giữa lợi nhuận −174 triệu và dòng tiền kinh doanh −19 triệu. | Lưu file bằng Excel để tính lại công thức, xác nhận mọi ô tự kiểm cột G (kể cả G33, G52, G71) báo `Đạt`. |
| NV1–NV3 (Chi phí, định giá, 3 kịch bản cho Owlly) | Trích xuất số đo live từ báo cáo `P-080/eval/results/cost_performance_report.md` và repo Ngày 23, đề xuất khung giá B2B SaaS cho khoa/trường và giả định kịch bản cơ sở. | Chọn hướng thương mại hóa B2B SaaS bán theo khoa/trường đại học, xác nhận các giả định chưa đo được (giá gói, CAC, định phí) ghi rõ nguồn giả định và cách đo. | Chạy `scripts/tom_tat.py` đối chiếu toàn bộ số liệu chi phí 400 đ/câu, phần chìm 1.493,8%, biên gộp 80%, LTV/CAC và độ nhạy NPV; giữ nguyên cảnh báo kịch bản xấu hết tiền tháng 12. |
| NV4–NV5 (Ghi chú quyết định & 3 slide) | Soạn nháp 5 câu quyết định (sheet 7) và nội dung 3 slide trình bày theo kết quả từ sheet 4–5. | Chốt quyết định Thử nghiệm nhỏ 3 tháng (tối đa 5 khoa) kèm điều kiện mở rộng, kế hoạch cắt giảm định phí và luật NẾU – TRONG – THÌ – KHÔNG THÌ. | Chạy `scripts/kiem_nop_bai.py` kiểm tra toàn bộ hình thức, khớp 9/9 số Slide 2 với file Excel và xác nhận 0 lỗi, 0 cảnh báo. |
