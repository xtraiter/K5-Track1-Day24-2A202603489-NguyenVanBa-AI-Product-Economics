# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất Thử nghiệm nhỏ SổSạch trong 3 tháng với 15 văn phòng kế toán, giá bán 1.990.000 đồng/tháng (gồm 1.000 hoá đơn) cộng 2.200 đồng/hoá đơn vượt hạn mức, vì kịch bản cơ sở đạt LTV ÷ CAC 10,1 lần và NPV 935,5 triệu đồng nhưng kịch bản xấu hết tiền ở tháng 7.

- **Một việc & chi phí (Đề bài 1):** đọc, đối chiếu mã số thuế và nhập 1 hoá đơn đầu vào hết **704 đồng** (gọi AI 254 đồng nhỉnh hơn người kiểm tra 250 đồng, hạ tầng/đánh giá/khác 200 đồng; phần chìm 176,9%).
- **Phép thử giá:** khách thường trả 24,9% lương nhân viên nhập liệu (8 triệu/tháng), biên gộp sau chia đối tác 68,8% (chia 0%). Tuy nhiên văn phòng lớn (chiếm 64,9% doanh thu) trả 8,59 triệu = **107,4% lương** 1 người nên dễ mặc cả hoặc bỏ đi nếu không chứng minh được AI thay hơn 1 nhân sự cho 4.000 hoá đơn/tháng; đồng thời không thể bán không giới hạn vì biên sẽ âm 41,6%.
- **Điều kiện mở rộng:** doanh thu bình quân giữ từ **3.714.000 đồng/khách/tháng** trở lên và nhóm văn phòng lớn gia hạn ổn định sau 3 tháng thử nghiệm.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (`Doanh thu bình quân giảm`):** giảm 20% làm NPV giảm 2.900,6 triệu xuống **-1.965,1 triệu** và hết tiền tháng 8. Rủi ro này dễ xảy ra vì 64,9% doanh thu phụ thuộc vào văn phòng lớn đang trả vượt 70% lương; nếu nhóm này rời bỏ, NPV rơi xuống **-3.827,4 triệu** và hết tiền tháng 7.
- **Dòng tiền & kế hoạch cắt giảm:** kịch bản cơ sở **không hết tiền** trong 24 tháng (tiền mặt thấp nhất **173,3 triệu**, hoàn vốn tháng 21), nhưng kịch bản xấu hết tiền ở **tháng 7** (tiền mặt thấp nhất **-3.088,7 triệu**); nếu hụt dòng tiền trước tháng 12, hoãn tuyển nhân sự mới và cắt giảm 50% chi phí bán hàng để hạ chi phí cố định xuống dưới 140 triệu/tháng.
- **Luật xử lý:** NẾU doanh thu bình quân dưới 3.713.926 đồng/khách/tháng, TRONG 2 tháng liên tiếp trên ít nhất 15 văn phòng, THÌ dừng mở rộng bán mới, cắt giảm chi phí bán hàng và thiết kế lại bậc gói cho văn phòng lớn, KHÔNG THÌ không giảm giá gói cơ bản hay bán không giới hạn dưới giá sàn 2.113 đồng/hoá đơn để giữ khách.
- **Mức cảnh báo tự tính theo dõi hằng tuần** (trưởng nhóm sản phẩm và kinh doanh theo dõi): doanh thu bình quân tối thiểu **3.713.926 đ/khách/tháng**; biên gộp tối thiểu **62,3%**; CAC tối đa **11.097.587 đ**; khách mới tháng đầu tối thiểu **10,1 khách** (làm tròn 11 khách); chi phí cố định tối đa **245.357.465 đ/tháng**; trần chia đối tác **6,5%**.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
