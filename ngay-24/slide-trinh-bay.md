# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

<!-- Câu đầu tiên: quyết định + giá bán + 1 lý do bằng số. Ví dụ dạng câu: "Đề xuất [Làm / Thử nghiệm nhỏ … / Dừng], giá [số và cách tính tiền], vì [một con số chính]." Thử nghiệm nhỏ thì ghi quy mô và thời hạn. -->

Đề xuất Thử nghiệm nhỏ 3 tháng với tối đa 5 khoa, giá 3.500.000 đồng/tháng gồm 2.000 câu hỏi và 1.500 đồng/câu vượt hạn mức, vì tuy LTV ÷ CAC cơ sở đạt 9,4 lần (biên gộp 80,0%) nhưng NPV 24 tháng chỉ +7,4 triệu đồng còn kịch bản xấu lỗ −2.841,5 triệu đồng và hết tiền ở tháng 12.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 400 đồng/câu | Sheet 1, B24 |
| Biên lợi nhuận gộp | 80,0% | Sheet 4, C7 |
| LTV ÷ CAC | 9,4 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,8 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,5 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 7,6 tháng | Sheet 4, D12 |
| NPV 24 tháng | 7,4 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −2.841,5 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 12 tháng | Sheet 5, D47 |

## Slide 3 · Rủi ro

Biến nguy hiểm nhất là doanh thu bình quân giảm 20%: NPV giảm 1.379,6 triệu xuống −1.372,1 triệu (nếu nhóm khoa lớn bỏ đi, NPV còn −804,0 triệu). Nguyên nhân là chưa đo được mức sẵn lòng trả thật của các trường đại học; Trưởng nhóm sản phẩm sẽ đo doanh thu thực thu và số câu hỏi vượt hạn mức hằng tuần. Nếu chậm chốt hợp đồng, sẽ hoãn tuyển kinh doanh và cắt giảm chi phí cố định xuống dưới 80 triệu/tháng.

NẾU doanh thu thực thu bình quân dưới 4.245.411 đồng/khoa/tháng TRONG 2 tháng liên tiếp trên ít nhất 5 khoa THÌ dừng mở rộng đội bán, rà soát lại gói giá và cắt giảm chi phí cố định; KHÔNG THÌ không hạ giá gói cơ bản 3,5 triệu/tháng để kéo khách. Cảnh báo nguy (NPV = 0): doanh thu < 4.245.411 đồng/tháng, biên gộp < 79,9%, CAC > 12.033.915 đồng, dưới 4 khoa mới/tháng, định phí > 120.361.177 đồng/tháng hoặc chia đối tác > 0,1%.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
